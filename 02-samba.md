# RAID10 to a working Samba share

> [!NOTE]
> Scope: from a completed RAID10 array to a persistent client connection to a per-machine share. Access is over Tailscale only.

Placeholders: `<tailnet>` is your tailnet name, `<uuid>` is the filesystem UUID, `<drive model>` is a generic for the drives used.

## Result

- `md0`: RAID10, four 2 TB drives. Each mirror pair holds one drive from each batch.
- ext4 filesystem mounted at `/srv/dev-disk-by-uuid-<uuid>`, with user and group quotas enforced.
- Test user `test-user` (UID 1001) with a 10 GB hard quota.
- Share `test-user`, reachable over Tailscale, with login restricted to that account.
- Optional: a GNOME client bookmark that keeps its saved password (see section 6).

## 1. Verify the array

```bash
cat /proc/mdstat                       # expect [UUUU], no resync line
sudo mdadm --detail /dev/md0           # State: clean, 4 active, 0 failed
sudo mdadm --detail --scan             # UUID must match the detail output
ls -l /dev/disk/by-id/ | grep <drive model> | grep -v part   # map sdX to serial
sudo dmesg | grep -iE "ata|error|reset" | tail -n 20
vcgencmd get_throttled                 # expect 0x0
```

Notes:

- Device letters (`sdX`) follow the physical port and can change. Use the `/dev/disk/by-id/` names for everything else.
- OMV does not keep the order in which drives were selected. Check the pairing with `mdadm --detail`, not the click order.
- Debian's mdadm runs a monthly check (`cat /sys/block/md0/md/sync_action` reads `check`). This is normal. Let it finish before reboots if you can.
- Consider adding a write-intent bitmap (`sudo mdadm --grow --bitmap=internal /dev/md0`). It makes recovery after a crash much faster.

## 2. Filesystem and quotas

> [!WARNING]
> 
> OMV does not offer mount-point choice, so refer to the array by `<uuid>`.

- Create the filesystem as ext4 on `/dev/md0` in OMV under File Systems. OMV mounts the array at `/srv/dev-disk-by-uuid-<uuid>`.
- The mount options already included `usrquota,grpquota`, so quotas were on from creation.

```bash
findmnt /dev/md0                       # shows usrquota,grpquota
sudo quotaon -pv /srv/dev-disk-by-uuid-<uuid>   # user and group quota: on (enforced)
sudo repquota -s /srv/dev-disk-by-uuid-<uuid>   # per-user usage against limits
```

> If `quotaon@<escaped-path>.service` fails at boot with "File exists", that is harmless: quotas are already on from the mount options.
> 
> Do not remove `usrquota,grpquota` from the mount options. Those are what keep quotas enforced.

## 3. Test user and share folder

Access has two layers: the share grid in OMV, and the filesystem ACL. The share grid does not write a filesystem ACL, so set both.

1. **Users:** create `test-user` in OMV with a strong password. Set its quota to 10 GB on the array.
2. **Shared folder:** create `test-user` on the array filesystem. The creation dialog defaults to "admin rw, users rw, others rw". Set **Users** and **Others** to no access.
3. **Privileges grid:** add `test-user` as read/write. Set your own account and any group to no access.
4. **Filesystem ACL:** in the ACL editor, set the owner to `test-user`, then choose "replace existing permissions" and "recursive".

Target ACL:

```bash
sudo getfacl /srv/dev-disk-by-uuid-<uuid>/test-user
# user::rwx           owner: test-user user:test-user
# group::---
# other::---
```

Entries for other accounts (such as `_apt` or your admin account) with `---` grant nothing and can stay.

Check the account exists as expected: `id test-user` returned `uid=1001(test-user) gid=100(users)`.

## 4. Samba configuration

In OMV under **Services, SMB/CIFS**:

**Settings (global):**

- Enabled: on
- Keep the defaults: WORKGROUP, SMB2 minimum, NetBIOS and WINS off, sendfile and async I/O on.
- Extra options: only `hosts allow = 100.64.0.0/10 127.0.0.1`

**Share `test-user`:**

- Enabled, shared folder `test-user`, Public: No, Read-only: off
- Browseable: on
- Follow symlinks: off, Wide links: off
- Transport encryption, recycle bin, macOS compatibility, Time Machine: off

Apply the pending changes, then check:

```bash
sudo testparm -s 2>&1 | head -n 40
systemctl status smbd --no-pager      # active (running)
sudo ss -tlnp | grep -E ':(139|445)\b'
```

Only `test-user` may open the share (`valid users = "test-user"`).

### Restricting access

Binding Samba to the Tailscale interface (`bind interfaces only` with `interfaces = tailscale0`, or the Tailscale address) made smbd abort on this Samba build (4.22). The working approach is the global `hosts allow` line alone: smbd listens on `0.0.0.0:445` and `:139`, and `hosts allow` limits access to Tailscale's range. ufw has no LAN rule for 445.

### Firewall during setup

Temporary LAN rules for SSH and the OMV UI can help during setup. Use `proto tcp` with port rules, for example `sudo ufw allow from <subnet> to any port 22 proto tcp`. Remove them when you're done.

## 5. Testing the share

- **Login:** `test-user` with its password works. A wrong password is refused, and so are other accounts.
- **Explorer:** the share appears in the sidebar. Creating and dragging in files both work.
- **Ownership:** files are owned by `test-user`. Listing the folder as your admin account without `sudo` shows nothing, which is the isolation you want.
- **Quota:** `repquota -s` shows the usage against the 10 GB hard limit.
- **Off-LAN:** tested from a phone hotspot with Tailscale up. Connecting, reading and writing all worked, though more slowly.
- **Reboot:** reboot once with Tailscale up, then confirm smbd comes back and the share is reachable. smbd binds to `0.0.0.0`, so there is no ordering dependency.

## 6. Example: persistent client connection (GNOME Files on Linux)

This is one desktop example. Other clients will differ.

1. Open `smb://<host>/test-user`, or use the full name `smb://<host>.<tailnet>.ts.net/test-user` if the short name is unreliable.
2. At the authentication prompt, choose the option to remember the password "forever". This stores it in the desktop keyring, so it survives logout and reboot.
3. Press Ctrl+D to bookmark the location. It appears in the sidebar.
4. Clicking the sidebar entry reconnects using the saved password, with no prompt.

Notes:

- The bookmark is a GVFS entry, not a system mount. It doesn't mount at login, and it fails cleanly if Tailscale is down.
- Windows and macOS have not been tested here. Their mapped-drive and Connect to Server steps should work, but check them with a real client.
