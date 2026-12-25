# Installation

Zervas runs on your computer. The servers you manage need nothing but SSH; see [Requirements](../README.md#requirements).

## Windows

**Microsoft Store (recommended):** [Zervas in the Microsoft Store](https://apps.microsoft.com/detail/9NFFKVT4DTNC).
The package is signed by Microsoft and updates come through the Store.

**Setup file:** `Zervas_<version>_x64-setup.exe` from the [latest release](https://github.com/invent-it-saas/zervas/releases/latest).
It installs for the current user without administrator rights. A new version is installed by running the new setup.

## Debian and Ubuntu

The signed apt repository keeps Zervas up to date with `apt upgrade`:

```bash
curl -fsSL https://downloads.invent-it.eu/zervas/apt/zervas-archive-keyring.gpg \
  | sudo tee /usr/share/keyrings/zervas-archive-keyring.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/zervas-archive-keyring.gpg] https://downloads.invent-it.eu/zervas/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/zervas.list
sudo apt update && sudo apt install zervas
```

Check the repository key before you trust it. Its fingerprint is

```
BD60 20D3 2C5D 19C8 7998  4600 B3D7 460D 6B26 4008
```

```bash
gpg --show-keys /usr/share/keyrings/zervas-archive-keyring.gpg
```

The same public key is in this repository as [keys/apt-archive.asc](../keys/apt-archive.asc).

Without the repository: download `Zervas_<version>_amd64.deb` from the releases and install it with
`sudo apt install ./Zervas_<version>_amd64.deb`.

## Other Linux distributions

`Zervas_<version>_amd64.AppImage` runs on most x86_64 desktops:

```bash
chmod +x Zervas_*_amd64.AppImage
./Zervas_*_amd64.AppImage
```

macOS is not supported.

## Checking a download

Every release has a `SHA256SUMS` file with the checksums of all its files.

Linux:

```bash
sha256sum --ignore-missing -c SHA256SUMS
```

Windows (PowerShell), then compare with the line in `SHA256SUMS`:

```powershell
Get-FileHash .\Zervas_1.0.1_x64-setup.exe -Algorithm SHA256
```

## Removing Zervas

Uninstall the app as usual (Windows: Settings › Apps; Debian/Ubuntu: `sudo apt remove zervas`). Your servers keep
running unchanged. The vault with your connections and keys stays in your user profile until you delete it.
