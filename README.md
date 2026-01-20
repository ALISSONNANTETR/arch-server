# Personal Server Project – Arch Linux

📌 [Versão em Português](/README's/README_pt.md)

This project documents the setup of a **personal server** running Arch Linux, including **NGINX**, **PostgreSQL**, **WireGuard VPN**, **Nextcloud**, and **hardening measures**. The goal is to create a secure, remotely accessible environment suitable for learning and portfolio purposes.

---

## Table of Contents
1. [System Update](#system-update)
2. [NGINX Configuration](#nginx-configuration)
3. [PostgreSQL](#postgresql)
4. [WireGuard VPN](#wireguard-vpn)
5. [Nextcloud (Pending)](#nextcloud-pending)
6. [Firewall and Hardening](#firewall-and-hardening)
7. [File Structure for Backup/Documentation](#file-structure-for-backupdocumentation)
8. [Notes and Next Steps](#notes-and-next-steps)
9. [References](#references)

---

## System Update
```bash
sudo pacman -Syu
````

---

## NGINX Configuration

**Installation:**

```bash
sudo pacman -S nginx
```

**Main configuration:** `/etc/nginx/nginx.conf`

**Sites:**

* Available: `/etc/nginx/sites-available/`
* Enabled: `/etc/nginx/sites-enabled/`
* Site root directories: `/var/www/site1/`, `/var/www/site2/`

**Configuration test:**

```bash
sudo nginx -t
sudo systemctl enable --now nginx
```

---

## PostgreSQL

**Installation:**

```bash
sudo pacman -S postgresql
```

**Initialize cluster:**

```bash
sudo -iu postgres initdb --locale=$LANG -D '/var/lib/postgres/data'
```

**Enable service:**

```bash
sudo systemctl enable --now postgresql
```

**Create user and database:**

```sql
CREATE ROLE alisson WITH LOGIN PASSWORD 'your_password' CREATEDB;
```

**Main configuration:** `/var/lib/postgres/data/postgresql.conf`
**Access control:** `/var/lib/postgres/data/pg_hba.conf`

> Note: External access will be done via VPN for security.

---

## WireGuard VPN

**Installation:**

```bash
sudo pacman -S wireguard-tools
```

**Server configuration:** `/etc/wireguard/wg0.conf`

**Start and enable service:**

```bash
sudo systemctl enable --now wg-quick@wg0
sudo systemctl status wg-quick@wg0
```

**Client setup:**

* Generate keys:

```bash
wg genkey | tee client_private.key | wg pubkey > client_public.key
```

* Add peer on the server:

```bash
sudo wg set wg0 peer CLIENT_PUBLIC_KEY allowed-ips 10.0.0.2/32
```

* Integrate with PostgreSQL by allowing the VPN IP in `pg_hba.conf`.

---

## Nextcloud (Pending)

**Purpose:** Personal cloud, accessible via web and mobile.

**Manual installation:**

* Requires PHP, extensions, database, and NGINX.
* Initial setup via browser wizard.

**Docker installation (faster):**

```bash
docker run -d --name nextcloud -p 8080:80 nextcloud
```

---

## Firewall and Hardening

**UFW installation:**

```bash
sudo pacman -S ufw
sudo ufw allow ssh
sudo ufw allow http
sudo ufw allow https
sudo ufw enable
```

**Other measures:**

* SSH configuration: `/etc/ssh/sshd_config`
* Fail2Ban for intrusion prevention
* Automated backups
* SSL certificates via Let’s Encrypt recommended

---

## File Structure for Backup/Documentation

| Service    | Arch Path                                                                     |
| ---------- | ----------------------------------------------------------------------------- |
| NGINX      | /etc/nginx/nginx.conf, /etc/nginx/sites-available/, /etc/nginx/sites-enabled/ |
| WireGuard  | /etc/wireguard/wg0.conf                                                       |
| PostgreSQL | /var/lib/postgres/data/postgresql.conf, /var/lib/postgres/data/pg_hba.conf    |
| UFW        | /etc/ufw/ufw.conf, /etc/ufw/user.rules                                        |
| SSH        | /etc/ssh/sshd_config                                                          |

**Example of copying files for backup:**

```bash
scp root@<SERVER_IP>:/etc/nginx/nginx.conf .
scp root@<SERVER_IP>:/etc/wireguard/wg0.conf .
scp root@<SERVER_IP>:/var/lib/postgres/data/postgresql.conf .
scp root@<SERVER_IP>:/var/lib/postgres/data/pg_hba.conf .
```

---

## Notes and Next Steps

* **Port Forwarding:** for public services (websites, APIs).
* **WireGuard VPN:** for private services (Nextcloud, PostgreSQL, SSH).
* Manual installation provides deeper learning; Docker enables quick setup for portfolio purposes.

**Next steps:**

1. Configure external access via Port Forwarding.
2. Complete VPN setup for collaborators.
3. Continue documentation and Docker version of the project.

---

## References

* [Arch Linux Wiki](https://wiki.archlinux.org/)
* [NGINX Documentation](https://nginx.org/en/docs/)
* [PostgreSQL Documentation](https://www.postgresql.org/docs/)
* [WireGuard Documentation](https://www.wireguard.com/)
* [Nextcloud Documentation](https://docs.nextcloud.com/)