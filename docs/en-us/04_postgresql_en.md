**4) PostgreSQL (installation and configuration)**

- Installed via pacman and initialized the cluster (data folder created in /var/lib/postgres/data).

- User (role) created (postgres and/or alisson according to tests).

- Settings:

- postgresql.conf adjusted to listen_addresses = '*' (or localhost, 10.0.0.1 when using VPN).

- pg_hba.conf adjusted to allow connections (temporarily 0.0.0.0/0 md5 for testing; later restricted to 10.0.0.0/24 for VPN).

- Tests:

- Connections worked via DBeaver while clients were on the same local network.

- Later, when integrating with VPN, additional adjustments were made (current status: locally connected only; when VPN is routing correctly, it will work via 10.0.0.1).

- Postgres role password set via ALTER USER postgres WITH PASSWORD '...' / \password.

> Status: 🟢 OK — database running, accessible on LAN; final VPN integration pending (dependent on WireGuard routing).