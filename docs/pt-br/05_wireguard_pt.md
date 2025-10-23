**5) WireGuard (VPN) — instalação e diagnóstico**

- wireguard-tools instalado.

- Geração de chaves (servidor e cliente) executada.

- Arquivo /etc/wireguard/wg0.conf criado com:

    - [Interface] Address = 10.0.0.1/24 ListenPort = 51820 PrivateKey = ...

    - PostUp / PostDown para sysctl (ativar net.ipv4.ip_forward) aplicados.

- Serviço ativado: systemctl enable --now wg-quick@wg0 → interface subiu (Active: active (exited)).

- wg show mostra peers adicionados, com AllowedIPs configurados.

- Problemas encontrados:

    - Cliente Windows: ping 10.0.0.1 retornou Request timed out.

    - Depois de ajustes, DBeaver passou a tentar conexão via VPN mas retornou Connection refused (indicando que PostgreSQL não estava aceitando nesse IP) — ajustado posteriormente em postgresql.conf.

    - Em alguns momentos o Arch perdeu o IPv4 (nenhum inet mostrado), o que derrubou SSH e conexões.

    - No estado atual: VPN está ativa no servidor, mas o túnel não está roteando corretamente (handshake / AllowedIPs ou regras de firewall/iptables incompletas). Também faltavam regras PostUp com iptables ou NAT dependendo do cenário.

- Observações sobre configuração:

    - PostUp = sysctl -w net.ipv4.ip_forward=1 é usado para permitir roteamento no kernel.

    - Recomendado adicionar PostUp/PostDown com iptables (FORWARD accept e MASQUERADE) apenas se for necessário NAT/mascaramento; se você quer que a VPN seja apenas acesso à rede interna/serviços, é possível configurar só rotas e permitir wg0 no firewall.

> Status: 🟠 Parcial — WireGuard levantou, mas ainda não é possível acessar devido ao port forwarding pendente.