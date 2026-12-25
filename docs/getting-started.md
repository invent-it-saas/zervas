# Getting started

You need one server with Debian 12, Debian 13 or Ubuntu 24.04 that your computer reaches over SSH, and an account on it
with key login: root, or a user with passwordless sudo for the first installation of `zervasd`.

## 1. Create the vault

On the first start Zervas creates its encrypted vault. Choose a 6-digit PIN or a passphrase; on Windows you can also
unlock with Windows Hello. Write down the **recovery code** it shows: without it a forgotten PIN cannot be reset.
The vault holds your connections and SSH keys and never leaves your computer.

## 2. Add a key

Open **Connections and keys**. Either **generate an ed25519 key** and copy its public key into
`~/.ssh/authorized_keys` of the server user, or **import** the private key you already use for that server.

## 3. Connect a server

Choose **Connect a server**, enter host, port and user, select the key, save and connect. On the first connection
Zervas shows the server's host key fingerprint. Compare it with the server (`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`)
and choose **Trust and connect**. From then on the key is pinned; a changed host key stops the connection.

Zervas now installs its signed helper `zervasd` on the server. Nothing keeps running afterwards: `zervasd` is started
over SSH for each call and exits.

## 4. Look around

The **server overview** shows system data, live graphs, the security status, the installed modules and the latest
changes. The **security wizard** suggests a sensible baseline for a new server.

Servers set up before Zervas can be **taken over**: Zervas scans them read-only and you decide per site, database and
service what it manages. Servers run by another hosting panel are only shown, never changed.

## 5. Install a module

Open **Manage modules**, pick a module (for example nginx or Docker) and its settings. Zervas shows a **plan with a
diff** of every file and command. Nothing happens before you apply it. After applying, the service is checked; if a
restart fails, the previous state comes back.

Every change is listed under **History**, where you can roll it back.

## 6. Next steps

- Hosting: install a web server and PHP, then create **customers**, **subscriptions** and **websites**.
- Certificates: install an ACME client (certbot, acme.sh or lego) and the **Certificates** module.
- Monitoring: install **Monitoring** and pick one output for alarms.
- Backup: install restic, borgmatic or kopia and create a job under **Backup**.
- Many servers: use groups, the fleet overview and the **patch rollout**.

All modules: [modules.md](modules.md).
