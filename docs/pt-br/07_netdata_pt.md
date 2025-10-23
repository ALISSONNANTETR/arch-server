**7) Netdata (monitoramento)**

- Instalado (sudo pacman -S netdata).

- Serviço habilitado e iniciado (systemctl enable --now netdata).

- Painel acessível localmente em http://<IP_DO_SERVIDOR>:19999.

- Porta 19999 adicionada ao UFW para acesso na LAN quando necessário; recomendação de restringir por IP.

Status: 🟢 OK — painel funcionando na LAN.