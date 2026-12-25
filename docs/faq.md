# Frequently asked questions

**Does anything run permanently on my servers?**
No Zervas daemon and no Zervas port. `zervasd` runs only while the app calls it over SSH. What does run is the software
you choose with the modules, such as nginx, PHP-FPM or a database, and, if you enable monitoring, a systemd timer for
the checks.

**Do you receive data from my servers?**
No. The app connects directly from your computer to your servers. We receive no server data, no SSH keys and no
telemetry. The only connection to us is the license check of the app. Details are in the
[privacy policy](https://zervas.invent-it.eu/privacy).

**Which servers can I manage?**
Debian 12, Debian 13 and Ubuntu 24.04 on x86_64 or aarch64, physical, virtual or cloud. The release upgrade module also
moves Ubuntu 22.04 to 24.04. Proxmox VE and Proxmox Backup Server need Debian 13.

**Is there a macOS version?**
No. Zervas runs on Windows 10/11 and on 64-bit Linux desktops.

**What happens when my subscription ends?**
Your servers keep running unchanged. Zervas continues as the free version and manages as many servers as the free
version allows; the configuration stays on the servers.

**Can I use the free version commercially?**
No. The free version is for private, non-commercial use on up to 2 servers. Any commercial use needs Advanced, Pro or
Enterprise.

**Can I take over servers that were set up without Zervas?**
Yes. Zervas scans a server read-only for web servers, PHP, databases and sites and lets you decide what to take over.
Servers managed by another hosting panel are only shown and never changed.

**What if I change a file by hand?**
Zervas reports it as drift, with a diff, and lets you adopt the change or reset the file. It never overwrites a manual
change silently.

**Do I need the AI assistant?**
No, it is optional and off until you enter your own API key. Requests go directly from the app to the provider you
choose; its costs are billed by that provider and are not part of the Zervas price.

**Can I use Zervas on several computers?**
Yes. You activate further computers of your own from the app; a confirmation link is sent to the e-mail address of the
purchase. A license is personal: plans for several admins (Enterprise) follow with the team administration.

**How do refunds work?**
Purchases are handled by Paddle as Merchant of Record. Consumers have a statutory 14-day right of withdrawal. See the
[refund policy](https://zervas.invent-it.eu/refunds).

**Where is the source code?**
Zervas is proprietary software; this repository holds the documentation and the release downloads.
