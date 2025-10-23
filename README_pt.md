# Personal Server Project – Arch Linux

📌 [English Version](README_en.md)

Este projeto documenta a configuração de um **servidor pessoal** rodando Arch Linux, incluindo serviços de **NGINX**, **PostgreSQL**, **WireGuard VPN**, **Nextcloud** e medidas de **hardening**. O objetivo é criar um ambiente seguro, acessível remotamente e pronto para aprendizado e portfólio.

---

## Índice
1. [Atualização do sistema](#1-atualizacao-do-sistema)
2. [Configuração do NGINX](#2-configuração-do-nginx)
3. [PostgreSQL](#3-postgresql)
4. [WireGuard VPN](#4-wireguard-vpn)
5. [Nextcloud (pendente)](#5-nextcloud-pendente)
6. [Firewall e Hardening](#6-firewall-e-hardening)
7. [Estrutura de arquivos para backup/documentação](#7-estrutura-de-arquivos-para-backupdocumentação)
8. [Observações e Próximos passos](#8-observações)
9. [Referências](#📌-referências)

---

### 1. Atualizacao do sistema
```bash
sudo pacman -Syu
````

---

### 2. Configuração do NGINX

**Instalação:**

```bash
sudo pacman -S nginx
```

**Configuração principal:** `/etc/nginx/nginx.conf`
**Sites:**

* Disponíveis: `/etc/nginx/sites-available/`
* Habilitados: `/etc/nginx/sites-enabled/`
* Raiz dos sites: `/var/www/site1/`, `/var/www/site2/`

**Teste de configuração:**

```bash
sudo nginx -t
sudo systemctl enable --now nginx
```

---

### 3. PostgreSQL

**Instalação:**

```bash
sudo pacman -S postgresql
```

**Inicializar cluster:**

```bash
sudo -iu postgres initdb --locale=$LANG -D '/var/lib/postgres/data'
```

**Ativar serviço:**

```bash
sudo systemctl enable --now postgresql
```

**Criar usuário e banco:**

```sql
CREATE ROLE alisson WITH LOGIN PASSWORD 'sua_senha' CREATEDB;
```

**Configuração principal:** `/var/lib/postgres/data/postgresql.conf`
**Controle de acesso:** `/var/lib/postgres/data/pg_hba.conf`

> Observação: acesso externo via VPN.

---

### 4. WireGuard VPN

**Instalação:**

```bash
sudo pacman -S wireguard-tools
```

**Configuração servidor:** `/etc/wireguard/wg0.conf`
**Iniciar e habilitar:**

```bash
sudo systemctl enable --now wg-quick@wg0
sudo systemctl status wg-quick@wg0
```

**Configuração de clientes:**

  * Gerar chaves:

  ```bash
  wg genkey | tee client_private.key | wg pubkey > client_public.key
  ```

  * Adicionar peer no servidor:

  ```bash
  sudo wg set wg0 peer CLIENT_PUBLIC_KEY allowed-ips 10.0.0.2/32
  ```
* Integração com PostgreSQL: liberar IP da VPN no `pg_hba.conf`.

---

### 5. Nextcloud (pendente)

**Função:** nuvem pessoal, acesso via web e celular.
**Instalação manual:**

  * Requer PHP, extensões, banco de dados e NGINX.
  * Wizard inicial via navegador.

**Instalação via Docker (mais rápida):**

```bash
docker run -d --name nextcloud -p 8080:80 nextcloud
```

---

### 6. Firewall e Hardening

**UFW:**

```bash
sudo pacman -S ufw
sudo ufw allow ssh
sudo ufw allow http
sudo ufw allow https
sudo ufw enable
```

* SSH: `/etc/ssh/sshd_config`
* Fail2Ban, backups automáticos e SSL via Let’s Encrypt (recomendados).

---

### 7. Estrutura de arquivos para backup/documentação

| Serviço    | Caminho no Arch                                                                     |
| ---------- | ----------------------------------------------------------------------------------- |
| NGINX      | `/etc/nginx/nginx.conf`, `/etc/nginx/sites-available/`, `/etc/nginx/sites-enabled/` |
| WireGuard  | `/etc/wireguard/wg0.conf`                                                           |
| PostgreSQL | `/var/lib/postgres/data/postgresql.conf`, `/var/lib/postgres/data/pg_hba.conf`      |
| UFW        | `/etc/ufw/ufw.conf`, `/etc/ufw/user.rules`                                          |
| SSH        | `/etc/ssh/sshd_config`                                                              |

**Exemplo de cópia para local/backup:**

```bash
scp root@<IP_SERVIDOR>:/etc/nginx/nginx.conf .
scp root@<IP_SERVIDOR>:/etc/wireguard/wg0.conf .
scp root@<IP_SERVIDOR>:/var/lib/postgres/data/postgresql.conf .
scp root@<IP_SERVIDOR>:/var/lib/postgres/data/pg_hba.conf .
```

---

### 8. Observações

* **Port Forwarding**: para serviços públicos (sites, APIs).
* **WireGuard VPN**: para serviços privados (Nextcloud, PostgreSQL, SSH).
* Instalação manual proporciona aprendizado profundo; Docker facilita testes rápidos e portfólio.

---

### ⚡ Próximos passos

1. Configurar acesso externo via Port Forwarding.
2. Finalizar VPN para amigos/colaboradores.
3. Continuar documentação do projeto e versão Docker.

---

### 📌 Referências

* [Arch Linux Wiki](https://archlinux.org)
* [NGINX Documentation](https://nginx.org/en/docs/)
* [PostgreSQL Documentation](https://www.postgresql.org/docs/)
* [WireGuard Documentation](https://www.wireguard.com/)
* [Nextcloud Documentation](https://docs.nextcloud.com/)