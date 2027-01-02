# Capítulo 11: Descarga e instalación

¡Gracias por su interés en ATBCmder! ATBCmder está disponible de forma nativa para **macOS** (`arm64` Apple Silicon y `x86_64` Intel) y **Linux** (`x86_64` y `arm64` / `aarch64`). Elija la sección correspondiente a su sistema operativo a continuación.

---

## 1. macOS

> [!IMPORTANT]
> **Requisitos del sistema y arquitectura (desde v3.2.0)**  
>
> - **Edición de Mac App Store**: A partir de la **versión 3.2.0**, la versión de Mac App Store se publica exclusivamente para **Apple Silicon (`arm64`)** y requiere **macOS 13.0 (Ventura) o posterior** (incluidos macOS 14 Sonoma y macOS 15 Sequoia).  
> - **Instaladores DMG independientes**: Se distribuyen como paquetes nativos separados **`arm64` DMG** (Apple Silicon) y **`x86_64` DMG** (Intel), ambos compatibles con **macOS 12.0 (Monterey) o posterior**.

> [!TIP]
> **Prueba gratuita completa de 90 días (sin suscripción)**  
> Tanto la edición de Mac App Store como los instaladores DMG independientes incluyen una **prueba gratuita de 90 días con todas las funciones**, sin pago inicial ni cobros recurrentes: solo realiza un pago único por la licencia perpetua si decide quedarse con ella.

| Configuración de su Mac | Opción recomendada | Sistema mínimo requerido |
| :--- | :--- | :--- |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 13.0 o posterior | **Mac App Store** (recomendada) o `macos-arm64` DMG | macOS 13.0 (App Store) / macOS 12.0 (DMG) |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 12 (Monterey) | **`macos-arm64` DMG** independiente | macOS 12.0 |
| **Intel (`x86_64`)** + macOS 12.0 o posterior | **`macos-x86_64` DMG** independiente | macOS 12.0 |

*Consejo: ¿No está seguro de qué chip o versión de macOS tiene? Haga clic en ** > Acerca de este Mac** en la esquina superior izquierda para consultar su chip/procesador y versión de macOS.*

### 1.1 Tienda de aplicaciones de Mac (recomendada)

Este es el método de instalación recomendado para **Mac con Apple Silicon (M1 / M2 / M3 / M4) que ejecuten macOS 13.0 o posterior**. La descarga desde la Mac App Store oficial le brinda actualizaciones automáticas en segundo plano, protección nativa de entorno aislado (Sandbox) de macOS y la mejor integración del sistema.

- **Mac App Store**: [Descargar ATBCmder en Mac App Store](https://apps.apple.com/app/atbcmder/id6792398333) *(desde v3.2.0: solo Apple Silicon `arm64` y macOS 13.0+)*

*Nota: Si utiliza un **Mac Intel (`x86_64`)** o **macOS 12 (Monterey)**—incluidos los usuarios actuales de Mac App Store en v3.1.0 o anterior que deseen actualizar a v3.2.0+—descargue el instalador DMG independiente correspondiente a continuación.*

### 1.2 Instalador DMG independiente

Si utiliza un **Mac Intel (`x86_64`)**, ejecuta **macOS 12 (Monterey)** o prefiere descargas directas fuera de Mac App Store, descargue el archivo DMG correspondiente a la arquitectura de su Mac desde cualquiera de los canales siguientes (ambos son compatibles con **macOS 12.0 o posterior**):

- **GitHub Releases**: [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **Espejo de descarga**: [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)
  - **`ATBCmder-<version>-macos-arm64.dmg`**: Para Mac con Apple Silicon (M1 / M2 / M3 / M4, macOS 12.0+)
  - **`ATBCmder-<version>-macos-x86_64.dmg`**: Para Mac con Intel (`x86_64`, macOS 12.0+)

*Nota: Al instalar mediante DMG, macOS Gatekeeper puede pedirle que confirme la apertura de la aplicación en **Configuración del sistema > Privacidad y seguridad** la primera vez que la inicie.*

### 1.3 Otorgar acceso completo al disco

ATBCmder es una herramienta de administración de archivos y requiere permisos explícitos de administración de disco por parte del usuario. Siga estos pasos: 

1. Haga clic en el ícono de Apple en la esquina superior izquierda de su pantalla y seleccione **Configuración del sistema** (o "Preferencias del sistema" en versiones anteriores de macOS). 
2. Navegue hasta **Privacidad y seguridad** en el menú izquierdo o derecho. 
3. Desplácese hacia abajo y seleccione **Acceso total al disco**. 
4. Busque la aplicación (**ATBCmder**) en la lista y mueva el interruptor para encenderla. Si la aplicación no está en la lista, haga clic en el botón **+** en la parte inferior para agregarla manualmente. 
5. El sistema le pedirá que ingrese su contraseña de inicio de sesión de Mac o use Touch ID para confirmar los cambios.

---

## 2. Linux

ATBCmder se ejecuta de forma nativa en **Wayland** y **X11** (`QT_QPA_PLATFORM` usa `wayland;xcb` de manera predeterminada) en distribuciones Linux **`x86_64`** (`amd64`) y **`arm64`** (`aarch64`):

- **`x86_64` (`amd64`)**: `glibc >= 2.28`, `libstdc++` (`GLIBCXX >= 3.4.25`) — Ubuntu 20.04+, Debian 10+, Fedora 36+, RHEL / AlmaLinux / Rocky Linux 8+, openSUSE Leap 15+, Arch Linux.
- **`arm64` (`aarch64`)**: `glibc >= 2.31`, `libstdc++` (`GLIBCXX >= 3.4.28`) — Ubuntu 20.04+, Debian 11+, Raspberry Pi OS Bullseye+, Fedora 36+, RHEL / AlmaLinux / Rocky Linux 9+, Arch Linux ARM.

### 2.1 Instalar mediante repositorios oficiales de paquetes (recomendado)

La instalación desde nuestros repositorios firmados con GPG integra ATBCmder con el gestor de paquetes de su distribución para que las futuras versiones se actualicen automáticamente junto con las actualizaciones del sistema.

#### Ubuntu / Debian / Linux Mint / Deepin (`apt` — `amd64` y `arm64`)

1. Agregue la clave de firma y la fuente del repositorio una única vez:
   ```bash
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.gpg | sudo tee /usr/share/keyrings/atbcmder.gpg >/dev/null
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.sources | sudo tee /etc/apt/sources.list.d/atbcmder.sources >/dev/null
   ```

2. Instale ATBCmder:
   ```bash
   sudo apt update
   sudo apt install atbcmder
   ```

- **Actualizar**: `sudo apt update && sudo apt install --only-upgrade atbcmder`
- **Desinstalar**: `sudo apt remove atbcmder`

#### Fedora / RHEL / Rocky Linux / AlmaLinux (`dnf` — `x86_64` y `aarch64`)

1. Agregue la definición del repositorio e instale ATBCmder (`dnf` importa y verifica automáticamente la clave GPG en la primera instalación):
   ```bash
   sudo curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.repo -o /etc/yum.repos.d/atbcmder.repo
   sudo dnf install atbcmder
   ```

- **Actualizar**: `sudo dnf upgrade`
- **Desinstalar**: `sudo dnf remove atbcmder`

#### openSUSE (`zypper` — `x86_64` y `aarch64`)

1. Importe la clave de firma, agregue el repositorio e instale ATBCmder:
   ```bash
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper addrepo -f https://aitobox.github.io/ATBCmder/atbcmder.repo
   sudo zypper refresh
   sudo zypper install atbcmder
   ```

- **Actualizar**: `sudo zypper update atbcmder`
- **Desinstalar**: `sudo zypper remove atbcmder`

#### Arch Linux / Manjaro / EndeavourOS

- **Compilar directamente desde un `PKGBUILD` de lanzamiento** (descargue `PKGBUILD` desde [GitHub Releases](https://github.com/aitobox/ATBCmder/releases)):
  ```bash
  makepkg -si
  ```

- **Mediante un asistente de AUR** *(una vez que `atbcmder-bin` esté publicado en AUR)*:
  ```bash
  yay -S atbcmder-bin    # o: paru -S atbcmder-bin
  ```

- **Desinstalar**: `sudo pacman -R atbcmder-bin`

### 2.2 Descarga manual e instalación de paquetes

Si prefiere una instalación sin conexión, no puede agregar repositorios externos o no tiene privilegios de root (AppImage portátil / `.tar.gz`), descargue el paquete correspondiente a su distribución y arquitectura de CPU desde:

- **GitHub Releases**: [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **Espejo de descarga**: [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)

*(Compruebe su arquitectura con `uname -m`: `x86_64` corresponde a `amd64` / `x86_64`; `aarch64` corresponde a `arm64` / `aarch64`.)*

1. **Paquete local `.deb` de Debian / Ubuntu** (`x86_64` o `arm64`):
   ```bash
   sudo apt update
   sudo apt install ./ATBCmder-<version>-linux-x86_64.deb    # o -linux-arm64.deb en ARM64
   ```
   Instala el paquete `atbcmder` en `/opt/atbcmder`, expone `atbcmder` en `/usr/bin/atbcmder` y registra el icono del lanzador de escritorio.

2. **Paquete local `.rpm` de Fedora / RHEL / openSUSE** (`x86_64` o `arm64`):
   ```bash
   # Fedora / RHEL / Rocky / AlmaLinux
   sudo dnf install ./ATBCmder-<version>-linux-x86_64.rpm    # o -linux-arm64.rpm en ARM64

   # openSUSE (importe primero la clave GPG para verificar los RPM firmados)
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper install ./ATBCmder-<version>-linux-x86_64.rpm    # o -linux-arm64.rpm en ARM64
   ```
   *Consejo: Prefiera `dnf` o `zypper` frente a `rpm -i` directo para que las dependencias compartidas de escritorio (`libxcb-cursor`, `mesa-libGL`, etc.) se resuelvan automáticamente.*

3. **AppImage portátil** (`x86_64`, sin necesidad de root):
   ```bash
   chmod +x ATBCmder-<version>-linux-x86_64.AppImage
   ./ATBCmder-<version>-linux-x86_64.AppImage
   ```
   Si su sistema carece de FUSE 2 (`libfuse2` / `libfuse2t64`), ejecútelo sin FUSE:
   ```bash
   ./ATBCmder-<version>-linux-x86_64.AppImage --appimage-extract-and-run
   ```

4. **Archivo binario portátil (`.tar.gz` — `x86_64` y `arm64`, sin necesidad de root)**:
   ```bash
   tar -xzf ATBCmder-<version>-linux-x86_64.tar.gz    # o -linux-arm64.tar.gz
   ./ATBCmder-<version>-linux-x86_64/bin/atbcmder
   ```
   Opcional: cree un enlace simbólico de `./bin/atbcmder` en `~/.local/bin/atbcmder` y copie `atbcmder.desktop` / `atbcmder.svg` a `~/.local/share/`.

5. **Verificar sumas de comprobación y actualizaciones**:
   - Verifique cualquier paquete descargado antes de instalarlo utilizando su archivo `.sha256` adjunto:
     ```bash
     sha256sum -c ATBCmder-<version>-linux-x86_64.tar.gz.sha256
     ```

   - **Actualizaciones**: Las compilaciones portátiles `.AppImage` y `.tar.gz` admiten **actualizaciones dentro de la aplicación** (**Ayuda → Buscar actualizaciones**, verificadas mediante SHA-256 y `.sig` Ed25519). Las instalaciones mediante `.deb`, `.rpm` y AUR son **solo de notificación** dentro de la aplicación y se actualizan limpiamente mediante `apt`, `dnf`, `zypper` o `makepkg`/AUR.

---

## 3. Guía de nomenclatura de paquetes de lanzamiento

Todos los paquetes descargables de lanzamiento para macOS y Linux siguen la convención unificada **`ATBCmder-<version>-<platform>-<arch>.<ext>`** (mientras que los metadatos internos de Debian/RPM siguen usando el nombre de paquete `atbcmder`, por lo que comandos como `sudo apt install atbcmder` y `sudo dnf install atbcmder` no cambian).

| Nombre de archivo en GitHub Releases | Plataforma | Arquitectura | Formato / Propósito |
|---|---|---|---|
| `ATBCmder-<ver>-macos-arm64.dmg` | macOS 12+ | Apple Silicon (`arm64`) | Instalador de imagen de disco independiente para macOS |
| `ATBCmder-<ver>-macos-x86_64.dmg` | macOS 12+ | Intel (`x86_64`) | Instalador de imagen de disco independiente para macOS |
| `ATBCmder-<ver>-macos-arm64.pkg` | macOS 13+ | Apple Silicon (`arm64`) | Paquete PKG firmado para Mac App Store (Apple Silicon) |
| `ATBCmder-<ver>-macos-universal.pkg` | macOS 12+ | Universal (`arm64` + `x86_64`) | Paquete PKG universal firmado para Mac App Store |
| `ATBCmder-<ver>-linux-x86_64.AppImage` | Linux | `x86_64` | AppImage portátil de archivo único |
| `ATBCmder-<ver>-linux-x86_64.tar.gz` | Linux | `x86_64` | Archivo portátil para extraer y ejecutar |
| `ATBCmder-<ver>-linux-arm64.tar.gz` | Linux | `arm64` / `aarch64` | Archivo portátil para extraer y ejecutar |
| `ATBCmder-<ver>-linux-x86_64.deb` | Debian / Ubuntu | `x86_64` (`amd64`) | Paquete nativo `.deb` (nombre de paquete: `atbcmder`) |
| `ATBCmder-<ver>-linux-arm64.deb` | Debian / Ubuntu | `arm64` (`aarch64`) | Paquete nativo `.deb` (nombre de paquete: `atbcmder`) |
| `ATBCmder-<ver>-linux-x86_64.rpm` | Fedora / RHEL / openSUSE | `x86_64` | Paquete nativo `.rpm` (nombre de paquete: `atbcmder`) |
| `ATBCmder-<ver>-linux-arm64.rpm` | Fedora / RHEL / openSUSE | `arm64` (`aarch64`) | Paquete nativo `.rpm` (nombre de paquete: `atbcmder`) |
| `PKGBUILD`, `.SRCINFO` | Arch Linux | `x86_64` | Receta de compilación AUR / `makepkg` (usa `linux-x86_64.tar.gz`) |
| `*.sha256`, `*.sig`, `checksums.txt`, `latest.json` | Todos | Todas | Sumas de comprobación de integridad, firmas Ed25519 y manifiesto del actualizador |
| `Packages`, `Packages.gz`, `Release`, `Release.gpg`, `InRelease`, `atbcmder.gpg`, `atbcmder.asc` | Linux (APT) | `amd64`, `arm64` | Metadatos de repositorio APT plano firmados con GPG (usados automáticamente por `apt`; los usuarios de descarga manual pueden ignorarlos) |

> [!NOTE]
> **Las versiones anteriores (`3.5.0` / `3.5.1` y previas)** usaban nombres de archivo heredados como `ATBCmder-3.5.0-arm64.dmg`, `ATBCmder-3.5.0-x86_64.AppImage`, `atbcmder_<ver>_amd64.deb` / `_arm64.deb` y `atbcmder-<ver>-1.x86_64.rpm` / `.aarch64.rpm`. El actualizador integrado de ATBCmder acepta tanto los nombres heredados como los unificados.
