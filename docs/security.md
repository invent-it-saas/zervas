# Security model

Zervas is built so that a server managed with it has **no new attack surface**: no web panel, no open port, no daemon.

## On your computer

- Connections and SSH keys are stored in an **encrypted vault**, unlocked with a PIN, a passphrase or Windows Hello.
  On Windows the device secret of the vault is kept in the Windows Credential Manager.
- Logins use **SSH keys only**. A server's host key is pinned on first use; if it changes, Zervas refuses to connect.
- The app talks **directly** to your servers. We receive no server data, no keys and no telemetry.
  The only connection to INVENT-IT is the license check (see [licensing.md](licensing.md)).

## On the server

- `zervasd` is a small static binary. It is started over SSH for each call, works and exits.
  It listens on no port.
- Every module and the module catalog are **signed** with the INVENT-IT release key (minisign, Ed25519).
  `zervasd` verifies each signature before a module touches the server, and the app verifies `zervasd` itself
  before uploading it. Release builds trust only the release key:

  ```
  untrusted comment: minisign public key: 15477ACEA786E167
  RWRn4YanznpHFf4VXoLVoqPVWuQOLB1U4RXBfwTrty3SYwWadTn7uEXE
  ```

- Third-party software comes from the distribution, the vendor's signed repository, or an upstream release pinned by
  version and checksum (container images by digest).

## Web services in a sandbox

Since 1.1.0 PHP-FPM and nginx run in a systemd sandbox by default (setting `sandbox.level` in the PHP and nginx
modules):

- **on** (default): the service sees a read-only system (`ProtectSystem=strict`) and may write only where it has to
  (site directories, sessions, sockets, logs, paths you add). `NoNewPrivileges` stops it from gaining rights through
  sudo or setuid programs, and it keeps only the capabilities it needs. Code injected through a website cannot change
  the system or reach other subscriptions.
- **immutable**: on, plus every file Zervas manages for the module gets the immutable flag (`chattr +i`). Zervas
  clears and sets it around its own changes, and an apt hook releases it while packages are installed. When you work
  on the server without Zervas, run `sudo zervasd immutable release` first; `sudo zervasd immutable restore` or the
  next apply sets it again. `sudo zervasd immutable status` lists the files.
- **off**: no sandbox, at your own risk.

On hosts where systemd cannot set up namespaces (some containers) the sandbox stays off by itself, and the security
advisor reports it (SBX-01 nginx, SBX-02 PHP). In the sandbox, PHP `mail()` sends through msmtp to a mail server on
127.0.0.1 port 25, which the mail module provides.

Mail that websites send counts against a limit per subscription (`mail_per_hour`, default 200): each subscription
sends from its own loopback address, enforced by nftables, and Rspamd or Exim count per address. Fake sender
addresses do not get around it.

## Changes

- Every change is computed as a **plan** and shown with a diff before anything is applied.
- New configuration is checked with the software's own test (for example `nginx -t`, `postfix check`) before reload.
- If a restart or health check fails, the **previous state is restored** automatically.
- **SSH and firewall** changes revert after 120 seconds unless a new connection confirms them, so a wrong rule cannot
  lock you out.
- Desired state and history are stored on the server. Files changed by hand are reported as **drift** and are never
  overwritten silently.

## AI assistant

The assistant is optional and off until you enter your own API key (Anthropic, Mistral or a self-hosted
OpenAI-compatible endpoint). Requests go directly from the app to that provider. Terminal output is sent only when you
allow it; passwords, keys and tokens are redacted before sending. The assistant never types into the terminal and
nothing it proposes runs before you confirm. Inappropriate answers can be reported under
**Settings › Help and legal › Report inappropriate AI content**.

## Reporting a vulnerability

See [SECURITY.md](../SECURITY.md).
