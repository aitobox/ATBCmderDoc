# Capitolo 11: Download e installazione

Grazie per il tuo interesse per ATBCmder! ATBCmder è disponibile nativamente per **macOS** (`arm64` Apple Silicon e `x86_64` Intel) e **Linux** (`x86_64` e `arm64` / `aarch64`). Scegli la sezione relativa al tuo sistema operativo qui sotto.

---

## 1. macOS

> [!IMPORTANT]
> **Requisiti di sistema e architettura (dalla v3.2.0)**  
>
> - **Edizione Mac App Store**: A partire dalla **v3.2.0**, il rilascio su Mac App Store è distribuito esclusivamente per **Apple Silicon (`arm64`)** e richiede **macOS 13.0 (Ventura) o successivo** (inclusi macOS 14 Sonoma e macOS 15 Sequoia).  
> - **Programmi di installazione DMG standalone**: Disponibili come pacchetti nativi separati **`arm64` DMG** (Apple Silicon) e **`x86_64` DMG** (Intel), entrambi compatibili con **macOS 12.0 (Monterey) o successivo**.

> [!TIP]
> **Prova gratuita completa di 90 giorni (nessun abbonamento)**  
> Sia l'edizione Mac App Store sia i pacchetti DMG autonomi includono una **prova gratuita di 90 giorni con tutte le funzionalità**, senza pagamento anticipato né rinnovi automatici: acquista la licenza a vita una sola volta solo se ti convince.

| Configurazione del tuo Mac | Opzione consigliata | Sistema minimo |
| :--- | :--- | :--- |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 13.0 o successivo | **Mac App Store** (consigliato) o `macos-arm64` DMG | macOS 13.0 (App Store) / macOS 12.0 (DMG) |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 12 (Monterey) | **`macos-arm64` DMG** standalone | macOS 12.0 |
| **Intel (`x86_64`)** + macOS 12.0 o successivo | **`macos-x86_64` DMG** standalone | macOS 12.0 |

*Suggerimento: Non sai quale chip o versione di macOS utilizzi? Fai clic su ** > Informazioni su questo Mac** nell'angolo in alto a sinistra per verificare Chip/Processore e versione di macOS.*

### 1.1 Mac App Store (consigliato)

Questo è il metodo consigliato per i **Mac Apple Silicon (M1 / M2 / M3 / M4) con macOS 13.0 o successivo**. Il download tramite il Mac App Store ufficiale garantisce aggiornamenti automatici continui, protezione sandbox nativa di macOS e la migliore integrazione di sistema.

- **Mac App Store**: [Scarica ATBCmder dal Mac App Store](https://apps.apple.com/app/atbcmder/id6792398333) *(dalla v3.2.0: solo Apple Silicon `arm64` e macOS 13.0+)*

*Nota: Se utilizzi un **Mac Intel (`x86_64`)** o **macOS 12 (Monterey)**—inclusi gli utenti attuali del Mac App Store con la versione v3.1.0 o precedente che desiderano aggiornare alla v3.2.0+—installa il pacchetto DMG standalone corrispondente riportato di seguito.*

### 1.2 Programma di installazione DMG standalone

Se utilizzi un **Mac Intel (`x86_64`)**, esegui **macOS 12 (Monterey)** o preferisci il download diretto al di fuori del Mac App Store, scarica il file DMG corrispondente all'architettura del tuo Mac da uno dei canali seguenti (entrambi supportano **macOS 12.0 o successivo**):

- **GitHub Releases**: [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **Mirror di download**: [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)
  - **`ATBCmder-<version>-macos-arm64.dmg`**: Per Mac Apple Silicon (M1 / M2 / M3 / M4, macOS 12.0+)
  - **`ATBCmder-<version>-macos-x86_64.dmg`**: Per Mac Intel (`x86_64`, macOS 12.0+)

*Nota: Quando installi tramite DMG, macOS Gatekeeper potrebbe chiederti di confermare l'apertura dell'app in **Impostazioni di sistema > Privacy e sicurezza** al primo avvio.*

### 1.3 Concedere l'accesso completo al disco

ATBCmder è uno strumento di gestione dei file e richiede autorizzazioni esplicite di gestione del disco da parte dell'utente. Si prega di seguire questi passaggi: 

1. Fai clic sull'icona Apple nell'angolo in alto a sinistra dello schermo e seleziona **Impostazioni di sistema** (o "Preferenze di Sistema" nelle versioni macOS precedenti). 
2. Vai a **Privacy e sicurezza** nel menu di sinistra o di destra. 
3. Scorri verso il basso e seleziona **Accesso completo al disco**. 
4. Trova l'applicazione (**ATBCmder**) nell'elenco e attiva l'interruttore per accenderla. Se l'applicazione non è nell'elenco, fai clic sul pulsante **+** in basso per aggiungerla manualmente. 
5. Il sistema ti chiederà di inserire la password di accesso del tuo Mac o di utilizzare Touch ID per confermare le modifiche.

---

## 2. Linux

ATBCmder funziona nativamente su **Wayland** e **X11** (`QT_QPA_PLATFORM` usa in modo predefinito `wayland;xcb`) sulle distribuzioni Linux **`x86_64`** (`amd64`) e **`arm64`** (`aarch64`):

- **`x86_64` (`amd64`)**: `glibc >= 2.28`, `libstdc++` (`GLIBCXX >= 3.4.25`) — Ubuntu 20.04+, Debian 10+, Fedora 36+, RHEL / AlmaLinux / Rocky Linux 8+, openSUSE Leap 15+, Arch Linux.
- **`arm64` (`aarch64`)**: `glibc >= 2.31`, `libstdc++` (`GLIBCXX >= 3.4.28`) — Ubuntu 20.04+, Debian 11+, Raspberry Pi OS Bullseye+, Fedora 36+, RHEL / AlmaLinux / Rocky Linux 9+, Arch Linux ARM.

### 2.1 Installazione tramite repository ufficiali (consigliata)

L'installazione dai nostri repository firmati con GPG integra ATBCmder con il gestore di pacchetti della tua distribuzione in modo che le versioni future vengano aggiornate automaticamente insieme agli aggiornamenti di sistema.

#### Ubuntu / Debian / Linux Mint / Deepin (`apt` — `amd64` e `arm64`)

1. Aggiungi una sola volta la chiave di firma e l'origine del repository:
   ```bash
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.gpg | sudo tee /usr/share/keyrings/atbcmder.gpg >/dev/null
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.sources | sudo tee /etc/apt/sources.list.d/atbcmder.sources >/dev/null
   ```

2. Installa ATBCmder:
   ```bash
   sudo apt update
   sudo apt install atbcmder
   ```

- **Aggiornamento**: `sudo apt update && sudo apt install --only-upgrade atbcmder`
- **Disinstallazione**: `sudo apt remove atbcmder`

#### Fedora / RHEL / Rocky Linux / AlmaLinux (`dnf` — `x86_64` e `aarch64`)

1. Aggiungi la definizione del repository e installa ATBCmder (`dnf` importa e verifica automaticamente la chiave GPG alla prima installazione):
   ```bash
   sudo curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.repo -o /etc/yum.repos.d/atbcmder.repo
   sudo dnf install atbcmder
   ```

- **Aggiornamento**: `sudo dnf upgrade`
- **Disinstallazione**: `sudo dnf remove atbcmder`

#### openSUSE (`zypper` — `x86_64` e `aarch64`)

1. Importa la chiave di firma, aggiungi il repository e installa ATBCmder:
   ```bash
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper addrepo -f https://aitobox.github.io/ATBCmder/atbcmder.repo
   sudo zypper refresh
   sudo zypper install atbcmder
   ```

- **Aggiornamento**: `sudo zypper update atbcmder`
- **Disinstallazione**: `sudo zypper remove atbcmder`

#### Arch Linux / Manjaro / EndeavourOS

- **Compila direttamente da un `PKGBUILD` di rilascio** (scarica `PKGBUILD` da [GitHub Releases](https://github.com/aitobox/ATBCmder/releases)):
  ```bash
  makepkg -si
  ```

- **Tramite helper AUR** *(non appena `atbcmder-bin` sarà pubblicato su AUR)*:
  ```bash
  yay -S atbcmder-bin    # oppure: paru -S atbcmder-bin
  ```

- **Disinstallazione**: `sudo pacman -R atbcmder-bin`

### 2.2 Download manuale e installazione dei pacchetti

Se preferisci l'installazione offline, non puoi aggiungere repository esterni o non disponi dei privilegi di root (AppImage portatile / `.tar.gz`), scarica il pacchetto corrispondente alla tua distribuzione e architettura CPU da:

- **GitHub Releases**: [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **Mirror di download**: [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)

*(Verifica la tua architettura con `uname -m`: `x86_64` corrisponde a `amd64` / `x86_64`; `aarch64` corrisponde a `arm64` / `aarch64`.)*

1. **Pacchetto locale `.deb` per Debian / Ubuntu** (`x86_64` o `arm64`):
   ```bash
   sudo apt update
   sudo apt install ./ATBCmder-<version>-linux-x86_64.deb    # oppure -linux-arm64.deb su ARM64
   ```
   Installa il pacchetto `atbcmder` in `/opt/atbcmder`, rende disponibile `atbcmder` in `/usr/bin/atbcmder` e registra l'icona nel launcher desktop.

2. **Pacchetto locale `.rpm` per Fedora / RHEL / openSUSE** (`x86_64` o `arm64`):
   ```bash
   # Fedora / RHEL / Rocky / AlmaLinux
   sudo dnf install ./ATBCmder-<version>-linux-x86_64.rpm    # oppure -linux-arm64.rpm su ARM64

   # openSUSE (importa prima la chiave GPG per la verifica degli RPM firmati)
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper install ./ATBCmder-<version>-linux-x86_64.rpm    # oppure -linux-arm64.rpm su ARM64
   ```
   *Suggerimento: Preferisci `dnf` o `zypper` rispetto a `rpm -i` diretto in modo che le dipendenze desktop condivise (`libxcb-cursor`, `mesa-libGL`, ecc.) vengano risolte automaticamente.*

3. **AppImage portatile** (`x86_64`, senza privilegi di root):
   ```bash
   chmod +x ATBCmder-<version>-linux-x86_64.AppImage
   ./ATBCmder-<version>-linux-x86_64.AppImage
   ```
   Se il tuo sistema non dispone di FUSE 2 (`libfuse2` / `libfuse2t64`), eseguilo senza FUSE:
   ```bash
   ./ATBCmder-<version>-linux-x86_64.AppImage --appimage-extract-and-run
   ```

4. **Archivio binario portatile (`.tar.gz` — `x86_64` e `arm64`, senza privilegi di root)**:
   ```bash
   tar -xzf ATBCmder-<version>-linux-x86_64.tar.gz    # oppure -linux-arm64.tar.gz
   ./ATBCmder-<version>-linux-x86_64/bin/atbcmder
   ```
   Opzionale: crea un collegamento simbolico di `./bin/atbcmder` in `~/.local/bin/atbcmder` e copia `atbcmder.desktop` / `atbcmder.svg` in `~/.local/share/`.

5. **Verifica dei checksum e aggiornamenti**:
   - Verifica qualsiasi pacchetto scaricato prima dell'installazione utilizzando il relativo file `.sha256`:
     ```bash
     sha256sum -c ATBCmder-<version>-linux-x86_64.tar.gz.sha256
     ```

   - **Aggiornamenti**: Le build portatili `.AppImage` e `.tar.gz` supportano gli **aggiornamenti in-app** (**Aiuto → Controlla aggiornamenti**, verificati tramite SHA-256 e firma Ed25519 `.sig`). Le installazioni tramite `.deb`, `.rpm` e AUR sono **solo di notifica** all'interno dell'app e si aggiornano in modo pulito tramite `apt`, `dnf`, `zypper` o `makepkg`/AUR.

---

## 3. Guida alla denominazione dei pacchetti di rilascio

Tutti i pacchetti di rilascio scaricabili per macOS e Linux seguono la convenzione unificata **`ATBCmder-<version>-<platform>-<arch>.<ext>`** (mentre i metadati interni Debian/RPM continuano a usare il nome pacchetto `atbcmder`, quindi comandi come `sudo apt install atbcmder` e `sudo dnf install atbcmder` rimangono invariati).

| Nome file su GitHub Releases | Piattaforma | Architettura | Formato / Scopo |
|---|---|---|---|
| `ATBCmder-<ver>-macos-arm64.dmg` | macOS 12+ | Apple Silicon (`arm64`) | Programma di installazione immagine disco macOS standalone |
| `ATBCmder-<ver>-macos-x86_64.dmg` | macOS 12+ | Intel (`x86_64`) | Programma di installazione immagine disco macOS standalone |
| `ATBCmder-<ver>-macos-arm64.pkg` | macOS 13+ | Apple Silicon (`arm64`) | PKG firmato per Mac App Store (Apple Silicon) |
| `ATBCmder-<ver>-macos-universal.pkg` | macOS 12+ | Universal (`arm64` + `x86_64`) | PKG universale firmato per Mac App Store |
| `ATBCmder-<ver>-linux-x86_64.AppImage` | Linux | `x86_64` | AppImage portatile a file singolo |
| `ATBCmder-<ver>-linux-x86_64.tar.gz` | Linux | `x86_64` | Archivio portatile estrai-ed-esegui |
| `ATBCmder-<ver>-linux-arm64.tar.gz` | Linux | `arm64` / `aarch64` | Archivio portatile estrai-ed-esegui |
| `ATBCmder-<ver>-linux-x86_64.deb` | Debian / Ubuntu | `x86_64` (`amd64`) | Pacchetto nativo `.deb` (nome pacchetto: `atbcmder`) |
| `ATBCmder-<ver>-linux-arm64.deb` | Debian / Ubuntu | `arm64` (`aarch64`) | Pacchetto nativo `.deb` (nome pacchetto: `atbcmder`) |
| `ATBCmder-<ver>-linux-x86_64.rpm` | Fedora / RHEL / openSUSE | `x86_64` | Pacchetto nativo `.rpm` (nome pacchetto: `atbcmder`) |
| `ATBCmder-<ver>-linux-arm64.rpm` | Fedora / RHEL / openSUSE | `arm64` (`aarch64`) | Pacchetto nativo `.rpm` (nome pacchetto: `atbcmder`) |
| `PKGBUILD`, `.SRCINFO` | Arch Linux | `x86_64` | Ricetta di compilazione AUR / `makepkg` (usa `linux-x86_64.tar.gz`) |
| `*.sha256`, `*.sig`, `checksums.txt`, `latest.json` | Tutti | Tutte | Checksum di integrità, firme Ed25519 e manifest dell'updater |
| `Packages`, `Packages.gz`, `Release`, `Release.gpg`, `InRelease`, `atbcmder.gpg`, `atbcmder.asc` | Linux (APT) | `amd64`, `arm64` | Metadati del repository APT piatto firmati con GPG (usati automaticamente da `apt`; ignorabili per il download manuale) |

> [!NOTE]
> **Le versioni precedenti (`3.5.0` / `3.5.1` e anteriori)** utilizzavano nomi file legacy come `ATBCmder-3.5.0-arm64.dmg`, `ATBCmder-3.5.0-x86_64.AppImage`, `atbcmder_<ver>_amd64.deb` / `_arm64.deb` e `atbcmder-<ver>-1.x86_64.rpm` / `.aarch64.rpm`. L'updater integrato di ATBCmder accetta sia i nomi legacy sia quelli unificati.
