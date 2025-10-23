**3) NGINX — web server (manual configuration)**

- Installed NGINX via pacman (sudo pacman -S nginx).

- Manually created structure (Debian-style practice):

- /etc/nginx/sites-available/ (created)

- etc/nginx/sites-enabled/ (symbolic links to enable sites)

- Included include /etc/nginx/sites-enabled/*; in /etc/nginx/nginx.conf.

- Created site1 and site2:

- Folders: /var/www/site1, /var/www/site2

- Test index.html files created with tee

- Configs:

- /etc/nginx/sites-available/site1.conf

- /etc/nginx/sites-available/site2.conf

- Symbolic links to sites-enabled.

- Fixes:

- Commented out the default server block in nginx.conf when it caused a conflict (remember: location only within server).

- Fixed try_files / root issues when NGINX served the default page.

- Local Hosts:

- Edited C:\Windows\System32\drivers\etc\hosts on the client to map site1.local and site2.local to the server IP for local testing.

- Tests:

- nginx -t and systemctl restart nginx used for validation.

- Result: Sites served locally via local IP and names.

> Status: 🟢 OK — NGINX serving site1 and site2 on the LAN. External access pending (due to lack of port forwarding).