# infra

Infrastructure for my projects as code — from an empty cloud account to a hardened server running Docker, in one `terraform apply` + one `ansible-playbook`.

> 🚧 Work in progress. Roadmap below.

## Stack

| Layer | Tool |
|---|---|
| Cloud | Hetzner Cloud |
| DNS | Cloudflare |
| Provisioning | Terraform |
| Configuration | Ansible |
| Runtime | Docker + Compose |
| CI | GitHub Actions |

## Structure

```
infra/
├── terraform/   # cloud resources: server, firewall, DNS, remote state
├── ansible/     # server config: hardening, Docker
├── docs/        # diagrams, runbooks, decisions
└── .github/     # CI: fmt, validate, lint, security scan
```

## Roadmap

- [ ] Terraform: Hetzner server, SSH key, cloud firewall
- [ ] Terraform: remote state with locking
- [ ] Terraform: Cloudflare DNS (`staging.makefixit.cz`)
- [ ] Ansible: base + security hardening
- [ ] Ansible: Docker
- [ ] CI: terraform fmt/validate, tflint, ansible-lint, security scan
- [ ] Traefik + HTTPS, deploy [makefixit-next](https://github.com/nazukvv/makefixit-next) from GHCR
- [ ] Postgres backups to S3-compatible storage + tested restore
- [ ] Monitoring: Prometheus, Grafana, Uptime Kuma, Telegram alerts

## Principles

- **No secrets in git** — tokens only via environment variables / GitHub Secrets
- **Idempotent** — re-running anything is safe
- **Reproducible** — destroy and rebuild from scratch at any time
