**8) Hardening and security practices implemented/planned**

- Implemented/in progress:

- Firewall (ufw) with minimal rules: deny all inbound, allow SSH (custom port), HTTP, HTTPS, admin ports (only if necessary).

- SSH with public key and port changed.

- PostgreSQL configured to use md5 (password), recommended limiting pg_hba.conf to VPN IPs.

- In planning: Fail2Ban, Certbot (Let's Encrypt) for HTTPS, automated backups (rsync cron), centralized logs, and privilege minimization/roles.

- Recommendation: use WireGuard for private services (Postgres, Nextcloud admin) and Port Forwarding + TLS for public sites.

> Status: 🟠 Partial — basic measures in place; full hardening pending after connectivity is restored.