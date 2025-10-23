**2) Remote Access / SSH**

- OpenSSH installed and SSHD service enabled (systemctl enable --now sshd).

- SSH key authentication configured (key generation on Windows + authorized_keys on the server).

- SSH port changed (recommended option; you made the change and tested it).

- Recommendations applied: use tmux for persistent sessions.

> Status: 🟢 OK;