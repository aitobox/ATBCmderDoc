# Kapitel 11: Download & Installation

Vielen Dank für Ihr Interesse an ATBCmder! ATBCmder ist nativ für **macOS** (`arm64` Apple Silicon und `x86_64` Intel) sowie **Linux** (`x86_64` und `arm64` / `aarch64`) verfügbar. Wählen Sie unten den Abschnitt für Ihr Betriebssystem.

---

## 1. macOS

> [!IMPORTANT]
> **System- und Architekturanforderungen (ab v3.2.0)**  
>
> - **Mac App Store-Version**: Ab **Version 3.2.0** erscheint der Mac App Store-Build ausschließlich für **Apple Silicon (`arm64`)** und erfordert mindestens **macOS 13.0 (Ventura)** (einschließlich macOS 14 Sonoma und macOS 15 Sequoia).  
> - **Eigenständige DMG-Pakete**: Bereitgestellt als separate native **`arm64`-DMG** (Apple Silicon) und **`x86_64`-DMG** (Intel), die beide **macOS 12.0 (Monterey) oder höher** unterstützen.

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

- **Aktualisieren**: `sudo apt update && sudo apt upgrade`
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

1. **Lokales `.deb`-Paket für Debian / Ubuntu** (`amd64` oder `arm64`):
   ```bash
   sudo apt update
   sudo apt install ./atbcmder_<version>_amd64.deb    # bzw. _arm64.deb auf ARM64
   ```
   Installiert nach `/opt/atbcmder`, stellt `atbcmder` unter `/usr/bin/atbcmder` bereit und registriert das Desktop-Starter-Symbol.

2. **Lokales `.rpm`-Paket für Fedora / RHEL / openSUSE** (`x86_64` oder `aarch64`):
   ```bash
   # Fedora / RHEL / Rocky / AlmaLinux
   sudo dnf install ./atbcmder-<version>-1.x86_64.rpm    # bzw. .aarch64.rpm auf ARM64

   # openSUSE (für signierte RPM-Verifizierung zuerst den GPG-Schlüssel importieren)
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper install ./atbcmder-<version>-1.x86_64.rpm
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

Plattformübergreifende Installer und portable Archive folgen dem Schema **`ATBCmder-<version>-<platform>-<arch>.<ext>`**, während native `.deb`- und `.rpm`-Pakete den Standardkonventionen von Debian (`<name>_<version>_<arch>.deb`) und RPM (`<name>-<version>-<rel>.<arch>.rpm`) entsprechen, damit Paketmanager sie nativ erkennen.

| Dateiname unter GitHub Releases | Plattform | Architektur | Format / Zweck |
|---|---|---|---|
| `ATBCmder-<ver>-macos-arm64.dmg` | macOS 12+ | Apple Silicon (`arm64`) | Eigenständiges macOS-Disk-Image-Installationsprogramm |
| `ATBCmder-<ver>-macos-x86_64.dmg` | macOS 12+ | Intel (`x86_64`) | Eigenständiges macOS-Disk-Image-Installationsprogramm |
| `ATBCmder-<ver>-macos-arm64.pkg` | macOS 13+ | Apple Silicon (`arm64`) | Signiertes Mac-App-Store-PKG (Apple Silicon) |
| `ATBCmder-<ver>-macos-universal.pkg` | macOS 12+ | Universal (`arm64` + `x86_64`) | Signiertes universelles Mac-App-Store-PKG |
| `ATBCmder-<ver>-linux-x86_64.AppImage` | Linux | `x86_64` | Portables Einzeldatei-AppImage |
| `ATBCmder-<ver>-linux-x86_64.tar.gz` | Linux | `x86_64` | Portables Archiv zum Entpacken und Starten |
| `ATBCmder-<ver>-linux-arm64.tar.gz` | Linux | `arm64` / `aarch64` | Portables Archiv zum Entpacken und Starten |
| `atbcmder_<ver>_amd64.deb` | Debian / Ubuntu | `x86_64` (`amd64`) | Natives `.deb`-Paket |
| `atbcmder_<ver>_arm64.deb` | Debian / Ubuntu | `arm64` (`aarch64`) | Natives `.deb`-Paket |
| `atbcmder-<ver>-1.x86_64.rpm` | Fedora / RHEL / openSUSE | `x86_64` | Natives `.rpm`-Paket |
| `atbcmder-<ver>-1.aarch64.rpm` | Fedora / RHEL / openSUSE | `arm64` (`aarch64`) | Natives `.rpm`-Paket |
| `PKGBUILD`, `.SRCINFO` | Arch Linux | `x86_64` | AUR- / `makepkg`-Build-Rezept (nutzt `linux-x86_64.tar.gz`) |
| `*.sha256`, `*.sig`, `checksums.txt`, `latest.json` | Alle | Alle | Integritätsprüfsummen, Ed25519-Signaturen und Updater-Manifest |
| `Packages`, `Packages.gz`, `Release`, `Release.gpg`, `InRelease`, `atbcmder.gpg`, `atbcmder.asc` | Linux (APT) | `amd64`, `arm64` | GPG-signierte flache APT-Repository-Metadaten (automatisch von `apt` genutzt; bei manuellem Download ignorierbar) |

> [!NOTE]
> **Ältere Releases (`3.5.0` und früher)** verzichteten bei macOS-DMG/PKG- und Linux-AppImage-Dateinamen auf das Token `-macos-` / `-linux-` (z. B. `ATBCmder-3.5.0-arm64.dmg` und `ATBCmder-3.5.0-x86_64.AppImage`) und stellten für Linux `arm64` ausschließlich `tar.gz`-Archive bereit. Der integrierte Updater von ATBCmder akzeptiert sowohl ältere als auch standardisierte Dateinamen.

## Versionshinweise

### 3.3.0 (13.12.2026)

- Dateübergreifende Zoom-Beibehaltung im Bildbetrachter: Im F3-Bildbetrachter bleiben die aktuelle Zoomstufe und Ansicht beim Wechseln zwischen Bildern erhalten, bis das Fenster geschlossen wird—ideal für Serienansichten und Detailvergleiche (Fixes #410, #412)
- FTP-VFS-Stabilität, Verbindungstrennung & Non-REST-Kompatibilität: Zugriffe auf geteilte FTP-Verbindungen werden serialisiert und Dateikopien erhalten eigene Verbindungen, um Befehlsüberschneidungen auszuschließen (Fixes #417); FTP-Panels verbinden sich automatisch neu, nachdem ein Server eine inaktive Verbindung getrennt hat (Fixes #415, #416); Kopieren auf FTP-Servern ohne `REST`-Unterstützung ermöglicht (Fixes #411, #414)
- Catch-up-Poll-Worker unter Scandir-Guard: Der Hintergrund-Catch-up-Poll-Worker darf Verzeichnisse nun sauber unter dem GUI-Thread-`scandir`-Guard scannen (Fixes #413)

### 3.2.0 (06.12.2026)

- Natives macOS `getattrlistbulk`-Listing & inkrementelles FSEvents-Watching: Ordnerauflistung auf macOS `getattrlistbulk` mit Ein-String-Namenssortierung umgestellt für deutlich schnelleres Laden großer Verzeichnisse, inklusive Normalisierung negativer APFS-`tv_nsec`-Zeitstempel vor 1970 (Fixes #409); Ordnerüberwachung auf natives `FSEvents` mit gezielter Einzel-Eintrag-Aktualisierung umgestellt und veraltete Timer in Flachansicht/Neuladen gestoppt (Fixes #403, #404)
- Kleinere DMG/PKG-Pakete, schnellerer Start & Leerlauf-Ressourcenfreigabe: DMG- und App-Store-PKG-Größe durch Migration von WebDAV auf `webdavclient3` und Entfernen von `google-genai` deutlich reduziert (Fixes #406) sowie `LSMinimumSystemVersion 13.0` für arm64 App Store PKGs gesetzt; Start durch verzögertes Laden des Stream-Copy-Workers und gecachte Kontrastkorrekturen beschleunigt (Fixes #407); Video-GPU-Speicher, Allocator-Pages und Panel-Zyklen beim Schließen des Viewers freigegeben (Fixes #408) und `atbsys`-Statusüberwachung bei unsichtbarer Status-UI gestoppt
- F3-Audio-Mini-Bar & Viewer/Editor-Stabilität: `F3` auf Audiodateien stellt den Titel nun voran und startet sofort die Wiedergabe bei aktiver Hintergrund-Mini-Bar; Geometrie-Wiederherstellung des Viewers bis zum Aufbau der Oberfläche verzögert und `changeEvent` abgesichert; `QFileSystemWatcher` bei veralteten macOS-`kqueue`-Pfaden zurückgesetzt und „Einstellungen“ im Konfigurationsmenü wiederhergestellt
- VFS-Protokollhärtung & Property-Based-Tests: `verify_ssl`-Prüfung für WebDAV beibehalten und Einhängen verketteter Archive über SMB ermöglicht; Property-Based-Tests für frühere Fixes ergänzt, wodurch fünf subtile Randfehler entdeckt und behoben wurden (Fixes #405)

### 3.1.0 (02.12.2026)

- Dreistufige Modernisierung von F3-Viewer & F4-Editor: Phasen 0–2 der Überarbeitung von Universal-Viewern und Texteditor abgeschlossen, wodurch Stabilität, UI-Konsistenz und Funktionsumfang deutlich gesteigert wurden (Epics #363, #370, #377, Fixes #385, #399, #402); unerwünschtes automatisches Kopieren von Textauswahlen in die Zwischenablage im F4-Editor behoben (Fixes #360, #362)
- Volle RAR/RAR5-Archivunterstützung & vollständige Befehlsparität: Extraktion, Packen, VFS-Durchsuchen und Prüfen von RAR-Archiven inklusive `bsdtar`-Kompatibilität unter macOS 12/13 hinzugefügt (Epic #339, Fixes #344); alle verbliebenen Stub-Befehle in Mark/Sort, File/Panel, Window/Tools und Eject beseitigt, **Script Manager** und **Disk Benchmark** veröffentlicht (Epic #318, Fixes #347–#354) sowie `F9` / `Cmd+R` zum Aktualisieren verknüpft (Fixes #338, #356)
- Laufzeit-Speicher-/CPU-Optimierung & ruckelfreie Fenstergrößenänderung: Umfassende Speicher- und CPU-Optimierungen im laufenden Betrieb senken Grundlast und Ressourcenverbrauch spürbar (Epic #387, Fixes #388–#398, #401); Verzögerungen beim Vergrößern/Verkleinern des Hauptfensters über Zeichen-, Layout- und Ereignispfade beseitigt (#386) sowie Höhen-Endlosschleifen im Eigenschaftendialog und Pfadabschneidungen im Fortschrittsdialog behoben
- macOS-natives Design-Update: Minimalistisches Line-Art-Icon & Retina-Grafiken: Anwendungs- und Tray-Symbol im klaren, minimalistischen Line-Art-Stil neu gestaltet (Fixes #359, #361) und klassische 24x24-Theme-Icons auf Retina-Qualität angehoben (#345); Abstände auf Design-Tokens vereinheitlicht (#334, #335) sowie macOS-Menürollen und Tastenkürzelkonflikte bereinigt (Epics #285, #297, Fixes #329, #332)
- Solides Engineering-Fundament: Authentische 31-Sprachen-Kataloge & Pyright-Gate: Wörtliche Maschinenübersetzungen in allen 31 Sprachkatalogen überprüft und korrigiert (Epic #305, Fixes #336, #337); `pyright`-Typprüfung und Test-Timeouts in die CI integriert (Epic #311, #343); Sync-Worker aus `MainWindow` nach `core/` ausgelagert sowie stille Ausnahmebehandlungen und Signal-Lecks beseitigt (Epics #289, #314, #326, #331)

### 3.0.0 (26.11.2026)

- Responsiver Symbolleisten-Überlauf & UI-Feinschliff: Wiederverwendbarer responsiver Symbolleisten-Überlauf-Controller samt dynamischem Dropdown-Menü für Hauptfenster, Dateipanel-Köpfe und Viewer-Leisten eingeführt, sodass Schaltflächen bei schmalen Fenstern sauber eingeklappt werden (Fixes #274-#276, #278-#280); Kontextmenü am Spaltenkopf zur direkten Spaltenkonfiguration hinzugefügt (Fixes #269, #283), schwebende Pfeil-Overlays für Trackpad-Wischgesten ergänzt (Fixes #267, #282) und Öffnen fokussierter Ordner oder Archive im gegenüberliegenden Panel per `Cmd+Left/Right` ermöglicht (Fixes #261, #270); `QToolButton`-Popup-Styling, Cloud-Formularausrichtung sowie automatisches Zurücksetzen des Schnellfilters bei Verzeichniswechsel/Aktualisierung verfeinert (Fixes #254, #256, #268, #271)
- Überarbeitung von TransferQueue-Engine & „Zur Warteschlange hinzufügen (F2)“: `TransferQueue`-Engine für zuverlässige Ausführung, sofortigen Abbruch, präzise Fortschrittsverfolgung und Aufgabenverlauf gehärtet (Fixes #258, #263); Dialog „Hintergrundvorgänge“ mit stabiler Auswahl, Einzelaufgabenaktionen und Live-Fortschritt neu gestaltet (Fixes #259, #264); `F2`-Warteschlangen-Workflow mit Hauptfenster-Anzeige, Fehlermeldungen und sicherem Beenden vervollständigt (Fixes #260, #266)
- Umfassendes P0/P1/P2-Codebase-Audit (Batches 1–10): 10-teiliges Sicherheits-, Stabilitäts- und Korrektheitsaudit über Dateioperationen, VFS-Protokolle, Universal-Viewer, Editoren, Systemwerkzeuge, Themes und Dialoge abgeschlossen—inklusive sicherem Shell-Quoting, LLM-XML-Schwärzung, Schutz vor Top-Level-Junctions und FIFO-Spezialdateien, `py7zr >= 1.0`-Unterstützung in `SevenZipFileSystem`, Auflösung von `QProcess`-Signalzyklen in `AtbSysBridge` sowie Beseitigung von Qt-Disconnect-Warnungen
- Bereinigung des Befehlssystems & 31-Sprachen-Lokalisierung: Nicht implementierte Stub-Befehle aus UI-Editoren gefiltert, einheitliches Feedback ergänzt, Befehlsaliase verknüpft (Fixes #265, #281) und nicht implementierte Optionen in den Hotlist-Einstellungen ausgeblendet (Fixes #255, #284); `atbcmder.pot` synchronisiert sowie Übersetzungen, Platzhalter-Korrekturen und `.mo`-Kompilierung für alle 31 Sprachen abgeschlossen
- 13-Domain-Testarchitektur, erweitertes Ruff-Gate & Dokumentationsabgleich: Testsuite zur besseren Isolation und Wartbarkeit in 13 Domain-Pakete (`tests/core`, `tests/vfs`, `tests/viewer` usw.) gegliedert (Refs #253, #262); erweitertes `ruff`-CI-Lint-Gate aktiviert und Benutzerhandbücher, Tastenkürzel sowie Release-Dokumentation für 2.4–2.9 synchronisiert

### 2.9.0 (22.11.2026)

- Aktualisiertes interaktives Tutorial & „Pfad eingeben & los“-Schaltfläche: Interaktives Einführungstutorial auf v2.8+-Funktionen wie benutzerdefinierte Spaltenlayouts, Tab-Sperrung und Pinyin-Schnellsuche aktualisiert (Fixes #250); neue Schaltfläche „Vollständigen Pfad eingeben und wechseln“ in der Pfadleiste für direkte Pfadeingabe und sofortige Navigation hinzugefügt (Fixes #247)
- `Cmd+K`-Tab-Sperrumschaltung, Menü-Tastenkürzel & Trackpad-Feinabstimmung: Tastenkürzel im macOS-Tab-Kontextmenü sichtbar gemacht und `Cmd+K` zum schnellen Umschalten der Tab-Sperre eingeführt; Kompatibilität horizontaler Trackpad-Wischgesten verbessert und Auslöseempfindlichkeit präzise abgestimmt (Fixes #185)
- Sandbox-sicherer Systemstatus, klare Bereinigungsergebnisse & Terminal-Übergabe: Sandbox-sichere Top-Processes-Überwachung im Systemstatus aktiviert und Einfrieren der Liste laufender Anwendungen behoben (Fixes #249); Systembereinigung zeigt nun reale Größen und präzise Gründe für beibehaltene Elemente (Fixes #248); Terminalaufrufe unter macOS App Sandbox nutzen nun sicheres Verzeichnisöffnen mit Zwischenablage-Übergabe

### 2.8.0 (15.11.2026)

- Anpassbare Spaltensichtbarkeit und -reihenfolge im Dateipanel: In den Einstellungen unter „Dateiansichten (File Views)“ lassen sich nun Sichtbarkeit und Reihenfolge einzelner Spalten (Größe, Geändert, Attribute, Erweiterung usw.) flexibel festlegen, um das Layout optimal an Arbeitsabläufe und Bildschirmgrößen anzupassen (Fixes #237, #246)
- Umfassende Schutzmaßnahmen für Transfers, Löschvorgänge und Spezialdateien: Transfer-Engines beachten nun konsequent Umbenennen-Antworten und Konfliktrichtlinien (Fixes #226, #236); Netzwerk-VFS-Transfers und -Löschungen folgen niemals Symlinks in Löschvorgänge (Fixes #227, #238); Stream-Kopie und Verzeichnissynchronisation melden unlesbare Teilbäume zuverlässig und blockieren nicht mehr bei FIFOs oder Spezialdateien (Fixes #200, #228, #242); permanentes Löschen von Verzeichnissen ist jetzt abbrechbar und die Papierkorb-Aktion der Speicheranalyse läuft im Hintergrund (Fixes #202, #221); der macOS-Papierkorb-Fallback verhindert AppleScript-Injection sowie das Löschen von Symlink-Zielen und klassifiziert Fehler sowie übersprungene Elemente präzise (Fixes #198, #199, #209, #210)
- Worker-Lebenszyklus, Panel-Interaktion und Speichersicherheit: Fehler behoben, bei dem Such- und Größenberechnungs-Worker nicht abbrechbar waren und das Ersetzen laufender QThreads zum Absturz führte (Fixes #231, #243); direktes Umbenennen in Flach- und Suchansichten aktiviert und verhindert, dass Hintergrundaktualisierungen den Navigationsfokus stehlen (Fixes #230, #240); Speicherpfade in Texteditor und Diff-Viewer gegen Dateibeschädigungen gehärtet (Fixes #232, #241); Anwendung direkt geöffneter Optionen und Vormerken von Favoriten-Tab-Änderungen korrigiert (Fixes #233, #244)
- Lua-Sandbox-Härtung, FTPS-Zertifikatsprüfung & Leistungsoptimierung: Lua-Skripting-Engine mit echtem Ausführungs-Timeout und Sandbox-Isolation ausgestattet (Fixes #207, #225); strikte FTPS-Zertifikatsprüfung und exakte Anmeldedaten-Zuordnung im VFS aktiviert (Fixes #229, #239); Bereinigung des Thumbnail-Festplattencaches, verzögerte SQLite-Zeilenzählung und Markdown-Vorschau-Größenlimit eingeführt (Fixes #204, #222) sowie Verbesserungen bei SMB-Unmount, CSV-Erkennung, JPEG-Qualität und `textutil`-Timeout umgesetzt (Fixes #234, #245)
- Tiefgreifendes Code-Audit, CI-Lint-Gate & Dokumentations-Synchronisierung: Tiefgehendes manuelles Audit der Kernmodule abgeschlossen (Fixes #208, #235) und Detailfehler behoben (Fixes #201, #203); `ruff`-Lint-Gate in die CI integriert und bestehende Lint-Altlasten bereinigt (Fixes #205, #223); `atbcmder.pot`-Übersetzungsvorlagen aktualisiert, deutsche Übersetzungen überprüft (Fixes #206, #224) sowie alle Benutzerhandbücher und Tastenkürzel für 2.5–2.7 synchronisiert

### 2.7.0 (09.11.2026)

- MacBook-Trackpad-Wischgesten für Verlaufsnavigation: Native Unterstützung horizontaler Zwei-Finger-Wischgesten auf MacBook-Trackpads für die Vor- und Zurück-Navigation im Verzeichnisverlauf mit intelligenter Entprellung und Schwellenwerterkennung für ein echtes macOS-Bediengefühl (Fixes #185, #195)
- Tab-Sperrung nach Total Commander-Vorbild & benachbarte Tab-Erstellung: Vollständige Implementierung von Tab-Sperrmodi („Diesen Tab sperren“ und „Gesperrt, aber Verzeichniswechsel erlaubt“), visualisiert durch ein Sternchen `*` im Tab-Titel (Fixes #180, #189); neue Tabs werden nun standardmäßig direkt neben dem aktiven Tab geöffnet, was den parallelen Arbeitsablauf deutlich optimiert (Fixes #177, #191)
- Erweiterte Pinyin-Grenzerkennung & Filtermodus „Nur passende Einträge anzeigen“: Großes Upgrade der Pinyin-Engine in der Schnellsuche zur Erkennung von Initialen und vollständigem Pinyin an beliebigen Zeichengrenzen (Fixes #182, #194); neue Option „Nur passende Dateien/Verzeichnisse anzeigen“ ermöglicht den nahtlosen Wechsel zwischen Live-Navigation und gefilterter Ansicht (Fixes #178, #192)
- Erweiterung des Ansichtsmenüs & ergonomisches Tastenkürzel für Platzbedarf: Neue Aktionen „Alle Dateien anzeigen“ (`Cmd+F10`) und „Benutzerdefinierte Dateien / Erweiterungen anzeigen“ (`Cmd+F11`) im Menü „Ansicht“ (Fixes #181, #193); Standard-Tastenkombination für „Platzbedarf anzeigen“ auf das ergonomische und konfliktfreie `Alt+Shift+Return` aktualisiert (Fixes #179, #196)
- App Store-Sandbox-Härtung für Cloud-Speicher und Terminalaufrufe: Verbesserte Erkennung und Security-Scoped-Bookmark-Berechtigungsabläufe für OneDrive und Cloud-Laufwerke in der macOS App Store-Sandbox (Fixes #187, #188); Shell-Befehle werden im Terminal von Sandbox-Builds zur Vermeidung unbeabsichtigter Ausführung nur noch vorab ausgefüllt (Fixes #183, #190); Beseitigung doppelter Terminalfenster und zsh-Sitzungsfehler sowie Wiederherstellung des korrekten Dock-Icons in `resource/AppIcon.icns` (Fixes #184, #186)

### 2.6.0 (08.11.2026)

- Semantische Lucide-Dateitypsymbole & geteilter Singleton-Cache: Einführung eines modernen Lucide-Symbolsatzes für Code, Dokumente, Medien, Konfigurations- und Archivdateien (Fixes #166, #176); ein hocheffizienter Singleton-Cache senkt Speicher- und CPU-Last beim schnellen Scrollen und in riesigen Verzeichnissen drastisch und sorgt für eine flüssige Darstellung
- Tiefgreifende Modularisierung der Kernarchitektur: Vollständige Entflechtung monolithischer Module: Aufteilung von `fs_model.py` in `fs_entry`, `fs_loaders` und `fs_icons`, Zerlegung von `file_panel.py` in Tabellenansicht, Tabs und Tableiste, Umstrukturierung von `main_window.py` in modulare Mixins sowie Entkopplung des Verzeichnissynchronisations-Dialogs (Refs #130, Fixes #165, #175); beseitigt zirkuläre Importe und verbessert die Testbarkeit nachhaltig
- Umfassender Schutz für Dateioperationen und Datenintegrität: Härtung von `CopyMoveWorker`, `StreamCopyWorker`, `ProcessIOEngine`, `NetworkTransferWorker` und `elevated_helper` durch atomares Überschreiben, Datenverlustschutz beim Verschieben von Symlinks, Pfadüberschneidungsprüfungen und Ordnerkonfliktschutz (Fixes #109-#112, #122, #157, #159-#161, #170, #171); sicheres Speichern im Texteditor über temporäre Dateien, Validierung von 7z/ZIP-Symlinks gegen Pfadüberläufe und Vermeidung von Abstürzen durch Überschreiben von Ordnern (Fixes #164, #174)
- Vollständig asynchrone UI-Reaktionsfähigkeit & Leistungsoptimierung: Deutlich reduzierter Startaufwand durch verzögertes Laden schwerer Abhängigkeiten (Fixes #107); Breadcrumbs, Verzeichnisbaum-Ladevorgänge, VFS-Mounts und Thumbnail-Generierung wurden vollständig aus dem GUI-Thread ausgelagert (Fixes #124, #126, #127, #150, #151); `DirSizeCalculator` unterstützt jetzt sauberen Abbruch (Fixes #158, #168), und Übertragungswarteschlangen können per Esc sofort abgebrochen werden (Fixes #163, #173)
- Modellkonsistenz, Beibehaltung der Auswahl & Sicherheitsmaßnahmen: Zuverlässige Erhaltung von Cursorposition und Mehrfachauswahl über Sortierung, Schnellfilter und Flachansicht hinweg anhand fester Objektidentitäten (Fixes #113, #114, #128, #162, #172); Härtung des Anmeldeinformationsspeichers, Schutz vor PBKDF2-DoS und OAuth-Callback-XSS (Fixes #119-#121, #148), strikte Prüfung von `known_hosts` bei SFTP-Verbindungen (Fixes #117, #138) sowie sicheres Shell-Escaping für Dateiverknüpfungen (Fixes #115, #136)

### 2.5.0 (05.11.2026)

- Modernisierung der Texteditor-Symbolleiste mit Icons und Tooltips: Vollständige Überarbeitung der Editor-Symbolleiste (F4), bei der reine Textschaltflächen durch elegante Vektorsymbole mit aussagekräftigen Tooltips ersetzt wurden (Fixes #105, #106); Tooltips zeigen Befehlsnamen und Tastenkombinationen (Speichern, Rückgängig, Wiederholen, Suchen, Ersetzen, Kodierung) für ein aufgeräumtes Erscheinungsbild und effizientes Arbeiten
- Anzeige von Tastenkombinationen für Verlaufsnavigation und Tab-Kontextmenü: Explizite Anzeige der Shortcuts `Alt+Left` und `Alt+Right` in den Tooltips der Vor-/Zurück-Verlaufsschaltflächen in allen 31 Sprachen; entsprechende Tastenkürzel werden nun direkt neben den Aktionen im Tab-Kontextmenü aufgeführt (Neuer Tab, Tab schließen, Andere Tabs schließen, Tab duplizieren) zur Förderung der Tastaturbedienung
- Schutz bei der Interpreter-Beendigung & Beseitigung von Abstürzen beim Beenden: Neue Sicherheitsprüfungen während des Python-Interpreter-Shutdowns (`sys.is_finalizing()`) verhindern das Ausführen von QThread-Aufräumarbeiten und Event-Filter-Entfernungen während der Freigabephase; verhindert sporadische `SIGABRT`-Abstürze beim Beenden der Anwendung
- Robuste Prozesserfassung bei der privilegierten Systembereinigung: Verbesserte Erkennung von App-Prozessen und Paketmetadaten verhindert, dass einzelne unlesbare Bundles die Gesamterkennung stören oder inaktive Apps fälschlicherweise als unbekannt einstufen; Timeouts für Prozesserfassung und Plist-Parsing erhöht, um zuverlässige Bereinigungen auch bei hoher Systemlast zu gewährleisten

### 2.4.6 (03.11.2026)

- App Store-Sandbox-Anpassung für Systemstatus & Bereinigungswerkzeuge: In restriktiven Sandbox-Umgebungen wechselt das Systemstatus-Panel automatisch in einen Dual-Modus, um laufende GUI-Apps über NSWorkspace mit Original-Icons und Vordergrundstatus anzuzeigen (Fixes #102, #104); Bereinigungsprobleme bei tief verschachtelten Browser-Caches und unbekannten Größen in der Sandbox behoben, mit präziser Größenakkumulation und verlässlicher Statusanzeige (Fixes #101, #103)
- Kanonisierung der Finder-Farbetiketten & vollständige Lokalisierung in 31 Sprachen: Neue Hilfsfunktionen (`get_canonical_tag_name` und `localize_tag_name`) zur Bereinigung interner Index-Suffixe (`\n<id>`); standardisierte Übersetzungen für alle 7 macOS-Farbetiketten (Rot, Orange, Gelb, Grün, Blau, Violett, Grau) in allen 31 Sprachen kompiliert, mit automatischer Anzeige des lokalisierten Namens im Spalten-Tooltip
- Shift+Klick-Auswahlaufhebung im Dateipanel & verfeinerte Suchinteraktion: Unterstützung für Shift+Klick zum stapelweisen Aufheben von Dateiauswahlen hinzugefügt (Fixes #96, #99); der Suchdialog fokussiert beim Öffnen nun standardmäßig direkt das Dateimuster-Eingabefeld (Fixes #94, #98); unbeabsichtigter Suchabbruch durch doppeltes Auslösen der Eingabetaste behoben (Fixes #95, #97); Abstände zwischen Laufwerksauswahl und Tabs optimiert
- Modernisierung der CI/CD-Test- und Release-Workflows: Migration der cloudbasierten macOS-Workflows auf GitHub Actions auf den aktuellen Standard `macos-latest`, zur Gewährleistung aktueller Toolchains bei vollständiger Beibehaltung der selbst gehosteten x86_64-Validierungsmatrix

### 2.4.5 (31.10.2026)

- Intelligente Passwort-Aufforderung bei Netzwerkverbindungen & Sitzungs-Zwischenspeicherung: Neuer Authentifizierungsdialog (`NetworkPasswordDialog`) mit Passwort-Einblendung und Keychain-Speicheroption; vorgeschaltete Überprüfung (`resolve_or_prompt_network_credentials`), die bei nicht gespeicherten Passwörtern für SFTP-, FTP-, SMB- und WebDAV-Verbindungen automatisch zur Passworteingabe auffordert und bei Abbruch sicher zurückkehrt; behebt den Verlust temporärer Passwörter beim Bearbeiten im Verbindungsmanager und behält Zugangsdaten im Sitzungsspeicher (`VFSSessionCache`) für die Dauer der aktuellen Anwendungssitzung bei
- Spaltensortierung per Klick im Netzwerk-VFS-Panel & bidirektionale Pfeilsynchronisierung: Vollständige Implementierung der `sort()`-Methode in `VfsTableModel` analog zu den lokalen Dateipanel-Spalten (Name, Erweiterung, Größe, Änderungsdatum, Attribute) mit Verzeichnissen stets an oberster Stelle; Klick-Sortierung in der Kopfzeile über `DividerHeaderView` (`sectionsClickable`) aktiviert und Sortierpfeile synchron mit Menü- und Hotkey-Sortierbefehlen gehalten
- Umfassendes Audit der Netzwerkarchitektur, Fehlerbehandlung & erweiterte Einstellungen: Beseitigung wechselseitiger Rekursionen zwischen `VFSSessionCache.disconnect` und `VFSManager.remove_from_cache` beim Trennen von Verbindungen; WebDAV-Streaming-Uploads mit expliziter `Content-Length`, sicherer Antwortbeendigung und Bereinigung unvollständiger Dateien bei Abbruch gehärtet; Prüfung von Statusrückgaben und Fehlerkontexten bei Download-, Upload-, Lösch- und Samba-Mount-Workern verstärkt; erweiterte Optionen (SSL/TLS-Prüfung, passiver Modus PASV) in allen 31 Sprachen standardisiert

### 2.4.4 (31.10.2026)

- Absicherung des QThread-Hintergrundthread-Lebenszyklus & Schutz vor GC-Abstürzen: Einführung eines universellen Schutzmechanismus für `QThread` basierend auf PEP 442-Wiederbelebung; verhindert tödliche `SIGABRT`-Abstürze („QThread: Destroyed while thread is still running“), wenn aktive Hintergrundthreads (Verzeichnis-Scan, Pfadprüfung, Dateitransfer) von der Garbage Collection vorzeitig freigegeben werden; Aufräumroutinen in `FileSystemModel` mit `safe_qthread_cleanup` nachhaltig gehärtet
- Rechtefreie globale Hotkeys über Carbon & Normalisierung der Option-Taste: Umstellung der globalen macOS-Tastenkombinationen auf die native Carbon-API `RegisterEventHotKey`; ermöglicht sofortige globale Hotkey-Nutzung ohne umständliche Vergabe von Bedienungshilfen-Rechten (Accessibility) in den Systemeinstellungen; beseitigt Konflikte der Option-Taste (⌥) mit Akzent- und Tottasten unter macOS mit Echtzeiterfassung und Konflikterkennung in den Einstellungen
- Gestochen scharfe Dock-Icons in macOS-Anwendungspaketen: Behebt unscharfe und herunterskalierte App-Icons im macOS-Dock; hochauflösende Icon-Ressourcen werden nun direkt über die native AppKit-Schnittstelle `NSApplication.setApplicationIconImage_` eingebunden und verhindern Qualitätsverluste durch Qt-Downsampling
- Wiederherstellung der Kompatibilität mit macOS 12 (Monterey) & Abhängigkeitsoptimierung: Verfeinerung der PySide6-Versionsgrenzen zur vollständigen Wiederherstellung der Abwärtskompatibilität mit macOS 12 (Monterey), für zuverlässigen Betrieb auf modernen wie älteren Systemen

### 2.4.3 (30.10.2026)

- Erweitertes Suchwerkzeug für kürzlich geänderte Dateien & Ordner: Neues integriertes Systemwerkzeug „Kürzliche Änderungen“ mit nativer Bridge-Unterstützung; bietet flexible Zeitfilter (1 Stunde, 24 Stunden, 7 Tage, 30 Tage) und Mindestgrößenfilter (>1MB, >10MB, >100MB, >1GB); nutzt macOS Spotlight-Metadaten für blitzschnelle Tiefenscans; Suchergebnisse bieten Sofortfilter, Doppelklick-Navigation in Finder oder Panel und direktes Verschieben in den Papierkorb
- Sichere automatische Umbenennung bei Einfügekonflikten & stabile Cloud-Dateisysteme: Beim Einfügen kollidierender Dateien oder Ordner wird automatisch ein nummerierter Suffix (z. B. `name (1).ext`) angehängt, um versehentliches Überschreiben auszuschließen (Fixes #92); Erkennungsfehler bei Google Drive-Dateisystemen behoben (Fixes #87, #91); Dropbox-Abhängigkeiten fest in die macOS-Paketierung integriert (Fixes #90)
- Umfassendes Audit aller 31 Sprachen & Standardisierung von Fachbegriffen: Gründliche Überprüfung und Verfeinerung sämtlicher 31 PO-Sprachdateien, Beseitigung von Zeilenumbruch-Escape-Fehlern und holprigen Maschinenübersetzungen (Fixes #88, #93); Vereinheitlichung von Dateimanager-Fachbegriffen und Neukompilierung aller binären `.mo`-Kataloge
- Verfeinerte native macOS-Benutzerführung & visuelle Details: Schaltflächen in Bestätigungsdialogen folgen nun einheitlich den macOS-Konventionen („Ja/Bestätigen“ vor „Nein/Abbrechen“); überflüssige Haarlinien an den Pfad-Tabs entfernt für ein aufgeräumtes Kapsel-Design; Unschärfe des macOS-Dock-Icons durch Qt-Downsampling behoben und Kontrast der Spaltentrenner verbessert

### 2.4.2 (26.10.2026)

- Überarbeitung des Systembereinigers & anwendungsbezogene Bereinigung: Neue zweistufige Gruppierung (nach Anwendung oder nach Kategorie) zur gezielten Überprüfung und Bereinigung von Caches und Protokollen pro App (Fixes #85); exakte Größenberechnung ohne unbekannte Einträge, Vorabprüfung der Scan-Berechtigungen und visuelle Statusanzeigen (Bereinigt 0 B, Fehler-Tooltips); Schnellzugriffsschaltflächen „Im Finder anzeigen“ und „Im Panel öffnen“ mit Doppelklick-Unterstützung; einheitliche Fenstergeometrie mit dem Festplattenbelegungsanalysator
- atbsys-Privilegierungsbrücke & Dateisystemmessung abgesichert: Synchronisierung der Mole-Sicherheitsprüfungen für Bereinigungs- und Deinstallationspläne (Fixes #80); garantiert exakte Übereinstimmung mit bestätigten Plänen, schützt persönliche/geteilte Daten und speichert Plandateien in der App Store-Sandbox in beschreibbaren Verzeichnissen; korrigierte Erfassung von Hardlinks, APFS-Klonen, CPU-Messungen und Befehls-Timeouts
- macOS-Paketierungspipeline & Multi-Architektur-Härtung: Versions- und Buildnummern über alle Module vereinheitlicht; Go- und Qt-Toolchains auf macOS 12+ Kompatibilität festgelegt; Mach-O-Slice-Verifizierung auf x86_64-Hosts durch Übergabe von `-arch all` korrigiert; codesign-Plist-Parsing gegen Füllbytes geschützt und strikter Abbruch bei Kompilierungs- oder Signierungsfehlern
- Panel-Interaktion, Kontextmenü-Icons & Lokalisierungsfeinschliff: Behebt das unerwünschte Zurückspringen des Fokus und der Bildlaufleiste an den Listenanfang beim Löschen oder Aktualisieren von Dateien (Fixes #81, #82); sanfter Fokusübergang auf Nachbarzeilen bei Beibehaltung der Bildlaufposition; klare Vektorsymbole für alle Kontextmenü-Aktionen ergänzt (Fixes #83, #84); Statuszeile des CSV-Betrachters und Terminologie über alle 31 Sprachen hinweg verfeinert

### 2.4.1 (24.10.2026)

- Überarbeitung der Tabellenkopf-Interaktion & Spaltentrenner im Finder-Stil: Einführung einer dedizierten `DividerHeaderView` für Dateilistenköpfe mit dezenten, vertikal zentrierten Haarlinientrennern zwischen den Spalten für eine saubere visuelle Trennung ohne massive Rahmen; Neugestaltung des `HeaderResizeCursorController` mit einer fehlertoleranten 8px-Trefferzone und strikter Trennung von Spaltensortierung und Größenänderung, wodurch Cursorflackern und Ziehkonflikte beseitigt werden
- Stil-Entprellung und Performance-Optimierung beim Abbrechen im Einstellungsdialog: Verfeinerung des Abbruchverhaltens in den Einstellungen, sodass ein globales Zurücksetzen des Themes nur noch dann ausgeführt wird, wenn das Theme während der Vorschau tatsächlich geändert wurde; verhindert aufwendige Neukompilierungen von Stylesheets und unnötiges Polieren aller UI-Widgets beim Schließen der Einstellungen ohne Theme-Änderungen
- Aktualisierung hochauflösender App-Icons & Behebung der macOS-Packaging-Pipeline: Aktualisierung der offiziellen Logo-Grafiken auf hochauflösende Assets; Behebung eines Problems in macOS DMG-/PKG- und Nuitka-Build-Skripten, durch das `AppIcon.icns` bei Bereinigungsschritten versehentlich entfernt wurde; automatische Erkennung aus dem Standardpfad `.app/Contents/Resources/` gewährleistet gestochen scharfe Symbole im Dock und Finder

### 2.4.0 (23.10.2026)

- Neugestaltung der Dateipanel-Tabs im nativen macOS-Kapseldesign: Vollständige Überarbeitung der Pfadleisten als abgerundete Karten-Kapseln mit Hintergrundschlitz und Hairline-Trennlinie; beseitigt ungleichmäßige Ränder und Schnittfehler; klare visuelle Hierarchie zwischen aktivem Panel (blauer Akzent) und inaktivem Panel (neutralgrau); neue Vektorsymbole für gesperrte Tabs, Home, Root und Suchergebnisse; pixelgenaue Ausrichtung an den Laufwerkswählern bei einheitlicher 28px-Höhe (Fixes #78, #79)
- Intelligente automatische Zeichencodierungserkennung in Viewer und Editor: Neues Erkennungsmodul (`encoding_utils`) kombiniert BOM-Prüfung, chardet-Analyse und Zeichensatzstatistiken; verhindert Zeichensatzprobleme und unlesbaren Text beim Öffnen von GBK-, GB18030-, Big5-, Shift-JIS- und EUC-KR-Dateien im Universal Viewer (F3) und Editor (F4)
- Schlankere Architektur & deutliche Reduzierung der Paketgröße: Vollständige Entfernung der schweren Abhängigkeit `opencv-python-headless` (Einsparung von über 70 MB); Bildverarbeitung und Wasserzeichenentfernung auf Pillow und nativer Apple CoreImage umgestellt; Bereinigung überflüssiger Bibliotheken (libtesseract, libx265) verringert DMG-/PKG-Installationsgrößen und Speicherverbrauch spürbar
- Umfassendes Sicherheitsaudit & erhöhte Kernstabilität: Schutz vor Dateikürzungen beim Kopieren auf identische physische Zieldateien über Pfade oder VFS-Ebenen; Sicherung von Symlinks, Schreibschutzhinweisen und Emoji-/Mehrbyte-Ersetzungen im Texteditor; verfeinertes Pfad-Escaping für `cd`, robustes Multi-Rename, sofortiger Abbruch von Prüfsummenberechnungen, stabilere 7z-Extraktion und Behebung von Bildscanlinien-Abstürzen

### 2.3.9 (22.10.2026)

- Verfeinerung des Standardthemas & moderne UI-Architektur: Einführung semantischer Design-Tokens und Kontrastregeln mit automatischer Anpassung an Hell- und Dunkelmodi; Wiederherstellung farbenfroher Symbole, klassischer blauer Akzente und einheitlicher, kontrastreicher Zustände für Markierungen und Hover-Effekte; vollflächige Standardsymbolleiste mit nativem Menüüberlauf bei verlässlicher Erhaltung benutzerdefinierter Leistenkonfigurationen; optimierter Laufwerkswähler mit grünen Kapazitätsbalken; semantische Befehlszeile standardmäßig ausgeblendet, Lesezeichen-Popups auf Panelbreite begrenzt und Tastenkürzel-Badges vereinheitlicht
- Automatische Erkennung von Archivcodierungen & Kopieren aus ZIP-Panels: Beseitigung von Zeichensatzproblemen und fehlerhaften Dateinamen bei Nicht-UTF-8-Archiven (GBK, GB18030, CP936 usw.) beim Komprimieren und Entpacken (Fixes #74); intelligente Zeichensatzanalyse beim Durchsuchen und Extrahieren von ZIP-Dateien integriert; direktes Kopieren ausgewählter Einträge aus virtuellen ZIP-Panels wird nun vollständig unterstützt
- Maximale Breitenbegrenzung für Verzeichnissynchronisation & Stabilität: Sinnvolle Breitenbegrenzung für den Synchronisationsdialog eingeführt, um ein unbegrenztes horizontales Strecken der Tabellen bei großen Vergleichen zu verhindern (Fixes #76); verbesserte Zuverlässigkeit und Teststabilität auf ARM64- und x86_64-Plattformen
- Verbesserte Barrierefreiheit (a11y) & Terminal-Kontextaktion: Alle Symbolleistenaktionen mit barrierefreien Namen versehen und Tastatursteuerung ausgebaut; neuer Kontextmenüeintrag „Systemterminal öffnen“ im Dateipanel zum direkten Starten im aktuellen Verzeichnis; Aktualisierung aller 31 Sprachkataloge für neue Steuerelemente und Kapazitätsanzeigen

### 2.3.8 (20.10.2026)

- Überarbeitung der Dateipanel-Interaktion & visuelle Trennung: Vollständige Überarbeitung der Zeilen-Delegates mit dezenter, transluzenter Hervorhebung und abgerundeten Rändern, um Maus-Hover und tatsächliche Dateiauswahl klar voneinander abzugrenzen (Fixes #72); Beseitigung von Rechtsklick-Verzögerungen bei gleichzeitigem Erhalt bestehender Auswahlen (Fixes #60); neue Kontextmenüeinträge „Neue Datei“ (Shift+F4) und „Neuer Ordner“ (F7) mit vollständiger Übersetzung in 31 Sprachen (Fixes #61, #70); automatisches Zurücksetzen der Dateiauswahl beim Verzeichniswechsel zur Vermeidung von Fehlbedienungen (Fixes #67)
- Terminal-Ausführung aus der Befehlszeile & nahtlose Pfadnavigation: Das Drücken der Eingabetaste bei einem externen Befehl in der Befehlszeile startet automatisch das Systemterminal (Terminal.app / iTerm2) und führt den Befehl im aktuellen Verzeichnis aus (Fixes #63); direkte Verzeichniseingaben oder `cd`-Befehle navigieren zuverlässig mit sicherer Maskierung von Leerzeichen und Sonderzeichen
- Umfassendes Speicher-Lifecycle-Management & Ringpuffer für Systemstatistiken: Konsequente Durchsetzung von `WA_DeleteOnClose` und deterministischer Freigabe für Universal Viewer (F3), Editor (F4) und alle Modal-Dialoge verhindert Speicheranhäufung bei wiederholtem Öffnen; i18n-Benachrichtigungen nutzen nun `WeakMethod` zur Vermeidung zyklischer Referenzen, Beseitigung von Referenzzyklen in DiskTreeNode und Einführung eines QIcon-LRU-Caches; Systemstatus-Panel und AtbSysBridge nutzen 120-Elemente-Ringpuffer und Widget-Wiederverwendung für jitterfreie Telemetrieabfragen
- Symbolleisten-Konfigurationsfix & Sandbox-Hinweisabgleich: Behebung eines Fehlers, durch den neu hinzugefügte Tasten in der mittleren Symbolleiste beim Speichern überschrieben wurden (Fixes #62); Statusleisten-Hinweise für den vollständigen Festplattenzugriff (FDA) in der Sandbox mit dem Hauptmenü synchronisiert

### 2.3.7 (16.10.2026)

- macOS-Laufzeitintegrität & Absicherung des Anwendungsbeendens: Behebung fehlender `os`-, `sys`- und `traceback`-Importe in Plattform- und Protokollmodulen zur Beseitigung von `NameError`-Risiken bei eigenständiger Ausführung; Bereinigung redundanter Signaltrennungen in `MainWindow.closeEvent` verhindert zuverlässig sporadische `SIGSEGV`-Abstürze beim Beenden
- Optimierte FDA-Berechtigungsführung & defensive Ausweichlogik: Intelligentes Ausblenden der redundanten Systemeinstellungs-Schaltfläche bei nativer Drag-to-Grant-Unterstützung mit automatischer Statusaktualisierung auf „Vollständiger Festplattenzugriff erteilt ✓“; defensiver Fallback blendet die Schaltfläche wieder ein, falls das native Cocoa-Bedienfeld nicht angezeigt werden kann, und garantiert reibungslose Berechtigungserteilung

### 2.3.6 (16.10.2026)

- Nuitka-Compiler-Fixierung & Beseitigung von Apple Silicon (ARM64) Abstürzen: Verbindliche Festlegung auf die stabile Nuitka-Version 4.2.2 in allen CI-Workflows, wodurch eine schwere Speicherbeschädigung (`SIGSEGV / EXC_BAD_ACCESS`) durch Nuitka 4.3 unter PySide6/Shiboken behoben wurde; Ergänzung von Qt-Signal/Slot- und Compiler-Freelist-Integritätsprüfungen in `smoke_test.py`; Bereinigung aller Build-Skripte zur lückenlosen Übereinstimmung mit der CI-Umgebung
- Vertiefte Härtung des Fenster- und System-Tray-Lebenszyklus unter macOS 15 Sequoia: Überarbeitung der Fensterwiederherstellung, Aktivierung (`activate_app`) und Dock-Icon-Umschaltung zur Vermeidung fehlerhafter `FocusWindowEvent`-Weiterleitungen und Abstürze in Headless-/Testumgebungen; sichere Bereinigung der globalen pynput-Hotkeys zur Vermeidung von Thread-Leaks und verwaisten `CGEventTap`-Hooks; Bereinigung der Zwischenablage beim Beenden verhindert Abstürze im Destruktor von `QMimeData`
- Höhere Stabilität der Testsuite & optimierte CI-Pipelines: Beseitigung sporadischer Segmentation Faults beim Beenden von pytest-Tests für Tray und Hauptfenster; Beschleunigung der CI-Durchläufe durch automatisches Überspringen vollständiger Paketbuilds bei reinen Dokumentationsänderungen

### 2.3.5 (15.10.2026)

- Native Integration von Google Drive & Dropbox Cloud-VFS mit OAuth 2.0: Vollständige Unterstützung für Google Drive (`gdrive://`) und Dropbox (`dropbox://`) als native virtuelle Dateisysteme; neuer Konfigurationsbereich im Verbindungsmanager mit Unterstützung für benutzerdefinierte Client-ID / Client-Secret-Schlüssel und browserbasierte 1-Klick-OAuth-2.0-Autorisierung; optimierte Streaming-Uploads/-Downloads, Quota-Caching und verzögertes Laden von Verzeichnissen mit automatischer Profilspeicherung
- Zentrale Schlüsselbund-Sicherheitsverwaltung & verschlüsselter Import/Export von Anmeldedaten: Bereinigung der macOS-Schlüsselbund-Namespaces zur Beseitigung störender Startabfragen und Absicherung von Anmeldedaten und Lizenzen; neue kennwortgeschützte Export- und Importfunktion für gespeicherte Zugangsdaten zur sicheren geräteübergreifenden Migration inklusive Lokalisierung in allen 31 Sprachen
- Nuitka-Laufzeitstabilität & Verbesserungen bei Zip-Streaming-Kompression: Behebung sporadischer Abstürze in Nuitka-Standalone-Builds und Ausbau automatisierter Smoke-Tests in CI-Pipelines; Verfeinerung der Zip-Streaming-Verarbeitung im Archivsystem und Behebung unerwünschter Listenleerungen bei Cloud-Cache-Aktualisierungen
- Behebung von Sortier-Race-Conditions & umfassende Cloud-Anleitungen: Beseitigung von Timing-Problemen bei Verzeichnis- und natürlicher Sortierung (Fixes #58); Erweiterung von Kapitel 6 des Benutzerhandbuchs um detaillierte Schritt-für-Schritt-Anleitungen für die API-Einrichtung von Google Drive und Dropbox sowie Sicherheitshinweise

### 2.3.4 (13.10.2026)

- Überarbeitung der Sandbox-Berechtigungsführung & einheitlicher Autorisierungs-Workflow: Wiederherstellung und Zusammenführung der Autorisierung für das Benutzer-Homeverzeichnis (`~`) und externe Speicher (`/Volumes`) in einen intuitiven Ein-Klick-Workflow („Berechtigungen erteilen“); intelligenter Pfad-Erhöhungsmechanismus stuft Zugriffsanfragen für Unterordner automatisch auf das Stammverzeichnis hoch und speichert sicherheitsbezogene Bookmarks dauerhaft, wodurch wiederholte Berechtigungsabfragen in der macOS-Sandbox vollständig entfallen
- Lokalisierung von Qt-Standard-Schaltflächen & Ausbau des Katalogs für 31 Sprachen: Implementierung von `_GettextQtTranslator`, um Qt-Standardschaltflächen (Ja, Nein, OK, Abbrechen, Speichern, Verwerfen, Anwenden, Schließen, Öffnen, Zurücksetzen) dynamisch über gettext zu übersetzen und Tastenkürzel-Präfixe (`&`) automatisch zu bereinigen; Erweiterung aller Einstellungsseiten (Symbolleiste, Tastenkürzel, Favoriten-Tabs, Automatische Aktualisierung) sowie des Verbindungsmanagers und der Warteschlangenanzeige um dynamische Sprachumschaltung (`retranslate_ui`); Aktualisierung und Neukompilierung der `.po`/`.mo`-Dateien für alle 31 Sprachen inklusive automatisierter Tests

### 2.3.3 (10.10.2026)

- Packer-Überarbeitung, separates Archivieren & Streaming-Fortschritt: Neue Option „Separates Archiv für jedes ausgewählte Element erstellen“ im Archivdialog für bequemes Stapelpacken; Streaming-Fortschrittsanzeige für große Dateien (≥1 MB) in Zip-, Tar- und 7z-Treibern; threadsichere Dateikonfliktbehandlung (Überschreiben, Überspringen, Automatisches Umbenennen, Abbrechen), Fehlertoleranz und sichere Symlink-Behandlung inklusive Synchronisierung aller 31 Sprachen
- System-Tray-Geometrie & native globale macOS-Tastenkürzel gehärtet: Zuverlässige Wiederherstellung von Fensterposition, Größe und Maximierungsstatus beim Reaktivieren aus dem Tray; Tray-Kontextmenü stört den Hauptfensterfokus nicht mehr; Optimierung des globalen Aufruf-Tastenkürzels unter macOS mit Normalisierung von Option-Tasten und Hauptthread-Caching zur Vermeidung von macOS Sequoia-Assertionen; dynamischer Tray-Schalter in den Einstellungen
- Laufwerksauswahl & Tooltips mit Speicherplatzanzeige aufgewertet: Anzeige nativer Volume-Bezeichnungen und System-Laufwerkssymbole direkt in der Laufwerksleiste; ausführliche Tooltip-Vorschau mit Mount-Pfad, Dateisystemtyp, freiem Speicherplatz und Gesamtkapazität
- Nuitka-Build-Integrität & automatisierte Smoke-Tests: Ergänzung von `--include-package=atbcmder` in allen Build-Skripten beseitigt `ModuleNotFoundError` bei verzögert geladenen Dialogen; neuer Headless-Modus `--smoke-test` testet DMG-, App Store- und CI-Build-Artefakte vollautomatisch auf fehlerfreie Ausführbarkeit
- Mehrsprachige offizielle Produkt-Landingpage veröffentlicht: Offizieller Webauftritt mit modernem Design und intelligentem Sprach-Router (Deutsch, Englisch, Chinesisch, Japanisch, Koreanisch) zur Präsentation der Zwei-Fenster-Produktivität und der nativen macOS-Ergonomie

### 2.3.2 (07.10.2026)

- PySide6-Laufzeitspeicheroptimierung & Darwin-Heap-Bereinigung: Einführung von Lazy-Proxying für umfangreiche Dialoge (`_make_lazy_dialog`) und PEP 562-Modulexporten zur deutlichen Reduzierung des Speicherbedarfs; Kapselung von Cocoa-Aufrufen in `objc.autorelease_pool()` zur Vermeidung schleichender Speicheranhäufung beim Finder-Tag-Polling; Integration der nativen Darwin-Speicherbereinigung (`malloc_zone_pressure_relief`) im Leerlauf und beim Schließen von Fenstern; Begrenzung des ThumbnailManagers auf 4 Threads sowie intelligentes Icon-Caching
- Wiederherstellung des blinkenden Cursors & automatischer Fokus in F3-Betrachter und F4-Editor: Behebung von Fokusproblemen beim Öffnen des Betrachters oder Editors durch sofortige Fokussierung des Textpuffers für direkte Tastaturbedienung; Wiederherstellung des 1px blinkenden Cursors, Entkopplung der Cursor-Konfigurationen zwischen Betrachter und Editor sowie Unterstützung der Tastenkombination F6 (`cm_ShowCaret`) zum Umschalten der Cursor-Sichtbarkeit
- Ressourcen-Lebenszyklus abgesichert & Dokumentation aktualisiert: Zuweisung von `WA_DeleteOnClose` für den Universal-Viewer zur vollständigen Freigabe von Grafikressourcen beim Schließen; Aktualisierung des Benutzerhandbuchs und der Dokumentationsgrafiken

### 2.3.1 (06.10.2026)

- Optimierte Sandbox-Berechtigungsführung & intelligente Fensterplatzierung: Beim Anfordern des Festplattenvollzugriffs (FDA) und Öffnen der Systemeinstellungen passt sich der Dialog automatisch an und positioniert sich am linken Bildschirmrand, sodass er nahtlos neben dem macOS-Einstellungsfenster liegt, ohne dieses zu überdecken
- Klare Schritt-für-Schritt-Anleitung & Neustart-Hinweis: Vollständig überarbeitete Hinweistexte mit einer einfachen 1-2-3-4-Anleitung (ATBCmder finden oder hinzufügen, Schalter aktivieren, App beenden und neu starten) sowie deutlichem Hinweis auf den erforderlichen Neustart zur Übernahme der Berechtigungen
- Vollständige Glossar-Aktualisierung & Übersetzungssynchronisierung für 31 Sprachen: Aktualisierung des Übersetzungsglossars und Neukompilierung aller 31 Sprachkataloge (`.po`/`.mo`), um weltweit eine präzise und benutzerfreundliche Berechtigungsführung zu gewährleisten

### 2.3.0 (05.10.2026)

- Native macOS Finder-Farbetiketten & Live-Synchronisierung: Tiefe Integration von macOS Foundation-APIs (`NSURLTagNamesKey`) und `NSWorkspace` zur Anzeige farbiger Finder-Markierungen in Dateilisten; unterstützt Sortierung nach nativer Finder-Farbreihenfolge, 2-Sekunden-Viewport-Polling für Echtzeit-Tag-Updates, konfigurierbare Spaltensichtbarkeit in den Einstellungen und vollständige Lokalisierung der Farbnamen
- Umfassende Überarbeitung des Verzeichnisabgleichs (`cm_SyncDirs`): Vollständige Neugestaltung des Abgleichs zur Beseitigung von UI-Deadlocks inklusive neuem Fehlerdialog (`SyncErrorsDialog`); bietet Verzeichnistausch, beidseitiges Löschen (`OP_DELETE_BOTH`), Pipe-Ausschluss-Syntax (`|`), Live-Auswahlstatistiken, CSV-Export, Auswahl-Untermenüs, „Im Finder anzeigen“ sowie automatische Geometrie- und Spaltenbreitenspeicherung
- Apple HIG Milchglas-Tooltips mit interaktiven Karten: Neues zentrales Tooltip-System mit eleganten, zu 80 % durchscheinenden Milchglaskarten für helle und dunkle macOS-Erscheinungsbilder; nahtlose Tooltip-Einbindung für Symbolleisten, Trennleisten, Breadcrumbs, Fx-Funktionstasten und Dialoge mit nativen macOS-Tastenkürzel-Badges unter Unterdrückung redundanter Qt-Tooltips
- Vollständige Anpassung an macOS-Tastenkürzel-Standards & Konfliktbereinigung: Tastenkombinationen und Symbole entsprechen nun vollständig den offiziellen macOS-Richtlinien; Menü- und Symbolleisten-Kürzel wurden synchronisiert und historische 1:1-Konflikte durch automatische Deduplizierung in Einstellungen, Registry und XML-Speicher restlos beseitigt
- 100 % Übersetzung in 31 Sprachen & Erweiterung der Demo-Präsentation: Volle 100 % Lokalisierungsabdeckung mit akkurater Pluralgrammatik in allen 31 Sprachen; universeller Dateibetrachter (F3) um „Im Textmodus öffnen“ ergänzt; gekürzte Dateinamen werden beim Daraufzeigen vollständig eingeblendet; Demofunktionen für Schnellfilter, Mehrfach-Umbenennung, transparentes Archiv-VFS, Verzeichnisabgleich und Baumansicht erweitert

### 2.2.0 (03.10.2026)

- Hauptsymbolleiste mit verbesserter Ergonomie & Apple HIG-Farbverläufen: Vergrößerung der Haupt-Icons auf 38px und der Leistenhöhe auf 42px für optimale Klickbarkeit auf hochauflösenden Retina-Displays; neue Icons mit dynamischen Apple HIG-Farbverläufen und erhöhtem Kontrast; optimierte Größenhierarchie zwischen Haupt- und Mittelleiste
- Vollständige Einstellungsverknüpfung & Code-Editor-Korrekturen: Bisher nicht angebundene Optionen (Schriftzoom, Packer-Standardwerte, automatische Einrückung, Textumbruchbreite im Viewer) vollständig implementiert; Tabulatorbreite (`tab_size`) und Einrückungsregeln im integrierten Code-Editor (`CodeEditorWidget`) dauerhaft korrigiert
- Speicheroptimierung & tiefgreifende Leistungssteigerung: Umstrukturierung des Icon- und Metadaten-Cachings mit Lazy-Loading für komplexe Widgets; saubere Freigabe von Ressourcen und schwache Referenzen beseitigen Speicherlecks für dauerhaft flüssige Dateinavigation
- Dialog-Stabilität ohne Hänger & stabiler Fokus in der Baumansicht: Mögliche Hänger beim Schließen von `ArchiveDialog` und `SplitLinkDialog` behoben; der Tastaturfokus auf dem aktiven Tab bleibt beim Wechseln der Baumansicht (Tree View) nahtlos erhalten
- Optimiertes Nuitka-Packaging & Crash-Prävention: Effizientere Build-Skripte für eigenständige App- und DMG-Pakete senken den Speicherbedarf und die Dateigröße; Beseitigung problematischer Compiler-Flags verhindert Abstürze beim Programmstart

### 2.1.0 (02.10.2026)

- Apple HIG Neugestaltung für Laufwerksleiste & Tabs: Laufwerksleiste und Navigationsschaltflächen wurden im randlosen Apple-Stil (Borderless Controls) komplett neu gestaltet; Breadcrumb-Pfadleiste und Datei-Tabs erstrahlen nun in dezenten Tonal Surfaces nach Apple HIG für ein makelloses macOS-Erscheinungsbild
- Moderne HIG-Schrittschalter, Kapsel-Tooltips & Paginierung: Numerische Eingabefelder (QSpinBox / QDoubleSpinBox) wurden mit integrierten macOS-HIG-Steppern modernisiert; neue transluzente Kapsel-Tooltips mit intelligenter Ausrichtung unter Icons eingeführt und Einstellungsansichten an HIG-Standards angepasst
- Symbolleisten-Erweiterungen & Optimierung der Miniaturansicht: Neues Icon für „Zielverzeichnis an Quelle angleichen (`cm_TargetEqualSource`)“ in der mittleren vertikalen Leiste; Anzeigereihenfolge von Auswahl-Häkchen auf Miniaturbildern korrigiert; Überlauf von Zoom-Schaltflächen im Bildeditor behoben
- Umfassende Überprüfung aller 31 Sprachen & Terminologie-Feinschliff: Alle Menüs, Beschriftungen und Dialoge in sämtlichen 31 unterstützten Sprachen wurden gründlich auditiert, vereinheitlicht und sprachlich optimiert für ein konsistentes weltweites Erlebnis
- Verbesserungen der Entwickler-Tools & CI/CD-Infrastruktur: Standardisierter Lokalisierungs-Workflow (`atb-python-i18n`) eingeführt, Token-Auflösung für Release-Helfer optimiert und Test-Isolation für maximale Pipeline-Zuverlässigkeit gestärkt

### 2.0.0 (28.09.2026)

- 🎉 ATBCmder 2.0 Großer Architektur-Meilenstein: Dieser Meilenstein markiert die vollständige Reife der modernen Dual-Panel-Dateimanager-Architektur, die die legendäre Tastatursteuerung von Double Commander mit nativer macOS-Leistung und modernem Design vereint
- Vollständige Lokalisierung in allen 31 Sprachen: Vollständige muttersprachliche Übersetzung der Berechtigungsführung und des nativen Drag-to-Grant-Panels für alle 31 unterstützten Sprachen abgeschlossen; alle .mo-Kataloge neu kompiliert und automatisierte Sprachtests integriert
- Revolutionärer Festplattenvollzugriff mit „Drag-to-Grant“: Das schwebende Cocoa-NonactivatingPanel ermöglicht das direkte Hineinziehen des App-Symbols in die Systemeinstellungen ohne Fokusverlust; der Anleitungsdialog dockt sauber an und bietet eine benutzerfreundliche „Beenden und neu öffnen“-Option ohne lästige Timer
- Perfektionierter Dual-Panel-Workflow & Benutzerführung: Doppelklick auf die mittlere Leiste oder den Trenner setzt die Panels blitzschnell auf ein perfektes 50:50-Verhältnis zurück; die Hauptsymbolleiste enthält standardmäßig die Systemstatus-Kapsel mit Schnelltaste zum Schließen und Rechtsklick-Kontextmenü
- Moderner Texteditor & leistungsstarke ATBSys-Systemwerkzeuge: Der integrierte Editor unterstützt die macOS-Tasten Pos1/Ende mit Smart-Home-Zeilennavigation; nahtlose Anbindung an den Go-nativen `atbsys`-Daemon für 64-Bit-Präzisionsbereinigung und gründliche Anwendungsdeinstallation

### 1.9.9 (27.09.2026)

- Festplattenvollzugriff mit „Drag-to-Grant“ & Neugestaltung der Berechtigungsführung: Innovatives schwebendes Cocoa-NonactivatingPanel ermöglicht das direkte Ziehen des App-Symbols in die Systemeinstellungen ohne Fokusverlust; der Anleitungsdialog platziert sich automatisch neben den Systemeinstellungen und bietet nach der Freigabe eine benutzergesteuerte Option zum Beenden und Neustarten anstelle von automatischen Neustart-Timern
- Schnelle 5:5-Gleichverteilung für Dual-Panels & Verfeinerung der mittleren Leiste: Ein Doppelklick auf die mittlere Symbolleiste oder den Trenner setzt die Panelbreiten (oder -höhen) sofort auf ein exaktes 50:50-Verhältnis mit lokalisiertem Tooltip zurück; Speicherlecks bei Sprachabonnements sowie Cursor-Überhänge behoben und Detailansichten optimiert
- Tastatur-Navigation im Editor (Home/End & Smart Home): Der integrierte Texteditor unterstützt nun vollständig die macOS-Standardtasten Pos1/Ende; Smart Home springt beim ersten Tastendruck zum ersten Zeichen ohne Leerzeichen und beim zweiten Druck an den absoluten Zeilenanfang
- Systemstatus-Kapsel in der Symbolleiste & Kontextmenü: Die Systemstatusanzeige auf der Hauptsymbolleiste ist nun standardmäßig aktiv und verfügt über eine Schnelltrennschaltfläche (×); neues Rechtsklick-Kontextmenü für die Symbolleiste zur einfachen Steuerung von Symbolen und Systemmonitoren hinzugefügt
- Parität bei gemischter Ordnersortierung & schnellere Schriftarten-Darstellung: Der gemischte Sortiermodus (`sort_folder_mode = mixed`) ordnet Dateien und Ordner über alle Spalten hinweg nahtlos verschachtelt an; Pseudofont-Deklarationen wurden entfernt, um CoreText-Alias-Overhead zu vermeiden, und Interaktionskonflikte im Menü behoben

### 1.9.8 (24.09.2026)

- 64-Bit-Präzision über 2 GB in Systemwerkzeugen & Deinstallationsprogramm-Verbesserungen: 32-Bit-Integer-Signalüberlauf und 64-Bit-Genauigkeitsverlust bei Bereinigungsgrößen über 2 GB behoben; Anzeige und Sortierung nach Installationsdatum im Anwendungs-Deinstallationsprogramm hinzugefügt
- Mac App Store Sandbox-Konformität & Weitergabe des echten Benutzerordners: Übergabe des echten Benutzerverzeichnisses (`real_home`) an die `atbsys`-Brücke für präzise Bereinigung und Restdateierkennung in der App Sandbox; Berechtigungserhöhung, Terminal-Start und Scripting-APIs für App Store-Richtlinien gehärtet
- Layout-Steuerung in den Einstellungen & Korrekturen für die Verzeichnis-Favoritenliste: Neue Layout-Umschaltoptionen in den allgemeinen Einstellungen mit Live-Synchronisierung hinzugefügt und die Systemstatus-Kapsel in der Hauptsymbolleiste standardmäßig ausgeblendet; leere Dropdown-Menüs und dynamische Sprachübersetzung auf der Einstellungsseite der Favoritenliste (Directory Hotlist) behoben
- Vereinheitlichte Lokalisierung & optimierte Sprachauswahl: Chinesische Übersetzung für „Directory Hotlist“ auf „路径收藏夹“ vereinheitlicht und die Sprachauswahl in den Einstellungen um zweisprachige Anzeigenamen (Eigennamen + lokalisierte Bezeichnung) erweitert
- Beibehaltung der Schlüsselbund-ACL & Zuverlässigkeit beim Stream-Kopieren: Bestehende macOS-Schlüsselbund-Zugriffssteuerungslisten (ACLs) bleiben erhalten und redundante Schreibvorgänge beim Start werden vermieden, um wiederholte Passwortabfragen zu verhindern; deterministische `operation_completed`-Signalfolge im `StreamCopyWorker` sichergestellt

### 1.9.7 (23.09.2026)

- Sofortige Laufzeitübernahme der Einstellungen (Hot Reload): Alle Änderungen auf 7 zentralen Einstellungsseiten (Dateioperationen, Editor, Viewer, Schnellsuche & Filter, Tabs, Dateilisten-Icons und Sortierung) werden nun sofort ohne Neustart angewendet; konfigurierbarer Ordnersortiermodus hinzugefügt (Ordner zuerst, Dateien zuerst, Gemischt)
- Sicherheit und Parität bei der Verzeichnissynchronisierung: Umfassende Sicherheitsüberprüfung von Sync Dirs zur perfekten Angleichung an Double Commander; verbesserte bidirektionale Statusprüfungen verhindern versehentliche asymmetrische Synchronisationsrisiken
- Intelligente Tooltips für gekürzte Dateinamen mit CJK-Präzision: Tooltips erscheinen jetzt nur noch bei Dateinamen, die aufgrund der Spaltenbreite mit Auslassungspunkten gekürzt werden; hochpräzise Breitenberechnung für ostasiatische Schriftzeichen (CJK) verhindert Messfehler
- Verfeinerungen für den Dual-Panel-Workflow: Rechtsklick-Packen und -Entpacken verwendet automatisch das gegenüberliegende Panel als Zielverzeichnis mit Fokus auf der Start-Schaltfläche; Löschbestätigungsdialog für macOS optimiert; Zeigecursor auf der mittleren Symbolleiste wiederhergestellt
- Mac App Store Sandbox Real-Home & FDA-Härtung: Implementierung von `real_home` zur korrekten Auflösung des echten Benutzerverzeichnisses und der Favoritenliste unter App Sandbox; Festplattendirektzugriff-Erkennung (FDA) korrigiert mit automatischer Dialogschließung; CPU-Statistiken auf Mach host statistics umgestellt

### 1.9.6 (21.09.2026)

- Bildeditor mit benutzerdefinierter Größenänderung: Der Dialog zur Bildskalierung wurde um den Modus „Benutzerdefinierte Größe (Custom Size)“ erweitert, der die direkte Eingabe von Zielbreite und -höhe in Pixeln mit optionaler Seitenverhältnissperre ermöglicht
- Härtung der Mac App Store Sandbox & Richtlinienkonformität: Strikte Einhaltung der Apple App Store Review Guidelines 2.4.5(v) und 2.5.2; Abfragen zur Autorisierung des Root-Verzeichnisses wurden in der Sandbox entfernt und das Beenden externer Prozesse (SIGKILL/SIGTERM) samt UI in der MAS-Sandbox deaktiviert
- Automatische Toolbar-Überlaufbehandlung & Diff-Viewer-Stabilität: Die Hauptsymbolleiste verstaut überzählige Aktionsschaltflächen auf kleineren Bildschirmen nun automatisch in einem Überlaufmenü; ein zeitweiser Hänger des Diff-Viewers unter macOS x86 wurde behoben
- Vervollständigung der Menülokalisierung in 30 Sprachen: Das Hauptmenü „Werkzeuge (Tools)“ und die zugehörigen Aktionen wurden in allen 30 unterstützten Sprachen vollständig übersetzt
- UI-Performance & CI/CD-Stabilität: Beseitigung verwaister Widget-Referenzen im Textpanel zur spürbaren Beschleunigung des Theme-Wechsels; parametrisierte ARM64-Runner-Auswahl und exponentielles Backoff mit Wiederholungsversuchen für Build-Artefakte in GitHub Actions hinzugefügt

### 1.9.5 (19.09.2026)

- Sandbox-Vererbung für Hilfsprogramme im Mac App Store: Dedizierte Helper-Entitlements (`com.apple.security.app-sandbox` und `com.apple.security.inherit`) für alle Hilfsausführungsdateien (wie das `atbsys`-Systemtool-Binary) in `Contents/MacOS/` hinzugefügt. Dadurch erben Kindprozesse die App-Sandbox-Sicherheitsrichtlinien der Hauptanwendung vollständig, um den Bestimmungen des Mac App Store lückenlos zu entsprechen
- Hardened Runtime-Codesignierung für DMG-Hilfsprogramme: Für alle zusätzlichen Mach-O-Binärdateien in DMG-Distributionspaketen wurde Hardened Runtime (`--options runtime`) mit entsprechenden Berechtigungen aktiviert, um die Anforderungen für Apple Developer ID-Signierung und Notarisierung (Notarization) strikt zu erfüllen
- Bereinigung der Bundle-Struktur & Packaging-Integrationstests: Automatische Bereinigung redundanter Ressourcen-Binärverzeichnisse (`Contents/Resources/bin`) zur Optimierung der Paketstruktur; zusätzliche automatisierte Integrationstests zur Überprüfung von Sandbox-Berechtigungen und Hardened Runtime für alle Build-Skripte hinzugefügt

### 1.9.4 (19.09.2026)

- ATBSys Systemwerkzeuge & Wartungssuite: Vollständige Integration nativer Systemwartungstools, einschließlich der Systemstatus-Kapsel in der Hauptsymbolleiste (Echtzeitüberwachung von CPU, RAM, Festplatte und Netzwerkübertragungsrate mit Kontextmenü für Pause/Aktualisierungsintervall/Ausblenden sowie Einstellungsumschaltung), Systemstatus-Panel (vollständige Hardwareressourcen-Metriken und Prozessverwaltung mit Beenden/Kill per Rechtsklick), Festplattenanalysator (Treemap-Hierarchievisualisierung, Spaltensortierung, Öffnen/Im Finder anzeigen/In den Papierkorb sowie CSV/TXT-Export), zweistufiger sicherer Systembereiniger (Bereinigung von Caches, Protokollen, Dateiresten sowie Homebrew-, CocoaPods- und Docker-Kategorien mit `~/.config/mole/whitelist`-Schutz) und Deinstallationsprogramm für Anwendungen mit Erkennung verbleibender Restdateien
- Nativer Hochleistungs-Go-Engine & Audit-Protokollierung: Angetrieben durch die schlanke, eigenständige Go-basierte `atbsys`-Bridge mit asynchroner, nicht-blockierender QProcess-Kommunikation und Universal-Binary-Unterstützung; vollständig in automatisierte Builds und CI/CD-Pipelines integriert; alle Bereinigungs- und Deinstallationsvorgänge werden zur maximalen Sicherheit und Nachvollziehbarkeit im ATBCmder-Logverzeichnis strukturiert protokolliert
- Interaktives Einführungstutorial auf 27 Schritte erweitert: Das Onboarding-Curriculum wurde um praktische Übungen zu Systemüberwachungs- und Wartungstools erweitert; die Menüleisten-Hervorhebung wurde für präzise, sprachunabhängige Ausrichtung auf der nativen macOS-Menüleiste überarbeitet
- Vollständige Lokalisierung in 30 Sprachen & Dokumentation: Alle Komponenten von ATBSys, Statuskapsel-Menüs, Einstellungen und Tutorials wurden für alle 30 unterstützten Sprachen vollständig übersetzt; das offizielle englische Benutzerhandbuch wurde um Kapitel 7 („Chapter 7 System Tools & Maintenance“) erweitert
- UI-Optimierungen & Build-Stabilität: Statuskapsel und Netzwerk-Labels verbreitert, um Textabschneidungen bei hohen Übertragungsraten zuverlässig zu verhindern; rechtsbündiges Kapsel-Layout und Tastenkürzel-Synchronisation verbessert; dylib- und Binär-Injektionsprüfungen für Einzelarchitektur- und Universal-Binaries unter macOS 12 x86_64 gehärtet

### 1.9.3 (17.09.2026)

- Vorschau von .ini-Dateien im Universal-Betrachter: Native Klartext-Vorschauunterstützung für `.ini`-Konfigurationsdateien im Universal-Viewer (F3) und in der Schnellansicht (`Ctrl+Q` / `⌘Q`) hinzugefügt, sodass Konfigurationen ohne externe Editoren sofort eingesehen werden können
- App Store-Paketierung & Signierung dynamischer Bibliotheken: Automatische Kompilierung und Einbindung von `libATBLicenseKit.dylib` in `Contents/Frameworks/` für Mac App Store- und DMG-Builds; separate Codesignierung und Beglaubigung für Dynamic Libraries hinzugefügt, Bundle-Pfade zur Laufzeit verbessert und Zusammenführung von Universal-Binaries abgesichert
- Stabilität des interaktiven Tutorials optimiert: Zeitüberschreitungen und Blockaden bei Schritten zur Hotlist-Navigation behoben, ausstehende Schrittübergänge sauber zurückgesetzt und verwaiste Signalverbindungen getrennt, um Signal-Leaks im Onboarding zu verhindern

### 1.9.2 (17.09.2026)

- StoreKit 2 Lizenzierungs- & Testversionssystem: Natives Swift StoreKit 2 Lizenzierungs- und Einmalkauf-System für den Mac App Store mit kalendertäglicher Testphasen-Zählung, Offline-Belegprüfung und Kaufwiederherstellung; Lizenz-Badge in der Symbolleiste, Paywall-Dialog und universelle Unterstützung ab macOS 12+ (Apple Silicon & Intel)
- Integrierte Shell-Befehlsausführung & Terminal-Anbindung: Die untere Befehlszeile führt Shell-Befehle direkt im Systemterminal (Terminal / iTerm2) aus; unterstützt Tab-Vervollständigung und direkte Verzeichnisnavigation bei `cd`-Befehlen
- Verzeichnissynchronisation & Inline-Wort-Diff: Synchronisation (`cm_SyncDirs`) auf ein klassisches 7-Spalten-Layout umgestellt mit Doppelklick-Diff-Verknüpfung und Vermeidung asymmetrischer Datenverluste; Diff-Viewer bietet zeichen-/wortgenaue Inline-Hervorhebung und Navigation zum ersten/letzten Unterschied
- macOS Speicherplatzabgleich & VFS-Härtung: Laufwerkskapazitäts- und Freispeicheranzeige an macOS "Speicher"-Spezifikationen angepasst; Netzwerk-VFS (SFTP/FTP/Samba/WebDAV) mit Verbindungsprüfungen, automatischer Wiederverbindung und FTPS gehärtet; minimalistisches monochromes Tray-Icon

### 1.9.1 (14.09.2026)

- Interaktives Tutorial um Schnellsuche erweitert: Das Tutorial umfasst nun 25 Schritte inklusive Schnellsuche und Filterung (`⌘S` / `Ctrl+S`); neuer Eintrag im Befehlsmenü und saubere Overlay-Bereinigung bei Schrittwechseln
- CI-Build-Pipeline & Abhängigkeiten gehärtet: `ebooklib` in den Release-Build-Abhängigkeiten wiederhergestellt für volle EPUB-Vorschauunterstützung; verbesserte automatische Workspace-Bereinigung zur Vermeidung von Rechtekonflikten

### 1.9.0 (13.09.2026)

- Interaktives Einführungstutorial: Neues 24-stufiges interaktives Tutorial mit Begrüßungsdialog beim ersten Start (jederzeit über "Hilfe → Interaktives Tutorial" aufrufbar); ausgestattet mit Spotlight-Ausschnittsmaske, dynamischer Infokarte und kombinierter Menü-/Tastenkürzel-Anzeige
- SFTP-Netzwerksicherheits-Upgrade: Unsichere Richtlinien durch strikte TOFU-Hostschlüssel-Verifizierung (Trust-On-First-Use) ersetzt; neue SFTP-Verbindungen fordern nun eine SHA-256-Fingerabdruck-Bestätigung an, um MITM-Angriffe abzuwehren und Schlüssel sicher in `known_hosts` zu speichern
- macOS Tastenkürzel- & Navigationsoptimierung: Behebung von Tastenkonflikten bei `Command+Up` (Übergeordneter Ordner) und `Command+Shift+F1` (Miniaturansicht) sowie Vereinheitlichung der macOS-Tastatursymbole (⌘, ⌥, ⌃, ⇧)
- Kernleistung & Build-Workflows: Optimierte semantische Vorlagenzuordnung und Autovervollständigung; Neugestaltung der GitHub Actions Release-Workflows mit AppKit-Sandbox-Absturzsicherung

### 1.8.0 (11.09.2026)

- Universal-Paket-Unterstützung: Unterstützung für x86_64- und ARM-Universalpakete
- Automatische Build-Pipeline: Automatische Erstellung und Paketierung über GitHub Actions
- Intelligente Dateizuordnungen & externe Apps: Neues Dateizuordnungssystem (`extassoc.xml`) zur Konfiguration benutzerdefinierter Aktionen, externer Editoren und Betrachter; intelligenter Fallback auf macOS LaunchServices und dedizierter "Öffnen mit"-Auswahldialog
- Übertragung großer Dateien & 64-Bit-Überlaufschutz: Behebung von 32-Bit-Integer-Überläufen in Fortschrittssignalen und Schiebereglern für reibungslose Übertragungen und präzise Fortschrittsanzeige bei Dateien über 2 GB
- Vereinheitlichtes ESC-Verhalten im Viewer: Standardisierte mehrstufige ESC-Tastensteuerung (Suchleiste → Filter → Vollbild → Fenster schließen) zur Vermeidung von Tastaturkonflikten und verbesserter Ressourcenbereinigung
- Sofortige dynamische Lokalisierung: Die untere Funktionstastenleiste (F3–F8) wird beim Sprachwechsel in den Einstellungen sofort ohne App-Neustart aktualisiert

### 1.7.0 (06.09.2026)

- Universal File Viewer & Office Preview Suite: Native Vorschau-Engines für Excel-Tabellen (mit Lazy Virtual Loading), Word-Dokumente (mit Paginierung und eingebetteter Bildwiedergabe) und PowerPoint-Präsentationen (Diakartenansicht) hinzugefügt; Vorschauen für SQLite-Datenbanken, Markdown (mit Inhaltsverzeichnis), Jupyter-Notizbücher, Schriftarten, Archive, Audio und EML hinzugefügt; Instant Streaming Infinite Scroll für große Textdateien implementiert 
- Side-by-Side File Diff Viewer: Integriertes Zwei-Wege-Vergleichstool im Vimdiff-Stil mit Diff-Hervorhebung auf Zeichenebene, Hunk-Kopieren, Live-Bearbeitung, Rückgängigmachen/Wiederherstellen und Erhaltung der Codierung 
- Erweiterte Dateisuchmaschine: Neu geschriebenes Suchsubsystem mit standardmäßigem Fuzzy-Teilstring-Matching, Regex-Unterstützung und einem Tab-Modus „Feed to Listbox“; Durch die Batch-Drosselung der Benutzeroberfläche wird das Einfrieren der Benutzeroberfläche bei umfangreichen Suchergebnissen verhindert 
- Dateioperationen und UI-Härtung: Doppelte Aufforderungen zum Überschreiben bei geräteübergreifenden Verschiebungen und Deadlocks in der Übertragungswarteschlange behoben; Zeitstempel für die Dateierstellung im Eigenschaftendialog hinzugefügt; Die vertikale mittlere Symbolleiste ist standardmäßig aktiviert und die visuellen Indikatoren im aktiven Bereich wurden verfeinert

### 1.6.2 (03.09.2026)

- Gummiband-Ziehauswahl und Interaktion: Maus-Gummiband-Ziehauswahl sowohl in der Dateitabellenansicht als auch in der Miniaturansicht hinzugefügt, zusammen mit der Möglichkeit, auf eine leere Stelle zu klicken, um die Auswahl aufzuheben 
- Globaler Fenster-Hotkey und Shortcut-Eingabe: Es wurde ein konfigurierbarer globaler Hotkey zum Ein-/Ausblenden des Anwendungsfensters hinzugefügt. Die Eingabe von 4-Tasten-Modifikatorkombinationen in den Hotkey-Einstellungen wurde korrigiert 
- macOS Dock & Tray Restore Fix: Es wurde ein Problem behoben, bei dem das Klicken auf das Dock-Symbol, während es auf die Taskleiste minimiert war, dazu führen konnte, dass das Hauptfenster nicht wiederhergestellt wurde oder ein leerer Rahmen angezeigt wurde 
- Kernhärtung und Stabilitätsverbesserungen: Potenzielle Segfaults im Lebenszyklus behoben, VFS-Backends gestärkt und Thread-Teardown und Testsuiten stabilisiert

### 1.6.1 (27.08.2026)

- Umfassende macOS UI/UX-Überarbeitung: Basierend auf Apple HIG mit verfeinerten Hell/Dunkel-Paletten, Hervorhebungskontrast im Finder-Stil, nativen Karten-Tooltips und glatten, segmentierten Steuerungsanimationen 
- Vektor-Icon-Engine und moderne Widgets: Ein von SF Symbols inspirierter, auflösungsunabhängiger Vektor-Icon-Generator sowie modernisierte Laufwerksleisten, Breadcrumbs und Kombinationsfelder wurden hinzugefügt 
- Interaction & Layout Polish: Multi-Rename neu gestaltet mit einem 2-Spalten-Layout und Echtzeit-Namenskollisionserkennung; Die Miniaturansicht unterstützt `Cmd + Wheel` dynamisches Zoomen; Einheitliche leere Zustandsansichten hinzugefügt

### 1.6.0 (27.08.2026)

- Dual-Distribution-Pipeline: Etablierte separate automatisierte Build-Workflows, die auf die eigenständige DMG-Distribution und die Veröffentlichung im Mac App Store (MAS) zugeschnitten sind 
- Einhaltung der App Store-Richtlinien: Passt UI-Menüs in MAS-Builds dynamisch an, indem externe Update-Prüfelemente entfernt werden, um die Apple-Überprüfungsrichtlinien strikt einzuhalten, während manuelle Update-Prüfungen in DMG-Builds beibehalten werden 
- `itms-services` Binärer Patcher: Ein automatisierter Binärscanner und ein sicherer Patcher wurden hinzugefügt, um private Protokollzeichenfolgen in kompilierten PySide6/Qt-Artefakten zu entfernen und so eine einwandfreie automatisierte App Store Connect-Validierung sicherzustellen

### 1.5.6 (22.08.2026)

- Unabhängige Ansichtsmodi pro Registerkarte: Jede Registerkarte behält jetzt ihr eigenes unabhängiges Ansichtslayout (flache Ansicht / Baummodus), synchronisiert den Menüstatus automatisch und bleibt über Sitzungswiederherstellungen hinweg nahtlos bestehen 
- Smart File Open & System Fallback: Es wurde ein mehrschichtiger Dateityp-Detektor (Magic Bytes/MIME/Erweiterung) hinzugefügt, um unterstützte Medien und Dokumente im integrierten Viewer/Editor zu öffnen und gleichzeitig für nicht unterstützte Dateien sauber auf die Standard-Apps des Betriebssystems zurückzugreifen

### 1.5.5 (21.08.2026)

- Richtlinienoptimierung für Update-Überprüfung: Automatische Update-Überprüfungen beim Anwendungsstart standardmäßig deaktiviert; Updates können jetzt manuell über `Help` -> `Check for Updates...` überprüft werden, was die Startgeschwindigkeit und den Offline-Datenschutz verbessert

### 1.5.4 (21.08.2026)

- Polieren von Panel-Fokus und -Auswahl: Verbleibende Fokuskonturen auf inaktiven geteilten Panels beim Wechseln der Panels wurden korrigiert; Verbesserte Logik zum Zurücksetzen der Auswahl nach dem Verschieben von Dateien über Panels, um versehentliche Vorgänge zu verhindern

### 1.5.3 (19.08.2026)

- Breadcrumb Cascading Submenu Polish: Die vertikale Position der kaskadierenden Unterordnermenüs wurde genau an der hervorgehobenen Zeile ausgerichtet, wodurch Layoutsprünge vermieden und das Durchlaufen tiefer Ordner geglättet wurden

### 1.5.2 (19.08.2026)

- Fehlerbehebung bei Start und Versionshinweisen: Es wurde ein Problem behoben, bei dem das Dialogfeld „Versionshinweise“ bei jedem App-Start wiederholt angezeigt wurde. Verbesserte `Config.get` Standard-Fallback-Behandlung, um sicherzustellen, dass Versionshinweise nur beim ersten Start oder bei Versions-Upgrades angezeigt werden

### 1.5.1 (19.08.2026)

- Mehrsprachige Versionshinweise: 7 neue Versionshinweise für Mainstream-Sprachen (zh_TW, ja, ko, de, fr, ru, es) mit dynamischer Erkennung und 5-stufigem hierarchischem Fallback hinzugefügt 
- macOS Code Signing & Build Polish: Überarbeitete Paketierungsskripte mit Mach-O-Binär-Targeting und Zeitstempel-Wiederholungs-Wrappern, wodurch Signierungsfehler und Drosselung vermieden werden

### 1.5.0 (17.08.2026)

- Globaler Sitzungsmanager: Sitzungspersistenz auf Anwendungsebene implementiert, die beim Neustart alle linken/rechten Panel-Registerkarten, Pfade, Ansichtsmodi (Flach/Baum), Panel-Verhältnisse und Fenstergrenzen für mehrere Monitore nahtlos wiederherstellt 
- Import/Export der Einstellungen: 1-Klick-ZIP-Export und -Import für alle Anwendungskonfigurationen und Daten hinzugefügt, um die geräteübergreifende Migration zu optimieren 
- Verbesserungen des Bildeditors: Benutzerdefinierte Bildgrößenänderung mit Seitenverhältnissperre und schnellen voreingestellten Auflösungen hinzugefügt

### 1.4.9 (17.08.2026)

- Erweiterter Bildeditor: Bildzuschnitt, Feindrehung, Filteranpassungen und ein OpenCV-basiertes KI-Modul zum Entfernen und Inpainting von Wasserzeichen hinzugefügt 
- Verbesserter Bildbetrachter: Volle Unterstützung für animierte GIFs, Zoomen, Schwenken, Drehen, EXIF-Metadatenextraktion und Diashow-Modus 
- Spotlight-Suchintegration: Tief integriertes natives macOS-Spotlight für sofortige Dateisuche und verbesserte Fokusnavigation in Suchergebnissen

### 1.4.8 (16.08.2026)

- Umfassende Lokalisierung (i18n): Vollständige Prüfung und Übersetzungsabschluss über die Benutzeroberfläche, den F3-Viewer und den F4-Editor, wodurch die Lokalisierung von Mediaplayern und Vorschaukomponenten erheblich verbessert wird 
- F3-Viewer-Optimierungen: Verbesserte Handhabung externer Links und Suchumlauflogik im Fallback-EPUB-Reader (SimpleEpubPanel); Die PDF-Viewer-Symbolleiste wurde optimiert, indem überflüssige Rotationsschaltflächen entfernt wurden

### 1.4.7 (16.08.2026)

- Verbesserungen des Media Players: Deutlich verbesserte Benutzeroberfläche, Benutzerfreundlichkeit und Stabilität der integrierten Audio- und Videoplayer 
- Build-System-Refactoring: Env-Flag `BUILD_EPUB` in `BUILD_WEBENGINE` umbenannt, um das Verpackungsverhalten genau wiederzugeben 
– Korrektur von Verpackungsabhängigkeiten: sichergestellt, dass `ebooklib` immer in einfachen DMG-Builds für den Fallback-EPUB-Reader gebündelt ist

### 1.4.6 (16.08.2026)

- Leichter EPUB-Reader (SimpleEpubPanel): Ein WebEngine-freier Fallback-EPUB-Reader mit Kapitelnavigation und -suche sowie ein `--epub-reader` CLI-Argument zum Überschreiben der Standard-Engine hinzugefügt 
- Kaskadierende Breadcrumb-Menüs: Das Breadcrumb-Dropdown wurde in ein einspaltiges, scrollbares Layout mit unendlich vielen kaskadierenden Untermenüs umgestaltet, wodurch Überlappungs- und Mausklick-Blockaden behoben wurden

### 1.4.5 (15.08.2026)

- Erweiterter Code-Viewer (F3): Syntaxhervorhebung (Pygments), Live-Datei-Tailing, Regex-Suche und Zeilennummern hinzugefügt 
- Erweiterter Code-Editor (F4): Dynamische Codierung/EOL-Konvertierung, atomar sicheres Speichern, intelligente Einrückung und Suchen/Ersetzen hinzugefügt 
- Globales externes Drag & Drop: Ziehen Sie Dateien, einschließlich tief verschachtelter Archivinhalte, nahtlos direkt auf den macOS-Desktop oder auf Editoren von Drittanbietern (z. B. VSCode).

### 1.4.4 (15.08.2026)

- Verbesserungen der Typografie: Erhöhte Schriftgrößen in Menüs, Schaltflächen, Tooltips und Einstellungsdialogen für bessere Lesbarkeit 
- Korrekturen zur Größenänderung des Cursors: Fehlende Mauszeiger zur Größenänderung an Fensterrändern, Splittern und Tabellenspaltenüberschriften wurden wiederhergestellt 
- Korrekturen an der macOS-Benutzeroberfläche: Schwarze Auswahlhintergründe in Dropdown-Menüs behoben und Titelüberläufe in Gruppenfeldern behoben

### 1.4.3 (14.08.2026)

- Neue native macOS-Benutzeroberfläche (Aqua Blue Theme): als neues Standarddesign eingeführt, mit interaktiver Breadcrumb-Navigation (mit kaskadierendem Unterordner-Drilldown), Speicheranzeige im Mac-Stil (behobener TB-Überlauf) und abgerundeter Kapselauswahl 
- Tiefenpolierte Benutzeroberfläche: verfeinertes Layout der Schaltflächen zum Schließen von Tabs, korrigierte Überlappung der Eingabeaufforderung und einheitliche Symbolleisten-Hintergründe, Trennwände und Panel-Ränder für alle Themen 
- i18n- und App-Upgrade: Prüfung der vollständigen i18n-Abdeckung des Projekts abgeschlossen; AList/OpenList-Freigabe-API-Unterstützung im automatischen Update-Modul hinzugefügt

### 1.4.2 (13.08.2026)

- Verbesserter AI-Semantikfilter: Unterstützt das Parsen häufigerer Erweiterungen und Pluralformen und ist vollständig in i18n integriert 
- Semantische Suche UX: Wartecursor durch QProgressBar ersetzt und Verhalten der Eingabetaste für Vervollständigungen verbessert 
- Core Semantic Parsing: Verbesserte Zieltyperkennung und Schlüsselwortentfernung für eine genauere Suche in natürlicher Sprache

### 1.4.1 (13.08.2026)

- Umfassende Überprüfung und Umgestaltung der Codebasis (Batches A-D) 
- Sicherheitsverbesserungen: Potenzielle Path-Traversal- und Zugriffsschwachstellen wurden behoben 
- Parallelität und Leistung: Verbesserte Hintergrund-Thread-Sicherheit und Ausführungseffizienz 
- Architektur: Verbesserte Stabilität und Ressourcenverwaltung in Kernkomponenten

### 1.4.0 (12.08.2026)

- Umfassende VFS-Netzwerkkorrekturen: Multi-Codierungsunterstützung, Protokolltreiber, verkettete Archivmontage und Konfliktlösung 
- Erweitertes App-Upgrade-Modul: SSL-Überprüfungskorrekturen, DMG-Download-Validierung und UI-Integration 
- Versionshinweis-Benutzeroberfläche: Vollständigen Versionsverlauf bei automatischen Updates anzeigen

### 1.3.9 (12.08.2026)

- Integrierter EPUB-Reader hinzugefügt (F3-Schnellansicht) 
- Mechanismus zur Erkennung von App-Upgrades implementiert 
– Das Einfrieren des VFS-Workers während der Lösung von Dateikonflikten wurde behoben

### 1.3.8 (08.08.2026)

- Verfeinerung der Benutzeroberfläche der Baumansicht 
- Überarbeitete fsspec-Netzwerkintegration 
- Verbesserte Handhabung ungültiger Dateizeichen

### 1.3.7 (06.08.2026)

- Netzwerk-VFS-Architektur: Überarbeitung von Netzwerkdateisystemen (FTP/WebDAV/SMB) mit `fsspec`, Implementierung von asynchronem `VfsTableModel`, Streaming `StreamCopyWorker`, Remote-Dateioperationen (mkdir/umbenennen/löschen/überschreiben) und F3/F4-Remote-Anzeige/Bearbeitung 
- Taskleiste und Hotkeys: Unterstützt das Minimieren in die Taskleiste, eine globale Verknüpfung (`Option+Cmd+H`), das Umschalten des macOS Dock-Symbols und die Integration nativer Vorlagensymbole 
- LLM-Konfiguration: Einführung der Ressource `default_llm.xml` und Singleton für semantische AI-Filterung und Optionen-Benutzeroberfläche 
- Navigationsverbesserungen: Unterstützt PageUp-/PageDown-/Home-/Ende-/Fn-Navigationsverknüpfungen in Dateifenstern und Hotlist-Popups 
- Internationalisierung: Umschließen Sie alle VFS-Fehlermeldungen, Schnellansicht-Panel-Beschriftungen und Taskleistenmenüzeichenfolgen mit i18n-Übersetzungskatalogen

### 1.3.6 (04.08.2026)

- Netzwerk-VFS-Verbesserungen: Automatische UTF-8/GBK-Erkennung, dynamische Aktualisierung der Makefile-Kodierung, Fallback-Behandlung und Socket-Reset für FTP hinzufügen; Zeitüberschreitung beheben und Desynchronisation antworten 
- WebDAV- und SMB-Korrekturen: WebDAV/SMB-Root-Pfad-Stripping, Last_error-Weitergabe, Verbindungszuverlässigkeit, VFS-Symbole und Registerkartentitelanzeigen behoben 
- Miniaturansicht-Navigation: Implementieren Sie eine reibungslose 2D-Rasterpfeilnavigation für die Miniaturansicht 
- i18n & Codequalität: Korrigieren Sie beschädigte Close-Tab-Übersetzungen in zh_CN/zh_TW-Katalogen und schließen Sie die Prüfung der Codebasisoptimierung ab

### 1.3.5 (03.08.2026)

- Schnellansichtsbereich: Implementieren Sie die Schnellansichtsfunktion (`cm_QuickView`, `Cmd+Q`/`Ctrl+Q`), die Multiformat-Vorschauen, Fallback-Dateieigenschaften, symmetrisches Umdrehen, Menüintegration anzeigen und vollständiges i18n unterstützt 
- Schnellansicht-Widgets: Fügen Sie `QuickViewContainer` und `QuickViewPropertiesWidget` hinzu, die in FilePanel integriert sind 
- Polierte Benutzeroberfläche: Behebung von Problemen mit der Ausrichtung von Tab-Headern und dem Quetschen von Optionsdialogseiten im Light-Theme

### 1.3.4 (02.08.2026)

- Dateibedienfeld-Benutzeroberfläche: Hinzufügen von Umschalt+Bild-nach-oben/Umschalt+Bild-nach-unten-Stapelauswahl in Dateibedienfeldansichten 
- Dateioperationen: Fehler beim Kopieren mit F5 und beim Verschieben von Dateien/Verzeichnissen mit F6 behoben 
- Erstellen von Skripten: Legen Sie genaue Zertifikatidentitätsnamen fest, fügen Sie Zeitstempel zum Codesign hinzu und behandeln Sie den Status „Ungültig bei Beglaubigung“ ordnungsgemäß

### 1.3.3 (01.08.2026)

- Transfer Engine: Berechnen Sie die genaue Echtzeit-Übertragungsgeschwindigkeit und ETA in ProcessTransferWorker 
- Berechtigungen und Sandbox: Trennen Sie die macOS-Sandbox-Prüfungen vom Erkennungsablauf für den vollständigen Festplattenzugriff 
- Build-Skripte: Aktualisieren Sie die Build-Skript-Konfiguration für 1.3.3 DMG-signierte Builds

### 1.3.2 (01.08.2026)

- Subprocess Transfer Worker: Einfrierungs-/Startfehler im Nuitka-Standalone-App-Store-Bundle-Modus behoben 
- Agentenfähigkeiten: i18n-Vollständigkeitsprüfung zur Codeüberprüfung-Optimierungsprüfung hinzufügen

### 1.3.1 (01.08.2026)

- macOS Sandbox: Behebung des falschen Status „Vollständiger Festplattenzugriff gewährt“, der durch die `os.access`-Prüfung verursacht wurde 
- Gleichzeitige Aufgaben: Zustandsübersprechen für gleichzeitige Hintergrundoperationen auflösen 
- i18n: Chinesische Übersetzung für Stapel-Kontrollkästchen im permanenten Löschdialog hinzufügen 
- Agentenfähigkeiten: Hinzufügen und Aktualisieren der Auditfähigkeit zur Optimierung der Codeüberprüfung

### 1.3.0 (01.08.2026)

- Prozessisolierte Übertragungs-Engine: Implementieren Sie ProcessTransferWorker und ProcessIOEngine, um E/A zum Kopieren/Verschieben von Dateien vom UI-Thread auszulagern 
- Übertragungsleistung und Reaktionsfähigkeit: 10-Hz-IPC-Ratenbegrenzung, adaptive Pufferung und macOS `F_NOCACHE`-Optimierung zur Vermeidung von GUI-Rucklern 
- Code-Audit und -Härtung: 4-Phasen-Refactoring, einschließlich Parallelitäts-Mutex-Sperren, Sicherheitshärtung und Architekturbereinigungen 
- Korrekturen an der Benutzeroberfläche: Behebung des Shiboken C++-Löschfehlers, des horizontalen Panel-Modus-Layouts und der Statusanzeigesignale für Hintergrundaufgaben

### 1.2.0 (30.07.2026)

- Implementieren Sie einen globalen I/O-Prozesspool (IoWorkerPool), um blockierende Datei-I/O-Vorgänge zu isolieren und ein Einfrieren der GUI zu verhindern 
- Versionierung konfigurieren: app_version auf XML-Root-Knoten lesen/schreiben und automatische Migrations-Runner-Registrierung hinzufügen 
- Drag & Drop / Zwischenablage: Integrieren Sie die native macOS Finder Bridge, gefederte Ordner und die Zwischenablage-Statusmaschine 
- Pfaderweiterung: Gemeinsames Dienstprogramm `expand_path` hinzufügen, das `~`, `$VAR`, `%VAR%` und `%COMMANDER_PATH%` unterstützt. 
- Hotlist: Implementieren Sie den eigenständigen HotlistConfig-Singleton und die Standard-Hotlist-Konfiguration

### 1.1.0 (29.07.2026)

- Korrigieren Sie die Eintragsreihenfolge der Versionshinweise, um eine umgekehrte chronologische Sortierung unterhalb der Kopfzeile der Versionshinweise sicherzustellen 
– Korrektur des Versionsmanager-Skripts zur Unterstützung des XML-Knotens „System/LastVersion“ in „default_config.xml“. 

- Hotkeys: Fügen Sie die Standardverknüpfungen Meta+Tab und Meta+Umschalt+Tab für die Tab-Navigation hinzu 
- Lieblingsregisterkarten: Automatische Migration und Bereinigung für ältere Lieblingsregisterkarten aus der Hauptkonfiguration hinzufügen 
- Datei-Viewer: Optimieren Sie die Leistung beim Laden großer Dateien und die Speichernutzung

### 1.0.1 (22.07.2026)

> Fehler bei der F3-Textvorschau in App Store-Sandbox-Umgebungen behoben

### 1.0.0 (18.07.2026)

> Erste Implementierung der Python-Portierung von TotalCommander.