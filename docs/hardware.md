# Homelab hardware

A retired Dell business laptop running as a home server. Cheap, quiet, and the battery doubles as a free UPS.

## Specs

| Component | Value |
|---|---|
| Model | Dell Latitude E7440 |
| CPU | Intel Core i5-4310U (2 cores / 4 threads, 2.0 GHz, Haswell) |
| RAM | 4 GB DDR3L (3.2 GiB usable — part is reserved for integrated graphics) |
| Swap | 3.7 GiB |
| Disk | 500 GB Seagate HDD, 2.5" (ST500LX025, spinning) |
| Network | Wired Ethernet, reserved IP in router DHCP |
| OS | Ubuntu Server 26.04.1 LTS |
| Hostname | `dell-server` |

## Why a laptop

- **Free** — hardware I already had
- **Built-in UPS** — the battery keeps it running through short power cuts
- **Low power** — a 15 W mobile CPU, idles at a few watts
- **Real hardware** — disks, temperatures, power and networking to manage, not just a cloud API

## Laptop-as-server settings

- [x] Ignore lid close (`HandleLidSwitch=ignore`, managed by Ansible role `base`)
- [x] Suspend and hibernate disabled (masked targets, role `base`)
- [ ] Battery charge limit — Dell BIOS: *Power Management → Primary Battery Charge Configuration → Custom* (e.g. start 50 %, stop 80 %); the battery currently sits at 100 % on AC, which wears it out
- [ ] Power on after AC loss (BIOS, if supported)
- [ ] SMART disk monitoring and temperature alerts (role `base` installs `smartmontools` and `lm-sensors`; alerts come with monitoring)

## Limits and upgrade path

| Limit | Impact | Upgrade |
|---|---|---|
| 4 GB RAM | Enough for Docker + a few services; tight for Postgres + Prometheus + Grafana + k3s at once | Used DDR3L SO-DIMMs are cheap — 8–16 GB removes the bottleneck |
| Spinning HDD | Slow I/O for databases and container images; higher failure risk with age | 2.5" SATA SSD — the single biggest speed-up for this machine |
| 2 cores | Fine for a homelab; builds happen in CI, not here | — |

## Known risks

| Risk | Mitigation |
|---|---|
| Single aging HDD | Nightly off-site backups to S3-compatible storage, tested restore, SMART monitoring |
| Home internet / power outage | Battery for short cuts; uptime monitoring with alerts |
| Exposed to the internet | Cloudflare Tunnel — no open router ports, home IP hidden |
| Shared home network | SSH keys only, ufw, fail2ban |
