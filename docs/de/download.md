# Kapitel 11: Download & Installation

Vielen Dank für Ihr Interesse an ATBCmder! ATBCmder ist nativ für **macOS** (`arm64` Apple Silicon und `x86_64` Intel) sowie **Linux** (`x86_64` und `arm64` / `aarch64`) verfügbar. Wählen Sie unten den Abschnitt für Ihr Betriebssystem.

---

## 1. macOS

> [!IMPORTANT]
> **System- und Architekturanforderungen (ab v3.2.0)**  
>
> - **Mac App Store-Version**: Ab **Version 3.2.0** erscheint der Mac App Store-Build ausschließlich für **Apple Silicon (`arm64`)** und erfordert mindestens **macOS 13.0 (Ventura)** (einschließlich macOS 14 Sonoma und macOS 15 Sequoia).  
> - **Eigenständige DMG-Pakete**: Bereitgestellt als separate native **`arm64`-DMG** (Apple Silicon) und **`x86_64`-DMG** (Intel), die beide **macOS 12.0 (Monterey) oder höher** unterstützen.

> [!TIP]
> **90 Tage kostenlos mit vollem Funktionsumfang testen (kein Abo)**  
> Sowohl die Mac App Store-Version als auch die eigenständigen DMG-Pakete bieten eine **90-tägige kostenlose Testphase ohne Einschränkungen** – ohne Vorauszahlung und ohne automatische Verlängerung. Bei Gefallen schalten Sie die lebenslange Lizenz per Einmalkauf frei.

| Ihre Mac-Konfiguration | Empfohlene Option | Minimale macOS-Version |
| :--- | :--- | :--- |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 13.0 oder neuer | **Mac App Store** (empfohlen) oder `macos-arm64`-DMG | macOS 13.0 (App Store) / macOS 12.0 (DMG) |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 12 (Monterey) | Eigenständiges **`macos-arm64`-DMG** | macOS 12.0 |
| **Intel (`x86_64`)** + macOS 12.0 oder neuer | Eigenständiges **`macos-x86_64`-DMG** | macOS 12.0 |

*Tipp: Nicht sicher, welchen Chip oder welche macOS-Version Sie nutzen? Klicken Sie oben links auf ** > Über diesen Mac**, um Chip/Prozessor und macOS-Version zu prüfen.*

### 1.1 Mac App Store (empfohlen)

Dies ist die empfohlene Installationsmethode für **Apple Silicon Macs (M1 / M2 / M3 / M4) mit macOS 13.0 oder neuer**. Der Download über den offiziellen Mac App Store bietet automatische Updates im Hintergrund, nativen macOS-Sandbox-Schutz und nahtlose Systemintegration.

- **Mac App Store**: [ATBCmder im Mac App Store herunterladen](https://apps.apple.com/app/atbcmder/id6792398333) *(ab v3.2.0 nur für Apple Silicon `arm64` & macOS 13.0+)*

*Hinweis: Wenn Sie einen **Intel-Mac (`x86_64`)** oder **macOS 12 (Monterey)** verwenden—einschließlich bestehender Mac App Store-Nutzer mit v3.1.0 oder älter, die auf v3.2.0+ aktualisieren möchten—laden Sie bitte das passende eigenständige DMG-Paket unten herunter.*

### 1.2 Eigenständiger DMG-Installer

Wenn Sie einen **Intel-Mac (`x86_64`)** oder **macOS 12 (Monterey)** nutzen oder den direkten Download außerhalb des Mac App Store bevorzugen, laden Sie das zu Ihrer Mac-Architektur passende DMG über einen der folgenden Kanäle herunter (beide unterstützen **macOS 12.0 oder höher**):

- **GitHub Releases**: [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **Download-Mirror**: [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)
  - **`ATBCmder-<version>-macos-arm64.dmg`**: Für Apple Silicon Macs (M1 / M2 / M3 / M4, macOS 12.0+)
  - **`ATBCmder-<version>-macos-x86_64.dmg`**: Für Intel-Macs (`x86_64`, macOS 12.0+)

*Hinweis: Bei der Installation über DMG fordert Sie macOS Gatekeeper beim ersten Start möglicherweise auf, das Öffnen der App unter **Systemeinstellungen > Datenschutz und Sicherheit** zu bestätigen.*

### 1.3 Vollständigen Festplattenzugriff gewähren

ATBCmder ist ein Dateiverwaltungstool und erfordert vom Benutzer explizite Berechtigungen zur Datenträgerverwaltung. Bitte folgen Sie diesen Schritten: 

1. Klicken Sie auf das Apple-Symbol in der oberen linken Ecke Ihres Bildschirms und wählen Sie **Systemeinstellungen** (oder „Systemeinstellungen“ bei älteren macOS-Versionen). 
2. Navigieren Sie im linken oder rechten Menü zu **Datenschutz und Sicherheit**. 
3. Scrollen Sie nach unten und wählen Sie **Vollständiger Festplattenzugriff**. 
4. Suchen Sie die Anwendung (**ATBCmder**) in der Liste und schalten Sie den Schalter um, um sie einzuschalten. Wenn die Anwendung nicht in der Liste enthalten ist, klicken Sie unten auf die Schaltfläche **+**, um sie manuell hinzuzufügen. 
5. Das System fordert Sie auf, Ihr Mac-Anmeldekennwort einzugeben oder Touch ID zu verwenden, um die Änderungen zu bestätigen.

---

## 2. Linux

ATBCmder läuft nativ unter **Wayland** und **X11** (`QT_QPA_PLATFORM` ist standardmäßig auf `wayland;xcb` gesetzt) auf **`x86_64`**- (`amd64`) sowie **`arm64`**- (`aarch64`) Linux-Distributionen:

- **`x86_64` (`amd64`)**: `glibc >= 2.28`, `libstdc++` (`GLIBCXX >= 3.4.25`) — Ubuntu 20.04+, Debian 10+, Fedora 36+, RHEL / AlmaLinux / Rocky Linux 8+, openSUSE Leap 15+, Arch Linux.
- **`arm64` (`aarch64`)**: `glibc >= 2.31`, `libstdc++` (`GLIBCXX >= 3.4.28`) — Ubuntu 20.04+, Debian 11+, Raspberry Pi OS Bullseye+, Fedora 36+, RHEL / AlmaLinux / Rocky Linux 9+, Arch Linux ARM.

### 2.1 Installation über offizielle Paketquellen (empfohlen)

Durch die Installation aus unseren GPG-signierten Repositories wird ATBCmder in die Paketverwaltung Ihrer Distribution integriert, sodass künftige Releases automatisch mit den Systemupdates aktualisiert werden.

#### Ubuntu / Debian / Linux Mint / Deepin (`apt` — `amd64` & `arm64`)

1. Signaturschlüssel und Paketquelle einmalig hinzufügen:
   ```bash
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.gpg | sudo tee /usr/share/keyrings/atbcmder.gpg >/dev/null
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.sources | sudo tee /etc/apt/sources.list.d/atbcmder.sources >/dev/null
   ```

2. ATBCmder installieren:
   ```bash
   sudo apt update
   sudo apt install atbcmder
   ```

- **Aktualisieren**: `sudo apt update && sudo apt install --only-upgrade atbcmder`
- **Deinstallieren**: `sudo apt remove atbcmder`

#### Fedora / RHEL / Rocky Linux / AlmaLinux (`dnf` — `x86_64` & `aarch64`)

1. Repository-Definition hinzufügen und ATBCmder installieren (`dnf` importiert und prüft den GPG-Schlüssel bei der Erstinstallation automatisch):
   ```bash
   sudo curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.repo -o /etc/yum.repos.d/atbcmder.repo
   sudo dnf install atbcmder
   ```

- **Aktualisieren**: `sudo dnf upgrade`
- **Deinstallieren**: `sudo dnf remove atbcmder`

#### openSUSE (`zypper` — `x86_64` & `aarch64`)

1. Signaturschlüssel importieren, Repository hinzufügen und ATBCmder installieren:
   ```bash
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper addrepo -f https://aitobox.github.io/ATBCmder/atbcmder.repo
   sudo zypper refresh
   sudo zypper install atbcmder
   ```

- **Aktualisieren**: `sudo zypper update atbcmder`
- **Deinstallieren**: `sudo zypper remove atbcmder`

#### Arch Linux / Manjaro / EndeavourOS

- **Direkt aus einer Release-`PKGBUILD` bauen** (`PKGBUILD` von [GitHub Releases](https://github.com/aitobox/ATBCmder/releases) herunterladen):
  ```bash
  makepkg -si
  ```

- **Über einen AUR-Helper** *(sobald `atbcmder-bin` im AUR veröffentlicht ist)*:
  ```bash
  yay -S atbcmder-bin    # oder: paru -S atbcmder-bin
  ```

- **Deinstallieren**: `sudo pacman -R atbcmder-bin`

### 2.2 Manuelles Herunterladen und Installieren der Pakete

Wenn Sie eine Offline-Installation bevorzugen, keine externen Paketquellen hinzufügen können oder über keine Root-Rechte verfügen (portables AppImage / `.tar.gz`), laden Sie das zu Ihrer Distribution und CPU-Architektur passende Paket hier herunter:

- **GitHub Releases**: [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **Download-Mirror**: [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)

*(Prüfen Sie Ihre Architektur mit `uname -m`: `x86_64` entspricht `amd64` / `x86_64`; `aarch64` entspricht `arm64` / `aarch64`.)*

1. **Lokales `.deb`-Paket für Debian / Ubuntu** (`x86_64` oder `arm64`):
   ```bash
   sudo apt update
   sudo apt install ./ATBCmder-<version>-linux-x86_64.deb    # bzw. -linux-arm64.deb auf ARM64
   ```
   Installiert das Paket `atbcmder` nach `/opt/atbcmder`, stellt `atbcmder` unter `/usr/bin/atbcmder` bereit und registriert das Desktop-Starter-Symbol.

2. **Lokales `.rpm`-Paket für Fedora / RHEL / openSUSE** (`x86_64` oder `arm64`):
   ```bash
   # Fedora / RHEL / Rocky / AlmaLinux
   sudo dnf install ./ATBCmder-<version>-linux-x86_64.rpm    # bzw. -linux-arm64.rpm auf ARM64

   # openSUSE (für signierte RPM-Verifizierung zuerst den GPG-Schlüssel importieren)
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper install ./ATBCmder-<version>-linux-x86_64.rpm    # bzw. -linux-arm64.rpm auf ARM64
   ```
   *Tipp: Bevorzugen Sie `dnf` oder `zypper` gegenüber reinem `rpm -i`, damit gemeinsame Desktop-Abhängigkeiten (`libxcb-cursor`, `mesa-libGL` usw.) automatisch aufgelöst werden.*

3. **Portables AppImage** (`x86_64`, keine Root-Rechte erforderlich):
   ```bash
   chmod +x ATBCmder-<version>-linux-x86_64.AppImage
   ./ATBCmder-<version>-linux-x86_64.AppImage
   ```
   Falls auf Ihrem System FUSE 2 (`libfuse2` / `libfuse2t64`) fehlt, starten Sie es ohne FUSE:
   ```bash
   ./ATBCmder-<version>-linux-x86_64.AppImage --appimage-extract-and-run
   ```

4. **Portables Binärarchiv (`.tar.gz` — `x86_64` & `arm64`, keine Root-Rechte erforderlich)**:
   ```bash
   tar -xzf ATBCmder-<version>-linux-x86_64.tar.gz    # oder -linux-arm64.tar.gz
   ./ATBCmder-<version>-linux-x86_64/bin/atbcmder
   ```
   Optional: Verlinken Sie `./bin/atbcmder` nach `~/.local/bin/atbcmder` und kopieren Sie `atbcmder.desktop` / `atbcmder.svg` nach `~/.local/share/`.

5. **Prüfsummen verifizieren & Aktualisierung**:
   - Prüfen Sie jedes heruntergeladene Paket vor der Installation mit der zugehörigen `.sha256`-Datei:
     ```bash
     sha256sum -c ATBCmder-<version>-linux-x86_64.tar.gz.sha256
     ```

   - **Updates**: Portable `.AppImage`- und `.tar.gz`-Builds unterstützen **In-App-Updates** (**Hilfe → Nach Updates suchen**, verifiziert über SHA-256 und Ed25519-`.sig`). `.deb`-, `.rpm`- und AUR-Installationen zeigen in der App **nur Benachrichtigungen** an und werden sauber über `apt`, `dnf`, `zypper` oder `makepkg`/AUR aktualisiert.

---

## 3. Leitfaden zur Paketbenennung bei Releases

Alle herunterladbaren Release-Pakete für macOS und Linux folgen dem einheitlichen Schema **`ATBCmder-<version>-<platform>-<arch>.<ext>`** (während die internen Debian-/RPM-Metadaten weiterhin den Paketnamen `atbcmder` verwenden, sodass Befehle wie `sudo apt install atbcmder` und `sudo dnf install atbcmder` unverändert bleiben).

| Dateiname unter GitHub Releases | Plattform | Architektur | Format / Zweck |
|---|---|---|---|
| `ATBCmder-<ver>-macos-arm64.dmg` | macOS 12+ | Apple Silicon (`arm64`) | Eigenständiges macOS-Disk-Image-Installationsprogramm |
| `ATBCmder-<ver>-macos-x86_64.dmg` | macOS 12+ | Intel (`x86_64`) | Eigenständiges macOS-Disk-Image-Installationsprogramm |
| `ATBCmder-<ver>-macos-arm64.pkg` | macOS 13+ | Apple Silicon (`arm64`) | Signiertes Mac-App-Store-PKG (Apple Silicon) |
| `ATBCmder-<ver>-macos-universal.pkg` | macOS 12+ | Universal (`arm64` + `x86_64`) | Signiertes universelles Mac-App-Store-PKG |
| `ATBCmder-<ver>-linux-x86_64.AppImage` | Linux | `x86_64` | Portables Einzeldatei-AppImage |
| `ATBCmder-<ver>-linux-x86_64.tar.gz` | Linux | `x86_64` | Portables Archiv zum Entpacken und Starten |
| `ATBCmder-<ver>-linux-arm64.tar.gz` | Linux | `arm64` / `aarch64` | Portables Archiv zum Entpacken und Starten |
| `ATBCmder-<ver>-linux-x86_64.deb` | Debian / Ubuntu | `x86_64` (`amd64`) | Natives `.deb`-Paket (Paketname: `atbcmder`) |
| `ATBCmder-<ver>-linux-arm64.deb` | Debian / Ubuntu | `arm64` (`aarch64`) | Natives `.deb`-Paket (Paketname: `atbcmder`) |
| `ATBCmder-<ver>-linux-x86_64.rpm` | Fedora / RHEL / openSUSE | `x86_64` | Natives `.rpm`-Paket (Paketname: `atbcmder`) |
| `ATBCmder-<ver>-linux-arm64.rpm` | Fedora / RHEL / openSUSE | `arm64` (`aarch64`) | Natives `.rpm`-Paket (Paketname: `atbcmder`) |
| `PKGBUILD`, `.SRCINFO` | Arch Linux | `x86_64` | AUR- / `makepkg`-Build-Rezept (nutzt `linux-x86_64.tar.gz`) |
| `*.sha256`, `*.sig`, `checksums.txt`, `latest.json` | Alle | Alle | Integritätsprüfsummen, Ed25519-Signaturen und Updater-Manifest |
| `Packages`, `Packages.gz`, `Release`, `Release.gpg`, `InRelease`, `atbcmder.gpg`, `atbcmder.asc` | Linux (APT) | `amd64`, `arm64` | GPG-signierte flache APT-Repository-Metadaten (automatisch von `apt` genutzt; bei manuellem Download ignorierbar) |

> [!NOTE]
> **Ältere Releases (`3.5.0` / `3.5.1` und früher)** verwendeten ältere Dateinamen wie `ATBCmder-3.5.0-arm64.dmg`, `ATBCmder-3.5.0-x86_64.AppImage`, `atbcmder_<ver>_amd64.deb` / `_arm64.deb` sowie `atbcmder-<ver>-1.x86_64.rpm` / `.aarch64.rpm`. Der integrierte Updater von ATBCmder akzeptiert sowohl ältere als auch einheitliche Dateinamen.
