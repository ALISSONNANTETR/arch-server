**5) WireGuard (VPN) — Installation and Diagnostics**

- Wireguard-tools installed.

- Key generation (server and client) performed.

- File /etc/wireguard/wg0.conf created with:

- [Interface] Address = 10.0.0.1/24 ListenPort = 51820 PrivateKey = ...

- PostUp / PostDown for sysctl (enable net.ipv4.ip_forward) applied.

- Service enabled: systemctl enable --now wg-quick@wg0 → interface up (Active: active (exited)).

- wg show shows added peers, with AllowedIPs configured.

- Problems encountered:

- Windows client: ping 10.0.0.1 returned Request timed out.

- After adjustments, DBeaver started attempting to connect via VPN but returned Connection refused (indicating that PostgreSQL was not accepting connections on that IP) — later adjusted in postgresql.conf.

- At times, Arch lost IPv4 (no inet displayed), which dropped SSH and connections.

- In the current state: VPN is active on the server, but the tunnel is not routing correctly (handshake/AllowedIPs or incomplete firewall/iptables rules). PostUp rules with iptables or NAT were also missing, depending on the scenario.

- Configuration notes:

- PostUp = sysctl -w net.ipv4.ip_forward=1 is used to enable routing in the kernel.

- Recommended adding PostUp/PostDown with iptables (FORWARD accept and MASQUERADE) only if NAT/masquerading is required; If you want the VPN to only access the internal network/services, you can configure only routes and allow wg0 in the firewall.

> Status: 🟠 Partial — WireGuard has been raised, but access is still not possible due to pending port forwarding.