**4) PostgreSQL (instalação e configuração)**

- Instalado via pacman e cluster inicializado (pasta data criada em /var/lib/postgres/data).

- Usuário (role) criado (postgres e/ou alisson conforme os testes).

- Configurações:

    - postgresql.conf ajustado para listen_addresses = '* (ou localhost,10.0.0.1 quando usando VPN).

    - pg_hba.conf ajustado para permitir conexões (temporariamente 0.0.0.0/0 md5 para testes; depois restrito para VPN 10.0.0.0/24).

- Testes:

    - Conexões funcionaram via DBeaver enquanto clientes estavam na mesma rede local.

    - Depois, ao integrar com VPN, ajustes adicionais feitos (status atual: conectado somente localmente; quando a VPN estiver roteando corretamente, funcionará via 10.0.0.1).

- Senha do role postgres definida via ALTER USER postgres WITH PASSWORD '...' / \password.

> Status: 🟢 OK — banco rodando, acessível na LAN; integração final com VPN pendente (dependente do roteamento WireGuard).