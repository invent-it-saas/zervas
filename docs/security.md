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
