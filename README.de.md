<div align="center">

<img src="assets/zervas-icon.png" alt="Zervas" width="112" height="112">

# Zervas

**Linux-Server per SSH verwalten. Ohne Panel auf dem Server.**

Websites und Kunden, Mail, Datenbanken, Container, Zertifikate, Backups, Monitoring und Sicherheit
für Debian und Ubuntu, aus einer Desktop-App für Windows und Linux.

[![Aktuelles Release](https://img.shields.io/github/v/release/invent-it-saas/zervas?label=release&color=2563eb)](https://github.com/invent-it-saas/zervas/releases/latest)
[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-9NFFKVT4DTNC-0078d4?logo=microsoft&logoColor=white)](https://apps.microsoft.com/detail/9NFFKVT4DTNC)
[![Plattformen](https://img.shields.io/badge/App-Windows%2010%2F11%20%7C%20Linux%20x86__64-555)](#installation)
[![Server](https://img.shields.io/badge/Server-Debian%2012%20%7C%20Debian%2013%20%7C%20Ubuntu%2024.04-a81d33)](#voraussetzungen)
[![Kostenlos privat](https://img.shields.io/badge/kostenlos-privat%2C%202%20Server-16a34a)](#preise)

[Website](https://zervas.invent-it.eu/de/) ·
[Download](https://github.com/invent-it-saas/zervas/releases/latest) ·
[Dokumentation (EN)](docs/README.md) ·
[Fehler melden](https://github.com/invent-it-saas/zervas/issues/new/choose) ·
[English](README.md)

<br>

<img src="assets/screenshots/fleet-de.webp" alt="Zervas-Flottenübersicht mit Last, Speicher, Platten, Updates, Zertifikaten und Drift je Server" width="900">

</div>

---

## Warum Zervas

Hosting-Panels installieren auf jedem Server eine Weboberfläche, eine Datenbank und einen Dienst, öffnen dafür einen Port
und übernehmen ab dann deine Konfiguration. Zervas macht es umgekehrt.

| | Zervas |
|---|---|
| :no_entry_sign: **Kein Panel auf dem Server** | Keine Weboberfläche, kein offener Port, kein Dienst, der auf Anfragen wartet. Ein kleiner signierter Helfer, `zervasd`, wird per SSH gestartet, erledigt seine Arbeit und beendet sich. |
| :mag: **Jede Änderung ist ein Plan** | Du siehst zuerst Plan und Diff. Die neue Konfiguration wird mit dem Test der Software geprüft (zum Beispiel `nginx -t`); schlägt ein Neustart fehl, kommt der vorige Stand zurück. |
| :house: **Deine Server bleiben deine** | Die Konfiguration liegt als normale Dateien an den üblichen Orten. Handänderungen erscheinen als Drift, statt überschrieben zu werden. Hörst du mit Zervas auf, laufen deine Server unverändert weiter. |
| :lock: **Nichts verlässt deinen Rechner** | Verbindungen und SSH-Schlüssel liegen in einem verschlüsselten Tresor auf deinem Rechner. Wir bekommen keine Serverdaten, keine Schlüssel und keine Telemetrie; die einzige Verbindung zu uns ist die Lizenzprüfung der App. |
| :package: **Signierte Module** | Jeder Bereich ist ein von uns signiertes Modul, das `zervasd` prüft, bevor es den Server anfasst. Fremdsoftware kommt aus der Distribution, dem signierten Repository des Herstellers oder einem festgelegten, per Prüfsumme verifizierten Release. |

## Screenshots

<table>
<tr>
<td width="50%"><img src="assets/screenshots/server-de.webp" alt="Serverübersicht"><br><b>Serverübersicht</b><br>Sicherheitsbefunde, Systemdaten, Live-Graphen, installierte Module und die letzten Änderungen.</td>
<td width="50%"><img src="assets/screenshots/websites-de.webp" alt="Websites"><br><b>Websites</b><br>PHP-Anwendungen, statische Seiten und Reverse Proxys mit PHP-Version, Webserver und Zertifikat.</td>
</tr>
<tr>
<td><img src="assets/screenshots/catalog-de.webp" alt="Modulkatalog"><br><b>Modulkatalog</b><br>Signierte Module mit Updates, Drift und Abhängigkeiten auf einen Blick.</td>
<td><img src="assets/screenshots/security-de.webp" alt="Sicherheitsberater"><br><b>Sicherheitsberater</b><br>Befunde mit Ein-Klick-Lösung, CVE-Abgleich mit bekannter Ausnutzung (CISA KEV) und Sicherheitswert.</td>
</tr>
<tr>
<td><img src="assets/screenshots/containers-de.webp" alt="Container und Stacks"><br><b>Container und Stacks</b><br>Container, Compose-Stacks, Images, Volumes und Netzwerke, mit Warnung für Ports an der Firewall vorbei.</td>
<td><img src="assets/screenshots/monitoring-de.webp" alt="Monitoring"><br><b>Monitoring</b><br>Prüfungen mit Schwellwerten und Verlauf, Alarme an Prometheus, Webhook, Teams oder E-Mail.</td>
</tr>
<tr>
<td colspan="2" align="center"><img src="assets/screenshots/assistant-de.webp" alt="Terminal mit KI-Assistent" width="50%"><br><b>Terminal mit optionalem KI-Assistenten</b><br>Erklärt Ausgaben und schlägt Befehle vor. Er tippt nie ins Terminal; du prüfst und drückst selbst Enter.</td>
</tr>
</table>

## Funktionen

51 signierte Module für Debian 12, Debian 13 und Ubuntu 24.04. Installiert wird nur, was ein Server braucht.
Die vollständige Liste steht in [docs/modules.md](docs/modules.md).

- **Flotte und Betrieb:** Übersicht aller Server mit Live-Werten, Drift und `zervasd`-Version, Gruppen, Auffälligkeiten über alle Server, Patch-Rollout in Wellen, Zervas-Update (zervasd und Module) auf allen Servern in Wellen, Release-Upgrade (Debian 12 auf 13, Ubuntu 22.04 auf 24.04), Übernahme bestehender Server, Verlauf und Rollback, Paketquellen (APT)
- **Webhosting:** Kunden, Tarife und Abonnements mit eigenem Systembenutzer, Limits, Firewall-Regeln und Quota; Websites mit eigenem PHP-FPM-Pool; nginx, Apache oder beides; mehrere PHP-Versionen; SFTP im Chroot; App-Katalog (WordPress, Roundcube); Zertifikate per ACME (certbot, acme.sh, lego, auch mit External Account Binding); DNS-Zonen bei Cloudflare, Hetzner, INWX, deSEC oder per RFC 2136
- **Mail:** Domains, Postfächer mit Quota, Aliase, Weiterleitungen mit SRS, Abwesenheitsnotizen, DKIM, MTA-STS; Postfix oder Exim, Dovecot, Rspamd oder SpamAssassin, ClamAV, Unbound
- **Datenbanken und Caches:** MariaDB, MySQL 8.4 LTS, PostgreSQL, MongoDB; Redis, Valkey, Memcached
- **Container, Node.js und Virtualisierung:** Docker Engine mit Compose-Stacks und Portainer CE über SSH-Tunnel; Node.js 26 LTS und PM2; Proxmox VE 9 (VMs, Container, Snapshots, vzdump-Backups, Konsole); Proxmox Backup Server 4 (Datastores, GC-, Prune- und Verify-Zeitpläne, Pull-Sync); Calagopus (experimentell)
- **Sandbox für PHP und nginx**, ab Werk an: Ein gehacktes WordPress sieht ein schreibgeschütztes System, kommt weder über sudo noch über setuid-Programme an Root-Rechte und erreicht keine anderen Kunden; auf Wunsch sind alle verwalteten Dateien unveränderlich (Immutable-Flag)
- **Sicherheit:** Sicherheitsberater mit Ein-Klick-Lösung, CVE-Abgleich (Debian Security Tracker, Canonical OVAL, CVSS, EPSS, CISA KEV) auch für Docker-Images, SSH-Härtung und Firewall mit automatischem Zurücksetzen nach 120 Sekunden, nftables, fail2ban
- **Backup und Monitoring:** restic, borgmatic oder kopia mit Restore-Test; Prüfungen jede Minute, Alarme an Prometheus, CheckMK, Webhook, Pushover, Teams oder E-Mail; Exporter, zentrales Prometheus und Grafana
- **Werkzeuge:** Terminal mit Tabs, Dateimanager per SFTP, optionaler KI-Assistent mit eigenem Schlüssel (Anthropic, Mistral oder selbst betriebener OpenAI-kompatibler Endpunkt), API für eigene Hosting-Panels (Enterprise), Tresor mit PIN, Passphrase oder Windows Hello

## So funktioniert es

1. **Per SSH-Schlüssel verbinden.** Nur Schlüssel-Login; der Host-Schlüssel des Servers wird beim ersten Mal festgelegt.
2. **`zervasd` einmal installieren.** Die erste Verbindung installiert den signierten Helfer (einmal root oder sudo ohne Passwort). Er läuft nur, wenn die App ihn aufruft.
3. **Plan prüfen.** Du wählst Module und Einstellungen. `zervasd` prüft die Signatur jedes Moduls, zeigt Plan und Diff und testet die neue Konfiguration.
4. **Anwenden oder zurückrollen.** Änderungen werden angewendet, Dienste neu gestartet und geprüft. Schlägt etwas fehl, kommt der vorige Stand zurück.

Mehr dazu in [docs/security.md](docs/security.md).

## Installation

| Plattform | Weg | Updates |
|---|---|---|
| **Windows 10/11** | [Microsoft Store](https://apps.microsoft.com/detail/9NFFKVT4DTNC) (empfohlen) oder `Zervas_<version>_x64-setup.exe` aus den [Releases](https://github.com/invent-it-saas/zervas/releases/latest) | Store oder neues Setup |
| **Debian, Ubuntu** | signiertes apt-Repository (unten) oder das `.deb` aus den Releases | `apt upgrade` |
| **Andere Linux-Systeme (x86_64)** | `Zervas_<version>_amd64.AppImage` aus den Releases | neuer Download |

```bash
curl -fsSL https://downloads.invent-it.eu/zervas/apt/zervas-archive-keyring.gpg \
  | sudo tee /usr/share/keyrings/zervas-archive-keyring.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/zervas-archive-keyring.gpg] https://downloads.invent-it.eu/zervas/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/zervas.list
sudo apt update && sudo apt install zervas
```

Jedes Release hat eine Datei `SHA256SUMS`. Wie du einen Download und die Schlüssel prüfst, steht in
[docs/installation.md](docs/installation.md).

## Voraussetzungen

| | |
|---|---|
| **Dein Rechner** | Windows 10 (ab 1809) oder Windows 11, oder ein 64-Bit-Linux-Desktop (x86_64). macOS wird nicht unterstützt. |
| **Verwaltete Server** | Debian 12, Debian 13 oder Ubuntu 24.04 auf x86_64 oder aarch64; physisch, virtuell oder Cloud. Die Proxmox-Module brauchen Debian 13. |
| **Zugang** | SSH mit Schlüssel-Login; root oder ein Benutzer mit sudo ohne Passwort für die erste Installation von `zervasd` |
| **Netz** | Dein Rechner erreicht den SSH-Port der Server. Mehr muss nicht offen sein. |

## Preise

| | Free | Advanced | Pro | Enterprise |
|---|---|---|---|---|
| Für | private, nicht gewerbliche Nutzung | Freelancer und kleine Teams | Agenturen und Firmen | Hoster und Teams |
| Server | 2 | 10 | unbegrenzt | unbegrenzt |
| Gewerbliche Nutzung | – | ja | ja | ja |
| Alle Module und Updates | ja | ja | ja | ja |
| Hoster-API | – | – | – | ja |
| Preis (EUR, inkl. USt.) | **0 €** | **19,99 €**/Monat · **199 €**/Jahr · **449 €** einmalig | **59,99 €**/Monat · **599 €**/Jahr | demnächst |

Gekauft wird in der App unter **Einstellungen › Lizenz**. Den Bezahlvorgang wickelt Paddle.com als unser Wiederverkäufer
(Merchant of Record) ab. Die Lizenz wird nur in der App geprüft, nie auf deinen Servern.
[Lizenzbedingungen](https://zervas.invent-it.eu/de/lizenzbedingungen) ·
[Erstattung](https://zervas.invent-it.eu/de/erstattung)

## Hilfe und Feedback

- **Fehler und Wünsche:** [Issue anlegen](https://github.com/invent-it-saas/zervas/issues/new/choose), gern auf Deutsch. Bitte nie Schlüssel, Passwörter oder vollständige Server-Logs posten.
- **Sicherheitslücken:** bitte nicht öffentlich, siehe [SECURITY.md](SECURITY.md).
- **Lizenzen, Käufe, alles andere:** info@invent-it.eu

## Über dieses Repository

Hier liegen die **Dokumentation und die Release-Downloads** von Zervas. Der Quellcode ist nicht öffentlich.
Zervas ist proprietäre Software von [INVENT-IT](https://invent-it.eu); siehe [LICENSE.md](LICENSE.md).

<div align="center">
<sub>© 2026 INVENT-IT · Wegberg · <a href="https://zervas.invent-it.eu/de/impressum">Impressum</a> · <a href="https://zervas.invent-it.eu/de/datenschutz">Datenschutz</a></sub>
</div>
