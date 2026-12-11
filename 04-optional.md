# Optional extras

Not needed for the NAS itself. Covers undervoltage metrics for Prometheus (needs node-exporter, as set up in [Part 1](./01-host-preparation.md)) and hardware notes for the Radxa Penta SATA HAT.

## Undervoltage metrics

### Script

Using a custom script `/usr/local/bin/pi-power-metrics.sh`, add undervoltage-specific metrics to the Prometheus node-exporter metrics directory:

```shell
#!/bin/bash
set -euo pipefail

DIR=/var/lib/prometheus/node-exporter
OUT="$DIR/pi_power.prom"
TMP=$(mktemp "$DIR/.pi_power.XXXXXX")

hex=$(vcgencmd get_throttled | cut -d= -f2)
val=$((hex))

{
  echo "# HELP pi_throttled_flags Raw value of vcgencmd get_throttled"
  echo "# TYPE pi_throttled_flags gauge"
  echo "pi_throttled_flags $val"
  echo "# HELP pi_undervoltage_now 1 if under-voltage is active now"
  echo "# TYPE pi_undervoltage_now gauge"
  echo "pi_undervoltage_now $(( val & 0x1 ))"
  echo "# HELP pi_undervoltage_occurred 1 if under-voltage has occurred since boot"
  echo "# TYPE pi_undervoltage_occurred gauge"
  echo "pi_undervoltage_occurred $(( (val >> 16) & 0x1 ))"
} > "$TMP"

chmod 644 "$TMP"
mv "$TMP" "$OUT"
```

Give the right permissions with `sudo chmod 755 /usr/local/bin/pi-power-metrics.sh`

> Run by hand, the script needs `sudo` to write the file. Under systemd it runs as `root`, so the timer below needs no `sudo`.

### Systemd

Add a oneshot service at `/etc/systemd/system/pi-power-metrics.service`:

```shell
[Unit]
Description=Write Pi power metrics for node-exporter

[Service]
Type=oneshot
ExecStart=/usr/local/bin/pi-power-metrics.sh
```

Then add the timer at `/etc/systemd/system/pi-power-metrics.timer`:

```shell
[Unit]
Description=Run Pi power metrics every 15s

[Timer]
OnBootSec=30s
OnUnitActiveSec=15s
AccuracySec=1s

[Install]
WantedBy=timers.target
```

Load and enable the service/timer pair:

```shell
sudo systemctl daemon-reload
sudo systemctl enable --now pi-power-metrics.timer
```

### Verification

Check the metrics file and the node-exporter endpoint:

```shell
cat /var/lib/prometheus/node-exporter/pi_power.prom
curl -s localhost:9100/metrics | grep pi_
```

Prometheus and Grafana should then pick up the new metrics, which can be graphed and alerted on.

## Hardware notes (Radxa Penta SATA HAT)

- The Penta's barrel jack is 5525 (5.5 mm outer, 2.5 mm inner). A 5.5 x 2.1 mm plug does not fit this jack, so buy a 12 V adapter with a 5.5 x 2.5 mm plug. Check the plug size before buying.
- The Penta's 2-pin fan header is 5 V. A 5 V fan such as the Noctua NF-A4x10 5V needs a JST 1.25 mm pigtail and an OmniJoin adaptor, with no soldering.
