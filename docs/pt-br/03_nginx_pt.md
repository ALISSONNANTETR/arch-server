**3) NGINX — servidor web (configuração manual)**

- Instalou NGINX via pacman (sudo pacman -S nginx).

- Estrutura criada manualmente (prática Debian-style):

    - /etc/nginx/sites-available/ (criadas)

    - etc/nginx/sites-enabled/ (links simbólicos para habilitar sites)

    - Incluiu include /etc/nginx/sites-enabled/*; em /etc/nginx/nginx.conf.

- Criou site1 e site2:

    - Pastas: /var/www/site1, /var/www/site2

    - Arquivos index.html de teste criados com tee

    - Configs:

        - /etc/nginx/sites-available/site1.conf

        - /etc/nginx/sites-available/site2.conf

    - Links simbólicos para sites-enabled.

- Ajustes:

    - Comentou o server block padrão do nginx.conf quando causou conflito (lembrar: location só dentro de server).

    - Corrigiu problemas de try_files / root quando o NGINX servia a página padrão.

- Hosts locais:

    - Editou C:\Windows\System32\drivers\etc\hosts no cliente para mapear site1.local e site2.local ao IP do servidor para testes locais.

- Testes:

    - nginx -t e systemctl restart nginx usados para validação.

    - Resultado: sites servidos localmente via IP e nomes locais.

> Status: 🟢 OK — NGINX servindo site1 e site2 na LAN. Acesso externo pendente (por ausência de port forwarding).