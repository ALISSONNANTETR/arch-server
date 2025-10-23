**6) Docker (tentativa e resolução)**

- Tentativa inicial com yay apresentou erro de mirror; resolvido com pacman -Syyu / ajustar reflector e mirrors.

- Inicialmente, dockerd falhou por problemas de overlay/nf_tables — diagnosticado e corrigido (opções: instalar kernel com suporte ou fuse-overlayfs). Você informou que Docker ficou funcional depois (obrigado pelo update).

- docker e docker-compose instalados; usuário adicionado ao grupo docker.

> Status: 🟢 OK.