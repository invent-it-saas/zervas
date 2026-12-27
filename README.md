<div align="center">

<img src="assets/zervas-icon.png" alt="Zervas" width="112" height="112">

# Zervas

**Manage your Linux servers over SSH. Without a panel on the server.**

Websites and customers, mail, databases, containers, certificates, backups, monitoring and security
for Debian and Ubuntu, from a desktop app on Windows and Linux.

[![Latest release](https://img.shields.io/github/v/release/invent-it-saas/zervas?label=release&color=2563eb)](https://github.com/invent-it-saas/zervas/releases/latest)
[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-9NFFKVT4DTNC-0078d4?logo=microsoft&logoColor=white)](https://apps.microsoft.com/detail/9NFFKVT4DTNC)
[![Platforms](https://img.shields.io/badge/app-Windows%2010%2F11%20%7C%20Linux%20x86__64-555)](#install)
[![Servers](https://img.shields.io/badge/servers-Debian%2012%20%7C%20Debian%2013%20%7C%20Ubuntu%2024.04-a81d33)](#requirements)
[![Free for private use](https://img.shields.io/badge/free-private%20use%2C%202%20servers-16a34a)](#pricing)

[Website](https://zervas.invent-it.eu) ·
[Download](https://github.com/invent-it-saas/zervas/releases/latest) ·
[Documentation](docs/README.md) ·
[Report a bug](https://github.com/invent-it-saas/zervas/issues/new/choose) ·
[Deutsch](README.de.md)

<br>

<img src="assets/screenshots/fleet.webp" alt="Zervas fleet overview with load, memory, disk, updates, certificates and drift for every server" width="900">

</div>

---

## Contents

- [Why Zervas](#why-zervas)
- [Screenshots](#screenshots)
- [Features](#features)
- [How it works](#how-it-works)
- [Install](#install)
- [Requirements](#requirements)
- [Pricing](#pricing)
- [Documentation](#documentation)
- [Support and feedback](#support-and-feedback)
- [About this repository](#about-this-repository)

## Why Zervas

Hosting panels install a web interface, a database and a daemon on every server, open a port for it and own your
configuration from then on. Zervas works the other way round.

| | Zervas |
|---|---|
| :no_entry_sign: **No panel on the server** | No web interface, no open port, no daemon waiting for requests. A small signed helper, `zervasd`, is started over SSH, does its work and exits. |
| :mag: **Every change is a plan** | You see the plan and the diff first. The new configuration is checked with the software's own test (for example `nginx -t`), and if a restart fails, the previous state comes back. |
| :house: **Your servers stay yours** | Configuration is written as plain files in the usual places. Manual edits show up as drift instead of being overwritten. Stop using Zervas and your servers keep running unchanged. |
| :lock: **Nothing leaves your computer** | Connections and SSH keys live in an encrypted vault on your computer. We receive no server data, no keys and no telemetry; the only connection to us is the license check of the app. |
| :package: **Signed modules** | Every area is a module signed by us and verified by `zervasd` before it touches the server. Third-party software comes from the distribution, the vendor's signed repository or a pinned, checksum-verified release. |

## Screenshots

<table>
<tr>
<td width="50%"><img src="assets/screenshots/server.webp" alt="Server overview"><br><b>Server overview</b><br>Security findings, system data, live graphs, installed modules and the latest changes.</td>
<td width="50%"><img src="assets/screenshots/websites.webp" alt="Websites"><br><b>Websites</b><br>PHP applications, static sites and reverse proxies with PHP version, web server and certificate.</td>
</tr>
<tr>
<td><img src="assets/screenshots/catalog.webp" alt="Module catalog"><br><b>Module catalog</b><br>Signed modules with updates, drift and dependencies at a glance.</td>
<td><img src="assets/screenshots/security.webp" alt="Security advisor"><br><b>Security advisor</b><br>Findings with a one-click fix, CVE matching with known exploitation (CISA KEV) and a security score.</td>
</tr>
<tr>
<td><img src="assets/screenshots/containers.webp" alt="Containers and stacks"><br><b>Containers and stacks</b><br>Containers, compose stacks, images, volumes and networks, with a warning for ports that bypass the firewall.</td>
<td><img src="assets/screenshots/monitoring.webp" alt="Monitoring"><br><b>Monitoring</b><br>Checks with thresholds and state history, alarms to Prometheus, a webhook, Teams or e-mail.</td>
</tr>
<tr>
<td colspan="2" align="center"><img src="assets/screenshots/assistant.webp" alt="Terminal with AI assistant" width="50%"><br><b>Terminal with optional AI assistant</b><br>Explains output and suggests commands. It never types into the terminal; you check and press Enter yourself.</td>
</tr>
</table>

## Features

51 signed modules for Debian 12, Debian 13 and Ubuntu 24.04. Install only what a server needs.
The complete list is in [docs/modules.md](docs/modules.md).

<details open>
<summary><b>Fleet and operations</b></summary>

- **Fleet overview** with live load, RAM, disk, pending updates, failed units, shortest certificate lifetime, drift and `zervasd` version; servers in groups
- **Insights** across all servers: failed units and modules, full disks, pending security updates, reboots required, hand-made changes
- **Patch rollout** in waves; the first failed job or red health check stops the rollout
- **Update Zervas on all servers**: `zervasd` and modules in waves, canaries first; the first failed update stops it
- **Release upgrade** from Debian 12 to 13 or Ubuntu 22.04 to 24.04, only after backup, snapshot and pre-checks are confirmed
- **Take over existing servers**: a read-only scan, then you decide per site, database and service what Zervas manages; servers run by another hosting panel stay read-only
- **Drift detection, history and rollback**: every change is recorded on the server with who, what and when
- **Package sources (APT)**: repositories, signing keys, pins, held packages, updates and cleanup
</details>

<details>
<summary><b>Web hosting</b></summary>

- **Customers, plans and subscriptions**: own system user, home, CPU, memory and process limits, outgoing firewall rules and disk quota per subscription
- **Websites** with their own user, document root, virtual host and PHP-FPM pool; PHP apps, static sites and reverse proxies
- **nginx, Apache** or nginx in front of Apache for `.htaccess`; HTTP/2 and HTTP/3, TLS profiles
- **PHP** in several versions side by side, `php.ini` overrides and FPM settings
- **SFTP** in a chroot per site, request protection with rate limits and user-agent rules
- **App catalog**: WordPress and Roundcube from signed templates with pinned checksums and a health check
- **Certificates**: Let's Encrypt and other ACME CAs (including external account binding) through certbot, acme.sh or lego; uploaded or self-signed certificates
- **DNS zones** and DNS-01 validation at Cloudflare, Hetzner, INWX, deSEC or any RFC 2136 server
</details>

<details>
<summary><b>Mail</b></summary>

- Mail domains, mailboxes with quota, aliases, forwards with SRS, vacation replies
- DKIM per domain, outgoing rate limits, MTA-STS and the DNS records each domain needs, checked against DNS
- Building blocks of your choice: Postfix or Exim, Dovecot, Rspamd or SpamAssassin, ClamAV, dkimpy-milter, PostSRSd, a local Unbound resolver
</details>

<details>
<summary><b>Databases and caches</b></summary>

- MariaDB, MySQL 8.4 LTS, PostgreSQL and MongoDB, from the distribution or the vendor's repository
- Databases and users with generated passwords and privilege levels; removing an entry never deletes data
- Redis, Valkey and Memcached, bound to loopback by default
</details>

<details>
<summary><b>Containers, Node.js and virtualization</b></summary>

- **Docker Engine** with Compose from the official Docker repository; containers, images, volumes and networks with live logs, start, stop, restart, inspect and a shell
- **Compose stacks** from signed templates or your own compose file, checked before every apply; a warning for ports Docker publishes past the firewall
- **Portainer CE** on 127.0.0.1, opened through an SSH tunnel
- **Node.js 26 LTS** from the signed nodejs.org release and **PM2** with processes, logs, start, restart and reload, under its own systemd unit
- **Proxmox VE 9**: node status, virtual machines and containers with their IP addresses, start, shutdown, reboot, snapshots, backups with `vzdump`, storages, tasks and the console; the web interface through an SSH tunnel with a pinned certificate
- **Proxmox Backup Server 4** on Debian 13: datastores with garbage collection, prune and verify schedules and pull sync jobs; the web interface reachable only from loopback and the networks you allow
- **Calagopus** game server panel (experimental)
</details>

<details>
<summary><b>Security</b></summary>

- **Sandbox for PHP and nginx**, on by default: a hacked WordPress sees a read-only system, cannot gain root through sudo or setuid programs and cannot reach other customers; optionally every managed file is immutable
- **Security advisor**: SSH, firewall, intrusion prevention, kernels, updates and services with the actual value, a one-click fix or a documented exception
- **CVE matching** of installed packages and of packages inside local Docker images against the Debian Security Tracker or Canonical OVAL data, with CVSS, EPSS and CISA KEV
- **SSH hardening** (keys only, no weak algorithms) and **firewall** changes revert after 120 seconds unless a new connection confirms them
- **nftables firewall** that follows the installed modules, **fail2ban** for SSH, web and mail logins
- Patches, security score and a security wizard for new servers
</details>

<details>
<summary><b>Backup and monitoring</b></summary>

- **Backups** with restic, borg (borgmatic) or kopia in one job model: paths, websites and subscriptions with database dumps first; local, SFTP (for example a Hetzner Storage Box) or S3; retention, schedule, restore test and restore
- **Monitoring** every minute from a systemd timer: CPU, memory, disks, units, services, certificates, updates, firewall, mail queue and customer limits
- **Alarms** to Prometheus, CheckMK, a webhook (for example Alertmanager), Pushover, Microsoft Teams or e-mail, with 30 days of history
- **Exporters** for web servers, PHP-FPM, databases, caches, mail, fail2ban and Docker behind one protected port; central **Prometheus and Grafana** with ready dashboards through an SSH tunnel
</details>

<details>
<summary><b>Tools</b></summary>

- Terminal with tabs and a file manager over SFTP, on the same SSH connection
- **AI assistant (optional)** with your own key for Anthropic (Claude), Mistral or a self-hosted OpenAI-compatible endpoint; reads terminal output only when you allow it and redacts passwords, keys and tokens before sending
- **Hosting panel API** (Enterprise): API keys for your own panels or scripts, with rights enforced on the server and an audit log
- Encrypted vault for connections and keys, unlocked with PIN, passphrase or Windows Hello
</details>

## How it works

```mermaid
flowchart LR
    A["Zervas app<br/>(your computer)<br/>encrypted vault with SSH keys"] -- "SSH (key login,<br/>pinned host key)" --> B["zervasd<br/>started per call,<br/>exits afterwards"]
    B -- "verifies signature,<br/>plans, checks, applies" --> C["nginx, PHP-FPM, Postfix,<br/>MariaDB, Docker, ...<br/>plain config files"]
    B -. "desired state<br/>and history" .-> D[("state on<br/>the server")]
```

1. **Connect by SSH key.** Key login only; the server's host key is pinned on first use.
2. **Install `zervasd` once.** The first connection installs the signed helper (root or passwordless sudo once). It runs only when the app calls it.
3. **Review the plan.** You pick modules and settings. `zervasd` verifies each module's signature, shows the plan and the diff and checks the new configuration.
4. **Apply or roll back.** Changes are applied, services restarted and checked. If something fails, the previous state comes back.

More in [docs/security.md](docs/security.md).

## Install

| Platform | How | Updates |
|---|---|---|
| **Windows 10/11** | [Microsoft Store](https://apps.microsoft.com/detail/9NFFKVT4DTNC) (recommended), or `Zervas_<version>_x64-setup.exe` from the [releases](https://github.com/invent-it-saas/zervas/releases/latest) | Store, or a new setup |
| **Debian, Ubuntu** | signed apt repository (below) or the `.deb` from the releases | `apt upgrade` |
| **Other Linux (x86_64)** | `Zervas_<version>_amd64.AppImage` from the releases | new download |

**apt repository (Debian and Ubuntu desktops):**

```bash
curl -fsSL https://downloads.invent-it.eu/zervas/apt/zervas-archive-keyring.gpg \
  | sudo tee /usr/share/keyrings/zervas-archive-keyring.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/zervas-archive-keyring.gpg] https://downloads.invent-it.eu/zervas/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/zervas.list
sudo apt update && sudo apt install zervas
```

Every release has a `SHA256SUMS` file. How to check a download and the key fingerprints are in
[docs/installation.md](docs/installation.md).

## Requirements

| | |
|---|---|
| **Your computer** | Windows 10 (1809 or later) or Windows 11, or a 64-bit Linux desktop (x86_64). macOS is not supported. |
| **Managed servers** | Debian 12, Debian 13 or Ubuntu 24.04 on x86_64 or aarch64; physical, virtual or cloud. Proxmox VE and Proxmox Backup Server modules need Debian 13. |
| **Access** | SSH with key login; root or a user with passwordless sudo for the first installation of `zervasd` |
| **Network** | Your computer reaches the servers' SSH port. Nothing else needs to be open. |

## Pricing

| | Free | Advanced | Pro | Enterprise |
|---|---|---|---|---|
| For | private, non-commercial use | freelancers and small teams | agencies and companies | hosting providers and teams |
| Servers | 2 | 10 | unlimited | unlimited |
| Commercial use | – | yes | yes | yes |
| All modules and updates | yes | yes | yes | yes |
| Hosting panel API | – | – | – | yes |
| Price (EUR, incl. VAT) | **€0** | **€19.99**/month · **€199**/year · **€449** lifetime | **€59.99**/month · **€599**/year | coming soon |

You buy in the app under **Settings › License**. The checkout is run by Paddle.com, our reseller and Merchant of Record.
The license is checked in the app only, never on your servers. Details: [docs/licensing.md](docs/licensing.md),
[terms](https://zervas.invent-it.eu/terms), [refund policy](https://zervas.invent-it.eu/refunds).

## Documentation

| | |
|---|---|
| [Installation](docs/installation.md) | Store, setup, apt, AppImage, checking downloads |
| [Getting started](docs/getting-started.md) | first server, first module, first website |
| [Modules](docs/modules.md) | all 51 modules by area |
| [Security model](docs/security.md) | SSH, signatures, rollback, what stays on your computer |
| [Licensing](docs/licensing.md) | plans, activation, offline use, devices |
| [FAQ](docs/faq.md) | common questions |
| [Changelog](CHANGELOG.md) | what changed in each release |

## Support and feedback

- **Bugs and feature requests:** [open an issue](https://github.com/invent-it-saas/zervas/issues/new/choose). Please never post keys, passwords or full server logs.
- **Security issues:** please do not open a public issue, see [SECURITY.md](SECURITY.md).
- **Licenses, purchases, everything else:** info@invent-it.eu

## About this repository

This repository holds the **documentation and the release downloads** of Zervas. The source code is not public.
Zervas is proprietary software by [INVENT-IT](https://invent-it.eu); see [LICENSE.md](LICENSE.md).

<div align="center">
<sub>© 2026 INVENT-IT · Wegberg, Germany · <a href="https://zervas.invent-it.eu/imprint">Imprint</a> · <a href="https://zervas.invent-it.eu/privacy">Privacy</a></sub>
</div>
