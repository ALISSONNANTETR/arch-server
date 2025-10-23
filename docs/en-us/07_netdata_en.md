**7) Netdata (monitoring)**

- Installed (sudo pacman -S netdata).

- Service enabled and started (systemctl enable --now netdata).

- Dashboard accessible locally at http://<SERVER_IP>:19999.

- Port 19999 added to UFW for LAN access when needed; IP restriction recommended.

Status: 🟢 OK — Dashboard working on LAN.