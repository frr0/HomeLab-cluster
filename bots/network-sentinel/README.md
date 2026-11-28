# network-sentinel

Runs 24/7 on a Raspberry Pi Zero W and sends Telegram alerts about devices on
the home network. Python standard library only; uses under 15 MB of RAM.

Every `scan_interval_seconds` (default 60):

1. Lists devices with `arp-scan --localnet`, or falls back to `/proc/net/arp`.
2. Sends an alert when a MAC address that isn't in `known_devices` shows up.
3. Reports a known device as gone only after `anti_flapping_grace_cycles`
   (default 10) consecutive missed scans. Locked phones drop off Wi-Fi to save
   power, and without this the bot would report them leaving and coming back
   all day.

It is notify-only: it accepts no commands.

## Setup

```bash
sudo apt install arp-scan
cp config.example.json config.json   # token, user IDs, interface, subnet, known MACs
chmod 600 config.json

sudo cp sentinel.service.example /etc/systemd/system/sentinel.service
sudo systemctl daemon-reload
sudo systemctl enable --now sentinel.service
```

The unit runs as a normal user with only `CAP_NET_RAW`, which is what
`arp-scan` needs.
