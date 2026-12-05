# ansible/

Server configuration after Terraform creates it:

- `base` — updates, timezone, packages, unattended security upgrades
- `security` — SSH keys only, no root login, ufw, fail2ban
- `docker` — Docker Engine + compose plugin, log rotation

All roles are idempotent: a second run changes nothing.
