**6) Docker (attempt and resolution)**

- Initial attempt with yay presented a mirror error; resolved with pacman -Syyu / adjust reflector and mirrors.

- Initially, dockerd failed due to overlay/nf_tables issues — diagnosed and fixed (options: install supported kernel or fuse-overlayfs). You reported that Docker was functional afterward (thanks for the update).

- docker and docker-compose installed; user added to the docker group.

> Status: 🟢 OK.