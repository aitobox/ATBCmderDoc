# Chapitre 11: Téléchargement et installation

Merci de votre intérêt pour ATBCmder ! ATBCmder est disponible nativement pour **macOS** (`arm64` Apple Silicon et `x86_64` Intel) et **Linux** (`x86_64` et `arm64` / `aarch64`). Choisissez la section ci-dessous correspondant à votre système d'exploitation.

---

## 1. macOS

> [!IMPORTANT]
> **Exigences système et architecture (à partir de la v3.2.0)**  
>
> - **Édition Mac App Store** : À partir de la **version 3.2.0**, la version Mac App Store est publiée exclusivement pour **Apple Silicon (`arm64`)** et nécessite **macOS 13.0 (Ventura) ou version ultérieure** (y compris macOS 14 Sonoma et macOS 15 Sequoia).  
> - **Programmes d'installation DMG autonomes** : Proposés sous forme de paquets natifs distincts **`arm64` DMG** (Apple Silicon) et **`x86_64` DMG** (Intel), tous deux compatibles avec **macOS 12.0 (Monterey) ou version ultérieure**.

> [!TIP]
> **Essai gratuit complet de 90 jours (sans abonnement)**  
> L'édition Mac App Store comme les installateurs DMG autonomes incluent un **essai gratuit de 90 jours avec toutes les fonctionnalités**, sans paiement immédiat ni prélèvement automatique : vous n'achetez une licence perpétuelle en une seule fois que si l'application vous convient.

| Configuration de votre Mac | Option recommandée | Système minimal requis |
| :--- | :--- | :--- |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 13.0 ou ultérieur | **Mac App Store** (recommandé) ou `macos-arm64` DMG | macOS 13.0 (App Store) / macOS 12.0 (DMG) |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 12 (Monterey) | **`macos-arm64` DMG** autonome | macOS 12.0 |
| **Intel (`x86_64`)** + macOS 12.0 ou ultérieur | **`macos-x86_64` DMG** autonome | macOS 12.0 |

*Astuce : Vous ne savez pas quelle puce ou version de macOS vous utilisez ? Cliquez sur ** > À propos de ce Mac** en haut à gauche pour vérifier votre puce/processeur et votre version de macOS.*

### 1.1 Mac App Store (recommandé)

Il s'agit de la méthode recommandée pour les **Mac Apple Silicon (M1 / M2 / M3 / M4) exécutant macOS 13.0 ou version ultérieure**. Le téléchargement via le Mac App Store officiel vous garantit des mises à jour automatiques transparentes, une protection native du bac à sable macOS et la meilleure intégration système.

- **Mac App Store** : [Télécharger ATBCmder sur le Mac App Store](https://apps.apple.com/app/atbcmder/id6792398333) *(à partir de la v3.2.0 : Apple Silicon `arm64` et macOS 13.0+ uniquement)*

*Remarque : Si vous utilisez un **Mac Intel (`x86_64`)** ou **macOS 12 (Monterey)**—y compris les utilisateurs actuels du Mac App Store en v3.1.0 ou antérieure souhaitant passer à la v3.2.0+—veuillez installer le DMG autonome correspondant ci-dessous.*

### 1.2 Programme d'installation DMG autonome

Si vous utilisez un **Mac Intel (`x86_64`)**, **macOS 12 (Monterey)**, ou si vous préférez les téléchargements directs hors Mac App Store, téléchargez l'image DMG correspondant à l'architecture de votre Mac depuis l'un des canaux ci-dessous (les deux prennent en charge **macOS 12.0 ou version ultérieure**) :

- **GitHub Releases** : [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **Miroir de téléchargement** : [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)
  - **`ATBCmder-<version>-macos-arm64.dmg`** : Pour les Mac Apple Silicon (M1 / M2 / M3 / M4, macOS 12.0+)
  - **`ATBCmder-<version>-macos-x86_64.dmg`** : Pour les Mac Intel (`x86_64`, macOS 12.0+)

*Remarque : Lors de l'installation via DMG, macOS Gatekeeper peut vous inviter à confirmer l'ouverture de l'application dans **Réglages Système > Confidentialité et sécurité** lors du premier lancement.*

### 1.3 Accorder l'accès complet au disque

ATBCmder est un outil de gestion de fichiers et nécessite des autorisations explicites de gestion de disque de la part de l'utilisateur. Veuillez suivre ces étapes : 

1. Cliquez sur l'icône Apple dans le coin supérieur gauche de votre écran et sélectionnez **Paramètres système** (ou « Préférences Système » sur les anciennes versions de macOS). 
2. Accédez à **Confidentialité et sécurité** dans le menu de gauche ou de droite. 
3. Faites défiler vers le bas et sélectionnez **Accès complet au disque**. 
4. Recherchez l'application (**ATBCmder**) dans la liste et activez le commutateur pour l'activer. Si l'application ne figure pas dans la liste, cliquez sur le bouton **+** en bas pour l'ajouter manuellement. 
5. Le système vous demandera de saisir votre mot de passe de connexion Mac ou d'utiliser Touch ID pour confirmer les modifications.

---

## 2. Linux

ATBCmder fonctionne nativement sous **Wayland** et **X11** (`QT_QPA_PLATFORM` utilise par défaut `wayland;xcb`) sur les distributions Linux **`x86_64`** (`amd64`) et **`arm64`** (`aarch64`) :

- **`x86_64` (`amd64`)** : `glibc >= 2.28`, `libstdc++` (`GLIBCXX >= 3.4.25`) — Ubuntu 20.04+, Debian 10+, Fedora 36+, RHEL / AlmaLinux / Rocky Linux 8+, openSUSE Leap 15+, Arch Linux.
- **`arm64` (`aarch64`)** : `glibc >= 2.31`, `libstdc++` (`GLIBCXX >= 3.4.28`) — Ubuntu 20.04+, Debian 11+, Raspberry Pi OS Bullseye+, Fedora 36+, RHEL / AlmaLinux / Rocky Linux 9+, Arch Linux ARM.

### 2.1 Installer via les dépôts officiels (recommandé)

L'installation depuis nos dépôts signés par GPG intègre ATBCmder au gestionnaire de paquets de votre distribution afin que les futures versions se mettent à jour automatiquement avec le système.

#### Ubuntu / Debian / Linux Mint / Deepin (`apt` — `amd64` & `arm64`)

1. Ajoutez la clé de signature et la source du dépôt une seule fois :
   ```bash
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.gpg | sudo tee /usr/share/keyrings/atbcmder.gpg >/dev/null
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.sources | sudo tee /etc/apt/sources.list.d/atbcmder.sources >/dev/null
   ```

2. Installez ATBCmder :
   ```bash
   sudo apt update
   sudo apt install atbcmder
   ```

- **Mettre à niveau** : `sudo apt update && sudo apt install --only-upgrade atbcmder`
- **Désinstaller** : `sudo apt remove atbcmder`

#### Fedora / RHEL / Rocky Linux / AlmaLinux (`dnf` — `x86_64` & `aarch64`)

1. Ajoutez la définition du dépôt et installez ATBCmder (`dnf` importe et vérifie automatiquement la clé GPG lors de la première installation) :
   ```bash
   sudo curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.repo -o /etc/yum.repos.d/atbcmder.repo
   sudo dnf install atbcmder
   ```

- **Mettre à niveau** : `sudo dnf upgrade`
- **Désinstaller** : `sudo dnf remove atbcmder`

#### openSUSE (`zypper` — `x86_64` & `aarch64`)

1. Importez la clé de signature, ajoutez le dépôt et installez ATBCmder :
   ```bash
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper addrepo -f https://aitobox.github.io/ATBCmder/atbcmder.repo
   sudo zypper refresh
   sudo zypper install atbcmder
   ```

- **Mettre à niveau** : `sudo zypper update atbcmder`
- **Désinstaller** : `sudo zypper remove atbcmder`

#### Arch Linux / Manjaro / EndeavourOS

- **Compiler directement depuis un `PKGBUILD` de release** (téléchargez le `PKGBUILD` depuis [GitHub Releases](https://github.com/aitobox/ATBCmder/releases)) :
  ```bash
  makepkg -si
  ```

- **Via un assistant AUR** *(une fois `atbcmder-bin` publié sur l'AUR)* :
  ```bash
  yay -S atbcmder-bin    # ou : paru -S atbcmder-bin
  ```

- **Désinstaller** : `sudo pacman -R atbcmder-bin`

### 2.2 Téléchargement manuel et installation de paquets

Si vous préférez une installation hors ligne, ne pouvez pas ajouter de dépôts externes ou ne disposez pas des droits root (AppImage portable / `.tar.gz`), téléchargez le paquet correspondant à votre distribution et à votre architecture CPU depuis :

- **GitHub Releases** : [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **Miroir de téléchargement** : [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)

*(Vérifiez votre architecture avec `uname -m` : `x86_64` correspond à `amd64` / `x86_64` ; `aarch64` correspond à `arm64` / `aarch64`.)*

1. **Paquet local `.deb` Debian / Ubuntu** (`x86_64` ou `arm64`) :
   ```bash
   sudo apt update
   sudo apt install ./ATBCmder-<version>-linux-x86_64.deb    # ou -linux-arm64.deb sur ARM64
   ```
   Installe le paquet `atbcmder` dans `/opt/atbcmder`, expose `atbcmder` dans `/usr/bin/atbcmder` et enregistre l'icône du lanceur de bureau.

2. **Paquet local `.rpm` Fedora / RHEL / openSUSE** (`x86_64` ou `arm64`) :
   ```bash
   # Fedora / RHEL / Rocky / AlmaLinux
   sudo dnf install ./ATBCmder-<version>-linux-x86_64.rpm    # ou -linux-arm64.rpm sur ARM64

   # openSUSE (importez d'abord la clé GPG pour la vérification des RPM signés)
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper install ./ATBCmder-<version>-linux-x86_64.rpm    # ou -linux-arm64.rpm sur ARM64
   ```
   *Astuce : Préférez `dnf` ou `zypper` à `rpm -i` brut afin que les dépendances de bureau partagées (`libxcb-cursor`, `mesa-libGL`, etc.) soient résolues automatiquement.*

3. **AppImage portable** (`x86_64`, sans privilèges root) :
   ```bash
   chmod +x ATBCmder-<version>-linux-x86_64.AppImage
   ./ATBCmder-<version>-linux-x86_64.AppImage
   ```
   Si votre système ne dispose pas de FUSE 2 (`libfuse2` / `libfuse2t64`), exécutez-le sans FUSE :
   ```bash
   ./ATBCmder-<version>-linux-x86_64.AppImage --appimage-extract-and-run
   ```

4. **Archive binaire portable (`.tar.gz` — `x86_64` & `arm64`, sans privilèges root)** :
   ```bash
   tar -xzf ATBCmder-<version>-linux-x86_64.tar.gz    # ou -linux-arm64.tar.gz
   ./ATBCmder-<version>-linux-x86_64/bin/atbcmder
   ```
   Facultatif : créez un lien symbolique de `./bin/atbcmder` vers `~/.local/bin/atbcmder` et copiez `atbcmder.desktop` / `atbcmder.svg` dans `~/.local/share/`.

5. **Vérifier les sommes de contrôle et mettre à jour** :
   - Vérifiez tout paquet téléchargé avant installation à l'aide de son fichier `.sha256` associé :
     ```bash
     sha256sum -c ATBCmder-<version>-linux-x86_64.tar.gz.sha256
     ```

   - **Mises à jour** : Les formats portables `.AppImage` et `.tar.gz` prennent en charge les **mises à jour intégrées** (**Aide → Rechercher des mises à jour**, vérifiées par SHA-256 et signature Ed25519 `.sig`). Les installations `.deb`, `.rpm` et AUR fonctionnent en **notification uniquement** dans l'application et se mettent à jour proprement via `apt`, `dnf`, `zypper` ou `makepkg`/AUR.

---

## 3. Guide de nommage des paquets de version

Tous les paquets téléchargeables pour macOS et Linux suivent la convention unifiée **`ATBCmder-<version>-<platform>-<arch>.<ext>`** (tandis que les métadonnées internes Debian/RPM continuent d'utiliser le nom de paquet `atbcmder`, de sorte que des commandes telles que `sudo apt install atbcmder` et `sudo dnf install atbcmder` restent inchangées).

| Nom de fichier sur GitHub Releases | Plateforme | Architecture | Format / Usage |
|---|---|---|---|
| `ATBCmder-<ver>-macos-arm64.dmg` | macOS 12+ | Apple Silicon (`arm64`) | Programme d'installation d'image disque macOS autonome |
| `ATBCmder-<ver>-macos-x86_64.dmg` | macOS 12+ | Intel (`x86_64`) | Programme d'installation d'image disque macOS autonome |
| `ATBCmder-<ver>-macos-arm64.pkg` | macOS 13+ | Apple Silicon (`arm64`) | Paquet PKG Mac App Store signé (Apple Silicon) |
| `ATBCmder-<ver>-macos-universal.pkg` | macOS 12+ | Universal (`arm64` + `x86_64`) | Paquet PKG universel Mac App Store signé |
| `ATBCmder-<ver>-linux-x86_64.AppImage` | Linux | `x86_64` | AppImage portable en fichier unique |
| `ATBCmder-<ver>-linux-x86_64.tar.gz` | Linux | `x86_64` | Archive portable à extraire et exécuter |
| `ATBCmder-<ver>-linux-arm64.tar.gz` | Linux | `arm64` / `aarch64` | Archive portable à extraire et exécuter |
| `ATBCmder-<ver>-linux-x86_64.deb` | Debian / Ubuntu | `x86_64` (`amd64`) | Paquet `.deb` natif (nom du paquet : `atbcmder`) |
| `ATBCmder-<ver>-linux-arm64.deb` | Debian / Ubuntu | `arm64` (`aarch64`) | Paquet `.deb` natif (nom du paquet : `atbcmder`) |
| `ATBCmder-<ver>-linux-x86_64.rpm` | Fedora / RHEL / openSUSE | `x86_64` | Paquet `.rpm` natif (nom du paquet : `atbcmder`) |
| `ATBCmder-<ver>-linux-arm64.rpm` | Fedora / RHEL / openSUSE | `arm64` (`aarch64`) | Paquet `.rpm` natif (nom du paquet : `atbcmder`) |
| `PKGBUILD`, `.SRCINFO` | Arch Linux | `x86_64` | Recette de compilation AUR / `makepkg` (utilise `linux-x86_64.tar.gz`) |
| `*.sha256`, `*.sig`, `checksums.txt`, `latest.json` | Tous | Toutes | Sommes de contrôle d'intégrité, signatures Ed25519 et manifeste de mise à jour |
| `Packages`, `Packages.gz`, `Release`, `Release.gpg`, `InRelease`, `atbcmder.gpg`, `atbcmder.asc` | Linux (APT) | `amd64`, `arm64` | Métadonnées du dépôt APT plat signées par GPG (utilisées automatiquement par `apt` ; ignorables en téléchargement manuel) |

> [!NOTE]
> **Les anciennes versions (`3.5.0` / `3.5.1` et antérieures)** utilisaient d'anciens noms de fichiers tels que `ATBCmder-3.5.0-arm64.dmg`, `ATBCmder-3.5.0-x86_64.AppImage`, `atbcmder_<ver>_amd64.deb` / `_arm64.deb` et `atbcmder-<ver>-1.x86_64.rpm` / `.aarch64.rpm`. Le programme de mise à jour intégré d'ATBCmder accepte aussi bien les anciens noms que les noms unifiés.
