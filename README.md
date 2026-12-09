# infra

Homelab as code — an old laptop turned into a hardened home server, published to the internet through Cloudflare Tunnel. No open router ports, no exposed home IP, everything reproducible from this repo.

> 🚧 Work in progress. Roadmap below.

## Architecture

```mermaid
flowchart LR
    U[Users] -->|HTTPS| CF[Cloudflare edge]
    CF -->|Tunnel| CD[cloudflared]
    subgraph Home network
        subgraph Laptop - Ubuntu Server
            CD --> DK[Docker containers]
        end
    end
    TF[Terraform] -.->|DNS, Tunnel| CF
    AN[Ansible] -.->|SSH from LAN| CD
```

## Stack

| Layer | Tool |
|---|---|
| Server | Retired laptop, Ubuntu Server ([hardware](docs/hardware.md)) |
| Ingress | Cloudflare Tunnel (no open ports) |
| DNS | Cloudflare |
| Provisioning | Terraform (Cloudflare provider) |
| Configuration | Ansible |
| Runtime | Docker + Compose |
| CI | GitHub Actions |

## Structure

```
infra/
├── terraform/   # Cloudflare: DNS, Tunnel, Access, remote state
├── ansible/     # server config: base, hardening, Docker, cloudflared
├── docs/        # hardware, diagrams, runbooks, decisions
└── .github/     # CI: fmt, validate, lint, security scan
```

## Quick start (Ansible)

```bash
cd ansible
cp inventory/hosts.example.yml inventory/hosts.yml   # set the laptop's LAN IP
ansible-galaxy collection install -r requirements.yml
ansible-playbook playbooks/site.yml --check --diff     # dry run first
ansible-playbook playbooks/site.yml
```

## Roadmap

- [x] Repository structure, linting, pre-commit, Dependabot
- [x] Ansible: base role (packages, timezone, security updates, laptop-as-server)
- [ ] Ansible: security hardening (SSH keys only, ufw, fail2ban)
- [ ] Ansible: Docker
- [ ] Terraform: Cloudflare Tunnel + DNS (`staging.makefixit.cz`), remote state
- [ ] Ansible: cloudflared
- [ ] CI: terraform fmt/validate, tflint, ansible-lint, security scan
- [ ] Deploy [makefixit-next](https://github.com/nazukvv/makefixit-next) from GHCR
- [ ] Postgres backups off-site + tested restore
- [ ] Monitoring: Prometheus, Grafana, Uptime Kuma, Telegram alerts
- [ ] k3s for Kubernetes practice (CKA)

## Principles

- **No secrets in git** — tokens only via environment variables, Ansible Vault or GitHub Secrets
- **Idempotent** — re-running anything is safe
- **Reproducible** — rebuild the server from scratch at any time
