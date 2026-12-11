# Immich on Docker via OMV

> [!NOTE]
> 
> Scope: Docker installed through OMV, Immich running as an OMV Compose stack, remote access through Tailscale Serve, phone backup, ML settings, and the CLI for bulk upload.

Placeholders: `<tailnet>` is your tailnet name, `<uuid>` is the filesystem UUID, `<key>` is an API key, `<immich-port>` is the HTTPS port Serve uses for Immich, `<omv-port>` is the HTTPS port Serve uses for the OMV UI.

## 1. Docker through OMV

1. In OMV, open **System, omv-extras** and enable the **Docker** repository under Repositories. Apply.

2. Install the **Compose** plugin (`openmediavault-compose`) from the Plugins page. It pulls in Docker from the repo.

3. Verify:
   
   ```bash
   docker info
   systemctl status docker --no-pager
   ```
   
   The warnings "No memory limit support" and "No swap limit support" are expected if the kernel command line has `cgroup_disable=memory`.

4. Create three shared folders on the array, named `docker`, `appdata` and `data`. The names match the examples in the OMV Docker wiki.

5. In **Services, Compose, Settings**, select the `docker` share in the Docker section and save. The plugin writes `/etc/docker/daemon.json` with the new `data-root` and a log cap.

6. Verify:
   
   ```bash
   cat /etc/docker/daemon.json
   docker info | grep "Docker Root Dir"
   sudo ls -la /srv/dev-disk-by-uuid-<uuid>/docker
   ```

7. Leave the `docker` folder alone: no ACLs, no permission changes.

8. Create `appuser` with read/write on `appdata` only. Don't add it to the `docker` group.

> New shared folders default to "users read/write", so check each one's Users row before saving.

## 2. Immich stack

1. Create the storage folders. Postgres must be on local disk, not a network share, and the array is local:
   
   ```bash
   sudo mkdir -p /srv/dev-disk-by-uuid-<uuid>/appdata/immich/{library,postgres}
   ```

2. Download the release files, then review them before pasting:
   
   ```bash
   mkdir -p ~/immich-src && cd ~/immich-src
   wget -O docker-compose.yml https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
   wget -O example.env https://github.com/immich-app/immich/releases/latest/download/example.env
   ```

3. In OMV, **Services, Compose, Files, Add**. Name the stack `immich`. Paste `docker-compose.yml` into the File window and the `.env` values into the Environment window:
   
   ```
   UPLOAD_LOCATION=/srv/dev-disk-by-uuid-<uuid>/appdata/immich/library
   DB_DATA_LOCATION=/srv/dev-disk-by-uuid-<uuid>/appdata/immich/postgres
   TZ=<timezone>
   IMMICH_VERSION=<pinned release>
   DB_USERNAME=postgres
   DB_DATABASE_NAME=immich
   DB_PASSWORD=<random, letters and digits only>
   ```

4. In the compose file, bind the server port to loopback only:
   
   ```yaml
   ports:
     - "127.0.0.1:2283:2283"
   ```
   
   Docker publishes ports past ufw, so binding to loopback is what keeps Immich off the LAN.

5. Save, run **Check**, then **Up**.

6. Verify:
   
   ```bash
   docker ps
   curl -s http://127.0.0.1:2283/api/server/ping    # {"res":"pong"}
   ```

Notes:

- Paste as plain text. Tabs break YAML, so OMV will reject the file.
- Once saved in OMV, edit the stack through **Services, Compose, Files**.

## 3. Remote access with Tailscale Serve

OMV's nginx already holds `0.0.0.0:80` and `:443`, so Serve cannot take 443 without clashing. Symptoms of the clash: nginx failed after some reboots until `tailscale serve` was reset.

```bash
sudo tailscale serve reset
sudo tailscale serve --bg --https=<omv-port> https+insecure://localhost:443   # OMV admin UI
sudo tailscale serve --bg --https=<immich-port> http://localhost:2283            # Immich
tailscale serve status
```

- OMV UI: `https://<host>.<tailnet>.ts.net:<omv-port>`
- Immich: `https://<host>.<tailnet>.ts.net:<immich-port>`

> The backend must have an `http://` scheme. Without it, Serve forwards raw TLS bytes to Immich, which only speaks plain HTTP, and fails with "https request sent to http server".

Notes:

- Serve terminates TLS with Tailscale's certificate, so the browser sees a trusted certificate.
- Serve runs on the host and talks to loopback. Containers are not needed for it.
- Check `tailscale serve status` after a reboot.

## 4. Phone backup (Android)

Tailscale and Android VPN:

- Android allows one active VPN. "Always-on VPN" and "Block connections without VPN" stop Tailscale from working, so turn both off.
- Keep Tailscale running. With no exit node selected, traffic that isn't tailnet traffic goes out directly.

Access control, inside the `grants` list of the policy:

```json
{
  "src": ["tag:<phone>"],
  "dst": ["tag:<immich-tag>"],
  "ip":  ["tcp:<immich-port>"]
}
```

- The phone is tagged `tag:<phone>`. `<host>` is tagged `tag:<immich-tag>`.
- The grant limits the phone to the Immich port on the NAS. It does not give internet access through the tailnet.

Setup in the app:

- Server URL: `https://<host>.<tailnet>.ts.net:<immich-port>` (no trailing slash)
- Log in, enable background backup, and test one upload.
- If background uploads stall overnight, exempt Immich from battery optimisation.

## 5. Machine learning and job settings

- Face detection and grouping over nearly 500 images pushed a Pi 5 to about 80°C, and the firmware throttled the CPU. `get_throttled` reported `0x80000` (bit 19: soft temperature limit reached since boot). Undervoltage bits stayed clear. The temperature dropped to about 58°C once the job finished.

Settings that kept a large upload within limits:

- Machine-learning queues (face detection, grouping, smart search): paused from the Jobs page. Pause rather than disable them.
- Video transcoding: concurrency 1.
- Other jobs: concurrency 2.
- Thumbnail and metadata jobs: left running.

After resuming the ML queues, watch the Jobs page to confirm only the outstanding assets are processed.

## 6. CLI bulk upload

Installation: none. The CLI runs as a container with `docker run` (`ghcr.io/immich-app/immich-cli:latest`). Each command is a separate short-lived container, so nothing runs in the background.

Source drive:

- The device name can change, so confirm it with `lsblk` before mounting. Here the exFAT photo drive appeared as `/dev/sde2`.

- Mount it read-only:
  
  ```bash
  sudo mkdir -p /mnt/photos
  sudo mount -t exfat -o ro /dev/sde2 /mnt/photos
  ```

- exFAT needs `exfatprogs` installed. Optionally check the filesystem first with `sudo fsck.exfat -n /dev/sde2`.

- Unmount before unplugging: `sudo umount /mnt/photos`.

API key:

- Create it in the user's settings, under API Keys.

- It needs `asset.upload`, `asset.read` and `user.read`. Without `user.read`, the CLI returns a 403.

- Store it in an env file, readable only by you:
  
  ```bash
  printf 'IMMICH_API_KEY=%s\nIMMICH_INSTANCE_URL=http://127.0.0.1:2283/api\n' '<key>' > ~/immich-cli.env
  chmod 600 ~/immich-cli.env
  ```

- Use `127.0.0.1` here, not Serve, since the CLI runs on the same machine.

Command pattern:

```bash
docker run -it --rm --network host --env-file ~/immich-cli.env \
  -v "/mnt/photos/<folder>:/import:ro" \
  ghcr.io/immich-app/immich-cli:latest \
  upload --dry-run --recursive /import
```

Remove `--dry-run` for the real upload. Add `--album` to make albums from folder names. Add `--concurrency 2` on a Pi.

Tip: quote paths and avoid backslashes inside double quotes. `"Camera\ Example"` is not an escape there, so Docker tries to create a folder with that literal name and fails on a read-only drive. Use `"Camera Example"`.

What was confirmed:

- `--recursive` walks subfolders. It does not recreate the folder structure in Immich. Use `--album` for albums.
- Non-image files such as XML and XMP sidecars are skipped.
- Hashing is slow on the Pi: a dry run of about 35 files completed, and a large folder took about 25 minutes to hash. Expect the same time on the real run.

Duplicates:

- Rerunning an identical upload should report duplicates, not new uploads. Confirm this with a small test folder before the large run.

Before the large run:

- Run inside `tmux`, with the throttle and temperature readings in a second pane.
- Keep ML and video transcoding paused as described above.
- If the temperature rises and throttle bits change, stop and rerun with `--concurrency 1`. Reruns skip what's already uploaded.
