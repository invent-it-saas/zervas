# Changelog

## 1.0.1 – 2026-12-25

- The hosting panel API is part of Enterprise: without an Enterprise license the app no longer creates API clients,
  changes their rights or rotates their keys. Existing clients can still be viewed, revoked and deleted.

## 1.0.0 – 2026-12-25

First public release.

- Desktop app for Windows 10/11 and 64-bit Linux; servers with Debian 12, Debian 13 or Ubuntu 24.04 (x86_64, aarch64)
- 51 signed modules: web hosting (customers, subscriptions, websites, nginx, Apache, PHP, SFTP, app catalog),
  certificates (ACME with certbot, acme.sh or lego, including external account binding), DNS zones, mail, databases
  and caches, Docker with stacks and Portainer, Node.js and PM2, Proxmox VE, Proxmox Backup Server, Calagopus
  (experimental), security advisor with CVE matching, firewall, fail2ban, SSH hardening, backups with restic, borgmatic
  or kopia, monitoring with exporters, Prometheus and Grafana, patch rollout and release upgrade
- Plans with diff before every change, automatic rollback, drift detection and history on the server
- Encrypted vault for connections and keys with PIN, passphrase or Windows Hello
- Optional AI assistant with your own key (Anthropic, Mistral or a self-hosted OpenAI-compatible endpoint)
- Settings › Help and legal with links to documentation, legal pages, support and a report path for AI content
- Release builds trust only the INVENT-IT release key for `zervasd` and modules (see [docs/security.md](docs/security.md))
