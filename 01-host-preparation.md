# Raspberry Pi 5 NAS

[OMV 8](https://wiki.omv-extras.org/doku.php?id=omv8:raspberry_pi_install) on a [Radxa Penta SATA HAT](https://docs.radxa.com/en/accessories/storage/penta-sata-hat/penta-for-rpi5)

Optional extras (undervoltage metrics, hardware notes) are in [04-optional.md](./04-optional.md).

## Base Image

```shell
# tool to use
rpi-imager

# Flash Raspberry Pi OS Lite 64-bit (Trixie) with Raspberry Pi Imager 
# to a high-endurance microSD card.
```

> [!WARNING]
> 
> On Trixie, Imager's customisation may not apply: the first boot can ignore hostname, user and SSH settings. If so, write `/boot/firmware/user-data` by hand as cloud-config. Check the YAML parses before the first boot, because cloud-init only reads the file once.

User-data file looks like this:

```shell
#cloud-config

# Customisation written from Raspberry Pi Imager settings (see ~/.config/Raspberry Pi/Imager.conf)

hostname: <hostname>
manage_etc_hosts: true

timezone: <timezone>

keyboard:
  layout: <keyboard layout>

users:
  - name: <username>
    groups: adm,dialout,cdrom,sudo,audio,video,plugdev,users,input,netdev,gpio,i2c,spi
    shell: /bin/bash
    lock_passwd: false
    passwd: '<truncated>'
    ssh_authorized_keys:
      - '<truncated>'

ssh_pwauth: true

runcmd:
  - [systemctl, enable, --now, ssh]
```

## Before OMV

Harden `ssh` with `/etc/ssh/sshd_config.d/99-hardening.conf`

```shell
Port <custom port number>
PasswordAuthentication no
Permitrootlogin no
Kbdinteractiveauthentication no
Pubkeyauthentication yes
```

Install:

```shell
tailscale 
node-exporter
```

OMV pre-install:

```shell
sudo wget -O - https://github.com/OpenMediaVault-Plugin-Developers/installScript/raw/master/preinstall | sudo bash
```

## OMV install

Run the official installer from the wiki:

```shell
sudo wget -O - https://github.com/OpenMediaVault-Plugin-Developers/installScript/raw/master/install | sudo bash
```

> [!WARNING]
> 
> On Trixie, the installer can write a netplan file for the Tailscale interface with an empty MAC address, which netplan rejects. Delete `/etc/netplan/20-openmediavault-tailscale0.yaml`, check with `netplan generate`, apply with `netplan try`, and remove any `tailscale0` entry on OMV's Network page so it isn't recreated.

## OMV-specific

- Log in at `http://<hostname>` over Tailscale and change the admin password first.
- Enable HTTPS with OMV's self-signed certificate. Browsers will warn, which is expected.
- Raise the web session timeout.
- Set the SSH service to key-only and move it to a custom port in the GUI. OMV regenerates `sshd_config` from its own settings, so edits to `sshd_config.d/` are overridden.

> [!WARNING]
> 
> Before applying network changes in the GUI remotely, make sure the netplan files are clean and nothing is pending. A bad network change can drop the Pi off the network and need a power cycle.
> 
> Check the effective SSH settings with `sudo sshd -T`, not by reading the config files.

## Clone card

- Shut down cleanly from the OMV GUI, remove the card, and clone it with `dd` or Disks to a `.img` file, with the Pi powered off.
- Restore to a spare card to test the image. Power down the original Pi first, since the clone shares its static IP, Tailscale identity and SSH host keys.

## Stress testing

```shell
sudo stress-ng --cpu 4 --timeout 10m


watch -n 5 'vcgencmd get_throttled; vcgencmd measure_temp'
```

## Drive seating

> [!NOTE]
> 
> Drive models, sizes and serial numbers differ between builds, so examples use the placeholders `<drive details>` and `<drive model>`.

### Enable PCI on the Pi config file, then `reboot`

```shell
sudo nano /boot/firmware/config.txt

# at the end of the file, under [all]
dtparam=pciex1
```

After reboot check:

```shell
lspci
dmesg | grep -i pcie
```

Power everything down and seat the drives. After powering everything back up, check that the system sees the 4 drives:

```shell
lsblk -o NAME,SIZE,MODEL,SERIAL
```

output should look something like this:

```shell
sda          <drive details>
sdb          <drive details>
sdc          <drive details>
sdd          <drive details>
```

> [!HINT]
> 
> If the drives belong to 2 different batches, RAID pairs should be across batches.

> [!WARNING]
> 
> Device letters follow the physical port and can change at boot. Run all tests and future operations on the drives by their permanent `/dev/disk/by-id/` names.

### Find the permanent IDs:

```shell
ls -l /dev/disk/by-id/ | grep <drive model> | grep -v part
```

output should look something like this:

```shell
lrwxrwxrwx 1 root root  9 <mon dd hh:mm> <drive details> -> ../../sdb
lrwxrwxrwx 1 root root  9 <mon dd hh:mm> <drive details> -> ../../sdc
lrwxrwxrwx 1 root root  9 <mon dd hh:mm> <drive details> -> ../../sdd
lrwxrwxrwx 1 root root  9 <mon dd hh:mm> <drive details> -> ../../sda
```

## Individual drive testing

One at a time, in `tmux` test the SSDs

### SMART baseline

Get the "factory" SMART baseline set of values and `save the results to file`

```shell
# SMART baseline check
sudo smartctl -a /dev/disk/by-id/<drive-id> | tee ~/smart-baseline-<serial>.txt
```

> check that overall result is `PASSED`

The attributes that matter most are 5, 183 and 187. Output looks like this:

```shell
ID# ATTRIBUTE_NAME          FLAG     VALUE WORST THRESH TYPE      UPDATED  WHEN_FAILED RAW_VALUE
  5 Reallocated_Sector_Ct   0x0033   100   100   010    Pre-fail  Always       -       0
183 Runtime_Bad_Block       0x0013   100   100   010    Pre-fail  Always       -       0
187 Uncorrectable_Error_Cnt 0x0032   100   100   000    Old_age   Always       -       0
```

### Capacity and fake-flash

One at a time, check drive is <u>not mounted</u> and run `f3probe`

```shell
lsblk -o NAME,SIZE,MOUNTPOINTS /dev/disk/by-id/<drive-id>
sudo f3probe --destructive --time-ops /dev/disk/by-id/<drive-id>
```

> [!WARNING]
> 
> `f3probe --destructive` erases the drive. If `f3probe` is not installed, install `f3`.

A genuine drive ends with a line like `Good news: The device ... is the real thing`.

### Badblocks

One at a time, in `tmux`, check for bad blocks and `save to file`

```shell
sudo badblocks -wsv -b 4096 -t random -o ~/badblocks-<serial>.txt /dev/disk/by-id/<drive-id>
```

> [!WARNING]
> 
> `badblocks -w` is destructive too.

Can keep an eye on errors in a separate `tmux`, with

```shell
sudo dmesg -w | grep -iE "ata|error|reset"
```

> [!WARNING]
> 
> At the end, output should be `empty`

### SMART long self-test

In `tmux`, one at a time:

```shell
  sudo smartctl -t long /dev/disk/by-id/<drive-id>
```

to check progress:

```shell
sudo smartctl -c /dev/disk/by-id/<drive-id>
```

At the end, look at results with:

```shell
sudo smartctl -a /dev/disk/by-id/<drive-id>
```

## Group drive test

The individual pass checks each drive on its own. The group run checks the system under load. They answer different questions.

**Individual drives (see above)**

- **Question:** is this drive itself healthy?
- **Load:** one drive at a time, so any failure points straight at that drive.
- **Isolation:** a fault is clearly the drive, or its cable, not the shared PCIe link or power supply.
- **Steps:** SMART baseline, `f3probe` capacity check, `badblocks` write-and-verify, then the long SMART test and a comparison.

**All four together**

- **Question:** can the whole system run four drives at full load at the same time?
- **Load:** all four drives reading and writing at once, through one PCIe x1 link and the HAT's single 12V supply. This is the stress that individual tests can't produce.
- **What it can expose:** power sag when all four are busy, PCIe link errors that only appear under contention, controller or cable faults that appear only under sustained load, and heat from four drives working together.
- **Steps:** the same `badblocks` run on all four at once, with `dmesg -w` open and `get_throttled` watched in another pane. Then a long SMART test on each drive and a comparison to baseline.

### Pre-checks

Before starting, check that nothing is mounted and that the four `by-id` names match what you saved.

```
lsblk -o NAME,SIZE,MOUNTPOINTS /dev/disk/by-id/<drive-id>
vcgencmd get_throttled
vcgencmd measure_temp
```

- Every drive should show an empty mountpoint column.
- `get_throttled` should be `0x0`.
- Note the starting temperature.

### Set up the monitoring pane

Start a tmux session and split it into two panes.

```
tmux new -s group
```

In the right pane, run the kernel watch:

```
sudo dmesg -w | grep -iE "ata[0-9]|error|reset|timeout"
```

In the left pane, you'll run the supply and temperature watch after launch:

```
watch -n 10 'vcgencmd get_throttled; vcgencmd measure_temp'
```

### Launch all four at once

Run this in the first pane. Each drive writes its bad-block list to a file and its progress to a log. Use the same options as the individual runs:

```
for d in <serial> <serial> <serial> <serial>; do
  sudo nohup badblocks -wsv -b 4096 -t random \
    -o ~/group-bb-$d.txt /dev/disk/by-id/<drive model>_$d \
    > ~/group-bb-$d.log 2>&1 &
done
```

`nohup` and `&` keep the jobs running if the SSH session drops. Check they've all started:

```
pgrep -a badblocks
```

You should see four processes.

### Expect a long run

The four drives share one PCIe x1 link, which tops out at roughly 500 MB/s. Each drive gets about 125 MB/s, so this will take well over a day, and probably longer than the individual runs did. Don't read anything into the time. Check progress with:

```
tail -n 2 ~/group-bb-*.log
```

### Stop immediately if any of these appear

- An ATA error, link reset or timeout in the `dmesg` pane.
- `get_throttled` showing anything other than `0x0`.
- A reboot, or a drive disappearing from `lsblk`.
- Temperatures climbing past about 80°C and staying there.

To stop everything: `sudo pkill badblocks`. Note what happened, since a failure in the group run points at the supply, the link or cooling, not necessarily the drive.

### Afterwards

- Each `-o` file should be empty.
- Run the long SMART test on all four drives, then compare each against its baseline. Reallocated, pending and uncorrectable counts should still be zero.
- Check `dmesg` for anything logged during the run, and `get_throttled` for any flags that appeared.

## RAID Array Build

This must be done in OMV. The required plugin must be installed via OMV as well:

```
openmediavault-md 8.1.6-1
openmediavault Linux MD (Software RAID) plugin

This plugin is used to create, manage, and monitor Linux MD (Multiple Device) devices.
```

Once the plugin is installed, from the OMV dashboard, navigate to:

```
Storage -> Multiple Device 
```

With the dropdowns you can check and set the type of RAID array to be built (RAID10 in this example) and the disks to be added. 

If you have the option to mirror drives from different batches, do so, checking that the array pairs them as you wish. 

The resync took about 5.5 hours for four 2 TB drives. The OMV dashboard shows progress.

### Check the Array

Once the resync finishes, check these:

```
cat /proc/mdstat
sudo mdadm --detail /dev/md0
sudo mdadm --detail --scan
sudo dmesg | grep -iE "md0|ata[0-9]|error|reset" | tail -n 20
vcgencmd get_throttled
```

Also check all your drives' SMART data against the saved baselines:

```
sudo smartctl -a /dev/disk/by-id/<drive-id>
```

### Create and mount filesystem

This must be done on the OMV dashboard. Go to `Storage -> File Systems` and add a new filesystem on the RAID array, use `ext4`, and after it is created mount it. 

> [!NOTE]
> 
> OMV 8 doesn't let you choose the mount point. Use the commands below to find where it was mounted.

```
findmnt /dev/md0
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS /dev/md0
df -h /dev/md0
```
