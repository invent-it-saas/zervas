# Changelog

## 1.2.0 – 2026-12-27

- **Update Zervas on all servers.** One button in the fleet overview updates `zervasd` and every module with a newer
  version on all servers (or one group): canaries first, then the rest in waves with a pause in between. The first
  failed update stops the rollout; the failed module is rolled back on its server. A module that had failed before the
  update does not stop the rollout. Servers in read-only mode get the new `zervasd` only. Servers above the license
  limit are listed but left out.
- The patch rollout can also cover all servers at once instead of one group.
- Module configuration: the update filter shows a card for every update it counts, including modules with their own
  page, which lead to the module management.
- License: a check that the license service refuses without a known reason (for example a blocked request on the
  way) no longer removes the license from the computer. It counts as "not reachable", and the 14-day offline limit
  applies.

## 1.1.0 – 2026-12-27

- **Sandbox for PHP-FPM and nginx, on by default.** A read-only system for the service, no new privileges, limited
  capabilities. Three levels: on, immutable (also `chattr +i` on every managed file, with
  `zervasd immutable release|restore|status` and an apt hook) and off. Existing servers get it on their next apply of
  the PHP or nginx module; the plan shows the change. See [docs/security.md](docs/security.md).
- PHP `mail()` goes through msmtp to the local mail server when the sandbox is on.
- **Mail limit per subscription** (`mail_per_hour` on plans and subscriptions, default 200 per hour, 0 = no limit),
  counted by a source address that nftables enforces.
- Security advisor: SBX-01 (nginx) can be fixed with one click, new SBX-02 for PHP-FPM.
- Fixes from user testing: module configuration shows the same update count as the menu; taking over a server shows a
  spinner while it works and marks the last step as done; "Take over server" leaves the menu once done; Disconnect
  works on the first click; list fields (for example admin IP addresses) accept line breaks while typing.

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
