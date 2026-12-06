# Homelab hardware

A retired laptop running as a home server. Cheap, quiet, and the battery doubles as a free UPS.

## Specs

| Component | Value |
|---|---|
| Model | <!-- e.g. Lenovo ThinkPad T470 --> |
| CPU | <!-- run: lscpu \| grep "Model name" --> |
| RAM | <!-- run: free -h --> |
| Disk | <!-- run: lsblk -d -o NAME,SIZE,MODEL --> |
| Network | Wired Ethernet, reserved IP in router DHCP |
| OS | <!-- run: lsb_release -ds --> |

## Why a laptop

- **Free** — hardware I already had
- **Built-in UPS** — the battery keeps it running through short power cuts
- **Low power** — idles at a few watts
- **Real hardware** — disks, temperatures, power and networking to manage, not just a cloud API

## Laptop-as-server settings

- [ ] Ignore lid close (`HandleLidSwitch=ignore` in `/etc/systemd/logind.conf`)
- [ ] Suspend and hibernate disabled
- [ ] Battery charge limited to ~60–80% (if supported)
- [ ] Power on after AC loss (BIOS, if supported)
- [ ] SMART disk monitoring and temperature sensors

## Known risks

| Risk | Mitigation |
|---|---|
| Single disk | Nightly off-site backups to S3-compatible storage, tested restore |
| Home internet / power outage | Battery for short cuts; uptime monitoring with alerts |
| Exposed to the internet | Cloudflare Tunnel — no open router ports, home IP hidden |
| Shared home network | SSH keys only, ufw, fail2ban |
