# Installing DB CommanderX Studio on Linux (`.deb`)

## Supported Distributions (`amd64` / `x86_64`)
- **Ubuntu** 20.04, 22.04, 24.04+
- **Linux Mint** 20, 21, 22+
- **Debian** 11 (Bullseye), 12 (Bookworm)+
- **Pop!_OS**, **Elementary OS**, **Zorin OS**, and other Debian/Ubuntu derivatives
- **ChromeOS** (via the built-in Debian Linux Development Environment)

> **No external Java required:** The `.deb` installer includes a bundled Java 17 runtime.

---

## 1. Download & Verify Integrity

Download the `.deb` file and `SHA256SUMS.txt` from the [Latest Release](https://github.com/asepnet93/db-commanderx-studio/releases/latest), then verify the checksum:

```bash
sha256sum -c SHA256SUMS.txt
```

Expected output:
```text
db-commanderx-studio_<version>-1_amd64.deb: OK
```

---

## 2. Install or Upgrade

```bash
sudo apt install ./db-commanderx-studio_*_amd64.deb
```

*(Alternatively, `sudo dpkg -i db-commanderx-studio_*_amd64.deb` followed by `sudo apt -f install` if any system graphics library is missing.)*

Upgrading to a newer `.deb` version automatically replaces the application binaries while preserving your local saved connections and preferences.

---

## 3. Launch

- Open **DB CommanderX Studio** from your desktop application menu (under **Development** or **Utilities**), or launch from terminal:
  ```bash
  /opt/db-commanderx-studio/bin/db-commanderx-studio
  ```

---

## 4. Uninstall

```bash
sudo apt remove db-commanderx-studio
```
