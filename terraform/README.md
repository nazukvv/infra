# terraform/

Cloud resources as code:

- **Hetzner Cloud** — server, SSH key, cloud firewall
- **Cloudflare** — DNS records
- Remote state with locking (no local `*.tfstate` in git)

Secrets (API tokens) come only from environment variables, never from files in this repo.
