**8) Hardening e práticas de segurança aplicadas / planejadas**

- Aplicado / em andamento:

    - Firewall (ufw) com regras mínimas: negar tudo inbound, permitir SSH (porta custom), HTTP, HTTPS, portas de admin (somente se necessário).

    - SSH com chave pública e porta trocada.

    - PostgreSQL configurado para usar md5 (senha), recomendado restringir pg_hba.conf para IPs da VPN.

    - Em planejamento: Fail2Ban, Certbot (Let's Encrypt) para HTTPS, backups automatizados (rsync cron), logs centralizados e roles/minimização de privilégios.

    - Recomendação: usar WireGuard para serviços privados (Postgres, Nextcloud admin) e Port Forwarding + TLS para sites públicos.

> Status: 🟠 parcial — medidas básicas prontas; hardening completo pendente após restauro de conectividade.