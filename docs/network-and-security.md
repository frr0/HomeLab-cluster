# Network and Security

## Tailscale tailnet

All devices (server, Pi, workstation, phone) are on one Tailscale tailnet.

- **No port forwarding** on the home router. Nothing in the homelab is reachable
  from the Internet.
- **MagicDNS** resolves `fedora-server`, `raspberrypi` and `cachyos-thinkpad`
  across the tailnet.
- **Tailscale ACLs** are the access boundary. Inside the tailnet the apps are
  plain HTTP on NodePorts; WireGuard encrypts the transport.

```mermaid
flowchart LR
    Client["Phone / laptop\non public Wi-Fi"] -->|WireGuard| Exit["fedora-server\n(exit node)"]
    Exit -->|NAT| Internet["Internet"]
    Client -.->|DNS| Pihole["raspberrypi\nPi-hole"]
```

## Exit node

On untrusted Wi-Fi the phone can route all traffic through the server.

`/etc/sysctl.d/99-tailscale.conf`:

```ini
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
```

firewalld:

```bash
sudo firewall-cmd --zone=FedoraServer --add-masquerade --permanent
sudo firewall-cmd --zone=FedoraServer --add-port=41641/udp --permanent
sudo firewall-cmd --reload
```

## Pi-hole on the Pi Zero

The Pi is the DNS server of the tailnet (Tailscale admin console, "Override
local DNS"), so every device on Tailscale gets ad and tracker blocking
wherever it is. The home router is left untouched, so other people in the house
are not affected.

`1.1.1.1` is configured as a secondary nameserver in Tailscale. If the Pi is
down, DNS keeps working, just without filtering.

## Syncthing and LocalSend

- **Syncthing** syncs my notes between workstation, phone and server over the
  tailnet or LAN (port `22000`). User lingering (`loginctl enable-linger`) keeps
  it running without a login session.
- **LocalSend** (`localgo.service`, port `53317`) handles quick LAN file
  transfers to the server.

Syncthing is not a backup: it replicates deletions and corruption too. See the
[runbook](operations-runbook.md#backups) for what is backed up and how.

## Security model: what is done and what isn't

| Area | Current state | Next step |
| :--- | :--- | :--- |
| Exposure | Tailscale only, no forwarded ports | Tailscale ACLs per device/tag |
| Transport to apps | WireGuard; HTTP inside the tailnet | Tailscale certificates on Traefik, HTTPS everywhere |
| App authentication | Each app's own login | SSO (e.g. Authelia or Pocket ID) in front of Traefik |
| Kubernetes RBAC | Headlamp without permissions of its own (users bring a token); read-only `headlamp-viewer`; scoped `cluster-bot` SA | Short-lived tokens only, no static SA token for the bot |
| Secrets | Never in Git; applied by hand | Sealed Secrets or SOPS + age |
| Workloads | Pinned images, resource limits, probes; non-root and no capabilities where possible | NetworkPolicies, Pod Security Admission `baseline` on `homelab` |
| Bots | User-ID whitelist, outbound long polling only, no shell, validated input | Rate limiting, audit log of commands |
