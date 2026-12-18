# Capítulo 11: Descarga e instalación

¡Gracias por su interés en ATBCmder! ATBCmder está disponible de forma nativa para **macOS** (`arm64` Apple Silicon y `x86_64` Intel) y **Linux** (`x86_64` y `arm64` / `aarch64`). Elija la sección correspondiente a su sistema operativo a continuación.

---

## 1. macOS

> [!IMPORTANT]
> **Requisitos del sistema y arquitectura (desde v3.2.0)**  
>
> - **Edición de Mac App Store**: A partir de la **versión 3.2.0**, la versión de Mac App Store se publica exclusivamente para **Apple Silicon (`arm64`)** y requiere **macOS 13.0 (Ventura) o posterior** (incluidos macOS 14 Sonoma y macOS 15 Sequoia).  
> - **Instaladores DMG independientes**: Se distribuyen como paquetes nativos separados **`arm64` DMG** (Apple Silicon) y **`x86_64` DMG** (Intel), ambos compatibles con **macOS 12.0 (Monterey) o posterior**.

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

- **Actualizar**: `sudo apt update && sudo apt upgrade`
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

1. **Paquete local `.deb` de Debian / Ubuntu** (`amd64` o `arm64`):
   ```bash
   sudo apt update
   sudo apt install ./atbcmder_<version>_amd64.deb    # o _arm64.deb en ARM64
   ```
   Se instala en `/opt/atbcmder`, expone `atbcmder` en `/usr/bin/atbcmder` y registra el icono del lanzador de escritorio.

2. **Paquete local `.rpm` de Fedora / RHEL / openSUSE** (`x86_64` o `aarch64`):
   ```bash
   # Fedora / RHEL / Rocky / AlmaLinux
   sudo dnf install ./atbcmder-<version>-1.x86_64.rpm    # o .aarch64.rpm en ARM64

   # openSUSE (importe primero la clave GPG para verificar los RPM firmados)
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper install ./atbcmder-<version>-1.x86_64.rpm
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

Los instaladores multiplataforma y los archivos portátiles siguen la convención **`ATBCmder-<version>-<platform>-<arch>.<ext>`**, mientras que los paquetes nativos `.deb` y `.rpm` siguen la nomenclatura estándar de Debian (`<name>_<version>_<arch>.deb`) y RPM (`<name>-<version>-<rel>.<arch>.rpm`) para que los gestores de paquetes los reconozcan de forma nativa.

| Nombre de archivo en GitHub Releases | Plataforma | Arquitectura | Formato / Propósito |
|---|---|---|---|
| `ATBCmder-<ver>-macos-arm64.dmg` | macOS 12+ | Apple Silicon (`arm64`) | Instalador de imagen de disco independiente para macOS |
| `ATBCmder-<ver>-macos-x86_64.dmg` | macOS 12+ | Intel (`x86_64`) | Instalador de imagen de disco independiente para macOS |
| `ATBCmder-<ver>-macos-arm64.pkg` | macOS 13+ | Apple Silicon (`arm64`) | Paquete PKG firmado para Mac App Store (Apple Silicon) |
| `ATBCmder-<ver>-macos-universal.pkg` | macOS 12+ | Universal (`arm64` + `x86_64`) | Paquete PKG universal firmado para Mac App Store |
| `ATBCmder-<ver>-linux-x86_64.AppImage` | Linux | `x86_64` | AppImage portátil de archivo único |
| `ATBCmder-<ver>-linux-x86_64.tar.gz` | Linux | `x86_64` | Archivo portátil para extraer y ejecutar |
| `ATBCmder-<ver>-linux-arm64.tar.gz` | Linux | `arm64` / `aarch64` | Archivo portátil para extraer y ejecutar |
| `atbcmder_<ver>_amd64.deb` | Debian / Ubuntu | `x86_64` (`amd64`) | Paquete nativo `.deb` |
| `atbcmder_<ver>_arm64.deb` | Debian / Ubuntu | `arm64` (`aarch64`) | Paquete nativo `.deb` |
| `atbcmder-<ver>-1.x86_64.rpm` | Fedora / RHEL / openSUSE | `x86_64` | Paquete nativo `.rpm` |
| `atbcmder-<ver>-1.aarch64.rpm` | Fedora / RHEL / openSUSE | `arm64` (`aarch64`) | Paquete nativo `.rpm` |
| `PKGBUILD`, `.SRCINFO` | Arch Linux | `x86_64` | Receta de compilación AUR / `makepkg` (usa `linux-x86_64.tar.gz`) |
| `*.sha256`, `*.sig`, `checksums.txt`, `latest.json` | Todos | Todas | Sumas de comprobación de integridad, firmas Ed25519 y manifiesto del actualizador |
| `Packages`, `Packages.gz`, `Release`, `Release.gpg`, `InRelease`, `atbcmder.gpg`, `atbcmder.asc` | Linux (APT) | `amd64`, `arm64` | Metadatos de repositorio APT plano firmados con GPG (usados automáticamente por `apt`; los usuarios de descarga manual pueden ignorarlos) |

> [!NOTE]
> **Las versiones anteriores (`3.5.0` y previas)** omitían el token `-macos-` / `-linux-` en los nombres de archivo DMG/PKG de macOS y AppImage de Linux (por ejemplo `ATBCmder-3.5.0-arm64.dmg` y `ATBCmder-3.5.0-x86_64.AppImage`) y solo distribuían `tar.gz` en Linux `arm64`. El actualizador integrado de ATBCmder acepta tanto los nombres heredados como los estandarizados.

## Notas de la versión

### 3.3.0 (2026-12-13)

- Persistencia del zoom entre archivos en el visor de imágenes: El visor de imágenes F3 mantiene ahora el nivel de zoom y estado de vista al avanzar o retroceder entre imágenes hasta cerrar la ventana, agilizando la revisión en lote (Fixes #410, #412)
- Estabilidad FTP VFS, aislamiento de conexiones y compatibilidad sin REST: Serializado el acceso a la conexión FTP compartida y asignadas conexiones propias a las copias de archivos para evitar colisiones de comandos (Fixes #417); reconexión automática de paneles FTP cuando el servidor cierra una conexión inactiva (Fixes #415, #416); habilitada la copia en servidores FTP sin soporte de reanudación `REST` (Fixes #411, #414)
- Corrección de guardia scandir en sondeo de recuperación: Permitido que el worker de sondeo en segundo plano escanee directorios bajo la protección `scandir` del hilo GUI (Fixes #413)

### 3.2.0 (2026-12-06)

- Listado nativo `getattrlistbulk` en macOS y observación incremental con FSEvents: Listado de carpetas migrado a `getattrlistbulk` con ordenación por cadena única para acelerar drásticamente directorios grandes, normalizando además marcas de tiempo APFS `tv_nsec` negativas anteriores a 1970 (Fixes #409); observación migrada a `FSEvents` nativo con refresco incremental por entrada y detención de temporizadores obsoletos en vista plana/recarga (Fixes #403, #404)
- Instaladores DMG/PKG más ligeros, arranque veloz y liberación en reposo: Reducido el tamaño de DMG y App Store PKG al migrar WebDAV a `webdavclient3` y eliminar `google-genai` (Fixes #406), fijando `LSMinimumSystemVersion 13.0` para PKG arm64; arranque acelerado mediante carga diferida del worker de copia en flujo y caché de contraste (Fixes #407); liberación de memoria GPU de vídeo, páginas del asignador y ciclos de panel al cerrar el visor (Fixes #408), deteniendo `atbsys` cuando no hay UI de estado visible
- Reproducción de audio con F3 y minibarra, más mejoras en visor/editor: Pulsar `F3` en archivos de audio antepone y reproduce de inmediato manteniendo la minibarra en segundo plano; diferida la restauración de geometría del visor hasta construir la interfaz con protección `changeEvent`; reinicio de `QFileSystemWatcher` cuando `kqueue` retiene rutas obsoletas en macOS y restaurada la entrada Preferencias en el menú Configuración
- Robustecimiento VFS y pruebas basadas en propiedades: Mantenida la verificación `verify_ssl` en WebDAV y habilitado el montaje de archivos encadenados sobre SMB; añadidas pruebas basadas en propiedades para correcciones previas, descubriendo y resolviendo cinco fallos sutiles (Fixes #405)

### 3.1.0 (2026-12-02)

- Renovación en tres fases del visor F3 y editor F4: Completadas las fases 0–2 de modernización de visores universales y editor de texto, elevando notablemente la estabilidad, coherencia visual y completitud funcional (Epics #363, #370, #377, Fixes #385, #399, #402); corregido el copiado accidental de selecciones al portapapeles en el editor F4 (Fixes #360, #362)
- Soporte completo para archivos RAR/RAR5 y paridad total de comandos: Incorporada extracción, empaquetado, navegación VFS e inspección de RAR con compatibilidad `bsdtar` en macOS 12/13 (Epic #339, Fixes #344); eliminados todos los comandos provisionales en Mark/Sort, File/Panel, Window/Tools y Eject, lanzando el **Gestor de Scripts** y **Benchmark de Disco** (Epic #318, Fixes #347–#354), además de asignar `F9` / `Cmd+R` para actualizar (Fixes #338, #356)
- Optimización de memoria/CPU en ejecución y redimensionado fluido: Aplicadas optimizaciones integrales de memoria y CPU que reducen el consumo en reposo (Epic #387, Fixes #388–#398, #401); eliminada la lentitud al redimensionar la ventana principal (#386) y corregidos el bucle vertical en Propiedades y el recorte de rutas largas en diálogos de progreso
- Renovación visual nativa de macOS: icono minimalista e iconos Retina: Rediseño del icono de la aplicación y de la bandeja del sistema en un estilo minimalista de líneas limpias (Fixes #359, #361) y actualización a calidad Retina de los iconos clásicos 24x24 (#345); estandarización de márgenes con tokens de espaciado (#334, #335) y ajuste de roles de menú y conflictos de atajos en macOS (Epics #285, #297, Fixes #329, #332)
- Cimientos de ingeniería: catálogos de 31 idiomas revisados y puerta Pyright: Revisión y corrección de traducciones automáticas literales en los 31 idiomas (Epic #305, Fixes #336, #337); integrada puerta de verificación de tipos `pyright` y límites de tiempo en CI (Epic #311, #343); extraídos los workers de sincronización de `MainWindow` a `core/` y eliminadas capturas silenciosas de excepciones y fugas de señales (Epics #289, #314, #326, #331)

### 3.0.0 (2026-11-26)

- Desbordamiento adaptable en barras de herramientas y mejoras visuales: Implementado un controlador reutilizable de desbordamiento con menú desplegable en la ventana principal, encabezados de `FilePanel` y visores para agrupar botones automáticamente en ventanas estrechas (Fixes #274-#276, #278-#280); añadido menú contextual en cabeceras de columna para configurarlas directamente (Fixes #269, #283), flechas flotantes para navegación por gestos en trackpad (Fixes #267, #282) y `Cmd+Left/Right` para abrir la carpeta o archivo comprimido enfocado en el panel opuesto (Fixes #261, #270); perfeccionado el estilo de `QToolButton`, la alineación de formularios en la nube y la limpieza automática del filtro rápido al cambiar de directorio o actualizar (Fixes #254, #256, #268, #271)
- Rediseño del motor de cola de transferencia y «Añadir a la cola (F2)»: Robustecido el motor `TransferQueue` con ejecución fiable, cancelación inmediata, seguimiento de progreso e historial de tareas (Fixes #258, #263); rediseñado el diálogo de Operaciones en segundo plano con selección estable, acciones por tarea y barras de progreso en vivo (Fixes #259, #264); completado el flujo `F2` con indicador en la ventana principal, alertas de error y cierre seguro (Fixes #260, #266)
- Auditoría integral P0/P1/P2 de todo el código (Lotes 1–10): Completada una auditoría de seguridad, estabilidad y precisión en 10 lotes sobre operaciones de archivos, protocolos VFS, visores universales, editores, herramientas del sistema, temas y diálogos—incluyendo escape seguro en asociaciones, ocultación de secretos LLM XML, protección frente a puntos de unión raíz y archivos especiales FIFO, compatibilidad con `py7zr >= 1.0` en `SevenZipFileSystem`, ruptura de ciclos de señales `QProcess` en `AtbSysBridge` y eliminación de avisos de desconexión Qt
- Depuración del sistema de comandos y paridad i18n en 31 idiomas: Filtrados los comandos provisionales (stub) de los editores UI, unificada la respuesta informativa, conectados los alias de comandos (Fixes #265, #281) y ocultadas temporalmente las opciones no implementadas en preferencias de Lista Rápida de Directorios (Fixes #255, #284); sincronizado `atbcmder.pot` y completadas las traducciones, correcciones de marcadores y compilación `.mo` en los 31 idiomas
- Reorganización de pruebas en 13 dominios, puerta Ruff ampliada y documentación: Reestructurada la suite de pruebas en 13 paquetes de dominio (`tests/core`, `tests/vfs`, `tests/viewer`, etc.) para mejorar el aislamiento y mantenimiento (Refs #253, #262); activada puerta CI ampliada de `ruff` y sincronizadas las guías de usuario, atajos y notas de compilación 2.4–2.9

### 2.9.0 (2026-11-22)

- Tutorial interactivo actualizado y botón de acceso directo a ruta: Actualización del tutorial interactivo con las novedades v2.8+, incluyendo columnas personalizables, bloqueo de pestañas y búsqueda rápida Pinyin (Fixes #250); incorporado botón «Introducir ruta completa e ir» en la barra de ruta del panel para editar y navegar al instante (Fixes #247)
- Bloqueo de pestañas (`Cmd+K`), atajos en menú y ajuste de trackpad: Visualización de atajos de teclado en el menú contextual de pestañas en macOS e incorporación de `Cmd+K` para alternar el bloqueo de pestaña; mayor compatibilidad y ajuste fino de sensibilidad en los gestos de deslizamiento horizontal del trackpad de MacBook (Fixes #185)
- Estado del sistema seguro en Sandbox, detalle del limpiador y entrega a Terminal: Habilitada la monitorización segura Top Processes en Estado del Sistema y corregido el congelamiento de la lista de Aplicaciones en ejecución (Fixes #249); el limpiador del sistema muestra ahora tamaños reales y motivos exactos de los elementos conservados (Fixes #248); la integración con Terminal en macOS App Sandbox emplea apertura de directorio y transferencia segura mediante portapapeles

### 2.8.0 (2026-11-15)

- Visibilidad y orden personalizables de columnas en el panel de archivos: La configuración de «Vistas de archivos (File Views)» permite ahora mostrar, ocultar y reordenar columnas (Tamaño, Modificado, Atributos, Extensión, etc.) para adaptar la interfaz a cada flujo de trabajo y tamaño de pantalla (Fixes #237, #246)
- Protecciones exhaustivas en transferencias, borrados y archivos especiales: Los motores de transferencia respetan estrictamente las respuestas de «Renombrar» y las políticas de conflicto (Fixes #226, #236); las transferencias y borrados en VFS de red nunca siguen enlaces simbólicos hacia eliminaciones (Fixes #227, #238); la copia en flujo y sincronización informan sobre subárboles ilegibles y manejan FIFOs y archivos especiales sin bloqueos (Fixes #200, #228, #242); el borrado permanente de directorios ahora es cancelable y la papelera de Análisis de Disco pasa a segundo plano (Fixes #202, #221); la alternativa de papelera en macOS bloquea inyecciones AppleScript, protege destinos de enlaces y clasifica con precisión errores y elementos omitidos (Fixes #198, #199, #209, #210)
- Ciclo de vida de workers, interacción del panel e integridad al guardar: Corregidos los workers de búsqueda y cálculo de tamaño que no podían cancelarse y los cierres inesperados al reemplazar QThreads en ejecución (Fixes #231, #243); habilitado el renombrado en el sitio en vista plana y resultados de búsqueda evitando que las actualizaciones en segundo plano roben el foco de navegación (Fixes #230, #240); blindaje al guardar en el editor de texto y visor de diferencias para evitar corrupción de archivos (Fixes #232, #241); corrección al aplicar opciones desde comandos directos y al preparar ediciones de Pestañas Favoritas (Fixes #233, #244)
- Endurecimiento del sandbox Lua, verificación FTPS y optimización de rendimiento: Incorporación de tiempo límite real y aislamiento sandbox al motor de scripts Lua (Fixes #207, #225); verificación estricta de certificados FTPS y coincidencia exacta de credenciales guardadas en VFS (Fixes #229, #239); depuración de caché en disco de miniaturas, conteo diferido de filas SQLite y límite de tamaño en vista previa Markdown (Fixes #204, #222), junto con mejoras de desmontaje SMB, detección CSV, calidad JPEG y tiempo de espera de `textutil` (Fixes #234, #245)
- Auditoría manual profunda, control Lint en CI y sincronización documental: Completada la auditoría manual de los módulos centrales (Fixes #208, #235) y corregidos casos límite de precisión (Fixes #201, #203); integración de `ruff` en CI eliminando deuda técnica de lint (Fixes #205, #223); actualización de plantillas `atbcmder.pot`, revisión de traducciones al alemán (Fixes #206, #224) y sincronización completa de guías de usuario y atajos 2.5–2.7

### 2.7.0 (2026-11-09)

- Gestos de deslizamiento en trackpad de MacBook para el historial: Soporte nativo de deslizamiento horizontal con dos dedos en trackpads de MacBook para navegar «Atrás» y «Adelante» en el historial de directorios, con control inteligente de rebote y umbrales para una experiencia nativa fluida en macOS (Fixes #185, #195)
- Bloqueo de pestañas estilo Total Commander y apertura adyacente: Implementación integral de los modos «Bloquear esta pestaña» y «Bloqueada, pero se permite cambiar de directorio», identificados mediante un asterisco `*` en el título (Fixes #180, #189); las pestañas nuevas se abren ahora de forma contigua a la pestaña activa para agilizar el flujo de trabajo multitarea (Fixes #177, #191)
- Búsqueda Pinyin por límites de caracteres y modo exclusivo de filtrado: Importante mejora del motor Pinyin en búsqueda rápida, permitiendo coincidencias de iniciales y pinyin completo en cualquier frontera de carácter (Fixes #182, #194); incorporación de la opción «Mostrar solo archivos/directorios coincidentes» para alternar con soltura entre desplazamiento de cursor y lista filtrada (Fixes #178, #192)
- Expansión del menú Ver y atajo ergonómico para mostrar espacio ocupado: Adición de las acciones «Mostrar todos los archivos» (`Cmd+F10`) y «Mostrar archivos personalizados / extensiones» (`Cmd+F11`) en el menú Ver (Fixes #181, #193); actualización del atajo por defecto de «Calcular espacio ocupado» al ergonómico y libre de conflictos `Alt+Shift+Return` (Fixes #179, #196)
- Mayor seguridad en sandbox de App Store para unidades Cloud y terminal: Optimización de la detección y flujo de permisos Security-Scoped Bookmarks para OneDrive y almacenamiento en la nube bajo sandbox de App Store (Fixes #187, #188); prellenado seguro de comandos en la Terminal sin auto-ejecución para evitar ejecuciones accidentales (Fixes #183, #190); erradicación de ventanas duplicadas de Terminal, corrección de errores en sesiones zsh y restauración del icono de la aplicación en el Dock con `resource/AppIcon.icns` (Fixes #184, #186)

### 2.6.0 (2026-11-08)

- Iconos semánticos de tipos de archivo Lucide y caché singleton compartida: Incorporación de un nuevo y pulido sistema de iconos Lucide que abarca código fuente, documentos, multimedia, datos, configuraciones y archivos comprimidos (Fixes #166, #176); implementación de una caché singleton altamente eficiente que reduce de forma drástica el consumo de CPU y memoria durante desplazamientos rápidos y en carpetas con decenas de miles de elementos
- Modularización profunda del núcleo y modernización arquitectónica: Descomposición integral de módulos monolíticos: división de `fs_model.py` en `fs_entry`, `fs_loaders` y `fs_icons`, separación de `file_panel.py` en vista de tabla, pestañas y barra de pestañas, reestructuración de `main_window.py` en mixins modulares y partición del diálogo de sincronización de directorios (Refs #130, Fixes #165, #175); suprime importaciones circulares y eleva drásticamente la cobertura de pruebas
- Fortalecimiento exhaustivo de operaciones de archivos y prevención de pérdida de datos: Protección integral en `CopyMoveWorker`, `StreamCopyWorker`, `ProcessIOEngine`, `NetworkTransferWorker` y el proceso asistente de privilegios (`elevated_helper`) mediante sobreescritura atómica, movimiento seguro de enlaces simbólicos, comprobación de solapamiento de rutas y control de conflictos de carpetas (Fixes #109-#112, #122, #157, #159-#161, #170, #171); guardado atómico mediante archivo temporal en el editor de texto y validación de enlaces 7z/ZIP antes de descomprimir para evitar escapes de ruta y caídas por sobreescritura de carpetas (Fixes #164, #174)
- Interfaz completamente asíncrona y optimización de rendimiento en escenarios exigentes: Aceleración del arranque del sistema gracias a la carga diferida de dependencias pesadas (Fixes #107); traslado fuera del hilo principal de la ruta de navegación, expansión del árbol, montaje de VFS y generación de miniaturas, erradicando congelaciones de la interfaz (Fixes #124, #126, #127, #150, #151); cancelación inmediata del cálculo de tamaños (`DirSizeCalculator`) (Fixes #158, #168) e interrupción instantánea con la tecla Esc en colas de transferencia y ventanas de progreso (Fixes #163, #173)
- Fidelidad del modelo, conservación de selecciones y seguridad de red y credenciales: Preservación fiel del cursor y elementos seleccionados durante ordenación, filtrado rápido y vista plana gracias al anclaje por identidad de entidad (Fixes #113, #114, #128, #162, #172); blindaje del almacén de credenciales contra sobreescrituras en blanco, mitigación de DoS en PBKDF2 y XSS en respuestas OAuth (Fixes #119-#121, #148), comprobación estricta de claves públicas `known_hosts` en SFTP (Fixes #117, #138) y escape riguroso de comandos en asociaciones de archivos (Fixes #115, #136)

### 2.5.0 (2026-11-05)

- Modernización de la barra de herramientas del editor con iconos e información contextual: Renovación completa de la barra del editor de texto (F4), sustituyendo los botones de texto simple por iconos vectoriales refinados con tooltips explicativos (Fixes #105, #106); se muestran claramente las funciones y atajos de teclado (Guardar, Deshacer, Rehacer, Buscar, Reemplazar, Codificación), mejorando la estética y la agilidad de edición
- Visibilidad de atajos en la navegación de historial y menú contextual de pestañas: Incorporación explícita de los atajos `Alt+Left` y `Alt+Right` en los tooltips de los botones de historial «Atrás» y «Adelante» con traducción completa en 31 idiomas; indicación de atajos de teclado junto a las acciones del menú contextual de pestañas (Nueva pestaña, Cerrar pestaña, Cerrar otras pestañas, Duplicar pestaña) para facilitar la navegación ágil
- Protección en la finalización del intérprete Python y prevención de caídas al salir: Implementación de comprobaciones de seguridad durante el cierre del intérprete (`sys.is_finalizing()`) para evitar la limpieza de hilos QThread o desvinculación de filtros de eventos en la fase de desasignación; erradica por completo los bloqueos `SIGABRT` ocasionales al cerrar la aplicación
- Mayor robustez en la enumeración de procesos de limpieza privilegiada: Optimización del análisis de paquetes de aplicaciones para evitar que paquetes con permisos restringidos provoquen fallos globales o marquen aplicaciones inactivas como desconocidas; ampliación de tiempos de espera en la lectura de procesos y archivos plist para garantizar una limpieza segura en almacenamientos lentos o bajo carga

### 2.4.6 (2026-11-03)

- Adaptación profunda del estado del sistema y la limpieza a la sandbox de App Store: En entornos restringidos, el panel de estado activa automáticamente el modo dual para mostrar aplicaciones en ejecución mediante NSWorkspace con iconos y estado en primer plano (Fixes #102, #104); corrección de limitaciones de recorrido en cachés de navegadores y cálculo exacto de tamaños conocidos en la limpieza (Fixes #101, #103)
- Normalización de etiquetas de color de Finder y localización integral en 31 idiomas: Incorporación de funciones de normalización y traducción (`get_canonical_tag_name` y `localize_tag_name`) para limpiar sufijos de índice internos (`\n<id>`); compilación de traducciones estándar para los 7 colores de macOS (Rojo, Naranja, Amarillo, Verde, Azul, Violeta, Gris) en los 31 idiomas y visualización en tooltips de columnas
- Deselección masiva con Shift+Clic y optimización del diálogo de búsqueda: Soporte para Shift+Clic para deseleccionar rangos de archivos de forma ágil sin perder la selección previa (Fixes #96, #99); enfoque automático en el campo de nombre al abrir la búsqueda (Fixes #94, #98); corrección de cancelaciones accidentales de búsqueda al pulsar Enter (Fixes #95, #97); ajuste de espaciado en pestañas y unidades
- Modernización de flujos de trabajo CI/CD de compilación y pruebas: Actualización de los ejecutores de GitHub Actions en la nube para macOS a la versión `macos-latest`, garantizando compatibilidad con las herramientas más recientes y preservando la matriz de validación en x86_64

### 2.4.5 (2026-10-31)

- Cuadro de autenticación de red inteligente y retención de credenciales de sesión: Incorporación del cuadro de diálogo (`NetworkPasswordDialog`) con alternancia de visibilidad de contraseña y opción de guardado en el Llavero del sistema; implementación de un comprobador de credenciales (`resolve_or_prompt_network_credentials`) que solicita contraseñas al navegar a conexiones SFTP, FTP, SMB o WebDAV no recordadas y permite revertir la navegación con seguridad; corrección de la pérdida de contraseñas temporales al guardar en el gestor de conexiones, reteniéndolas en memoria (`VFSSessionCache`) durante la sesión actual
- Ordenación por columnas al hacer clic en el panel de red VFS y sincronización bidireccional: Implementación completa del método `sort()` en `VfsTableModel`, coincidiendo con las columnas del panel local (Nombre, Extensión, Tamaño, Fecha de modificación, Atributos) y manteniendo las carpetas siempre en la parte superior; activación del clic en encabezados mediante `DividerHeaderView` (`sectionsClickable`) y sincronización en tiempo real de las flechas indicadoras con el menú principal y los atajos
- Auditoría integral de conexiones de red, manejo de errores y ajustes avanzados: Eliminación total de la recursión mutua entre `VFSSessionCache.disconnect` y `VFSManager.remove_from_cache` al desconectar; mejora de la subida continua por WebDAV con cabecera `Content-Length` explícita, cierre seguro de respuestas y eliminación de archivos parciales ante cancelaciones; refuerzo de las comprobaciones de estado y contextos de error en las tareas de descarga, subida, eliminación y montaje de Samba; estandarización de opciones avanzadas (validación SSL/TLS, modo pasivo PASV) en los 31 idiomas admitidos

### 2.4.4 (2026-10-31)

- Protección del ciclo de vida de hilos QThread y prevención de caídas por GC: Implementación de un mecanismo global de seguridad para `QThread` basado en la resurrección de objetos (PEP 442), eliminando por completo los bloqueos fatales `SIGABRT` («QThread: Destroyed while thread is still running») cuando el recolector de basura (GC) destruía hilos activos prematuramente; mejora de las rutinas de cierre en `FileSystemModel` con `safe_qthread_cleanup`
- Atajos globales sin permisos mediante Carbon y normalización de la tecla Option: Migración de los atajos globales en macOS a la API nativa de Carbon `RegisterEventHotKey`, permitiendo su activación inmediata sin necesidad de otorgar permisos de accesibilidad en los Ajustes del Sistema; resolución total de conflictos entre la tecla Option (⌥) y las teclas muertas o caracteres acentuados, con detección de conflictos en preferencias
- Corrección de iconos en alta resolución en el Dock de macOS: Solucionado el problema por el cual el icono de la aplicación aparecía borroso en el Dock de macOS debido al submuestreo de Qt; inyección nativa de iconos de alta fidelidad mediante la interfaz AppKit `NSApplication.setApplicationIconImage_`
- Restauración de compatibilidad con macOS 12 (Monterey) y ajuste de dependencias: Ajuste preciso en los requisitos de PySide6 para restablecer y garantizar la compatibilidad con macOS 12 (Monterey), asegurando un rendimiento estable tanto en sistemas recientes como anteriores

### 2.4.3 (2026-10-30)

- Herramienta avanzada de búsqueda de archivos y carpetas modificados recientemente: Nueva herramienta del sistema «Cambios recientes» impulsada por comandos puente nativos; admite filtros de tiempo (1 hora, 24 horas, 7 días, 30 días) y de tamaño mínimo (>1 MB, >10 MB, >100 MB, >1 GB); aprovecha los metadatos de Spotlight de macOS para acelerar la búsqueda; incluye filtrado instantáneo, apertura en Finder o panel con doble clic y envío masivo a la Papelera
- Renombrado automático seguro al pegar y mayor fiabilidad en almacenamiento en la nube: Añade automáticamente un sufijo numérico (ej. `nombre (1).ext`) ante colisiones de nombres al pegar archivos o carpetas, evitando sobreescrituras accidentales (Fixes #92); restaurada la detección de Google Drive en sistemas de archivos virtuales (Fixes #87, #91); empaquetado completo de dependencias de Dropbox en las compilaciones de macOS (Fixes #90)
- Auditoría integral de los 31 idiomas y estandarización de terminología: Revisión minuciosa de los catálogos PO en los 31 idiomas admitidos, solucionando errores de escape en saltos de línea y corrigiendo traducciones automáticas (Fixes #88, #93); unificación de términos profesionales de gestión de archivos y recompilación de diccionarios binarios `.mo`
- Refinamiento de la experiencia nativa en macOS y estética visual: Orden de botones en cuadros de diálogo de confirmación alineado con las directrices de macOS («Sí/Aceptar» antes de «No/Cancelar»); eliminación de líneas divisorias superfluas en las pestañas para un diseño más limpio; corrección de la borrosidad del icono en el Dock de macOS causada por el submuestreo de Qt y mayor contraste en los divisores de cabecera

### 2.4.2 (2026-10-26)

- Renovación del limpiador del sistema y limpieza selectiva por aplicación: Nuevos modos de agrupación (por aplicación o por categoría) para inspeccionar y eliminar cachés y registros por aplicación (Fixes #85); cálculo preciso del espacio excluyendo elementos desconocidos, comprobación previa de permisos e indicadores visuales de estado (Limpiado 0 B, mensajes de error en tooltips); botones «Mostrar en Finder» y «Abrir en el panel» con soporte para doble clic; dimensiones unificadas con el analizador de espacio en disco
- Puente privilegiado atbsys y seguridad en métricas de almacenamiento: Sincronización de las verificaciones de seguridad de Mole para los planes de limpieza y desinstalación (Fixes #80); garantiza el cumplimiento estricto del plan confirmado, protege datos personales/compartidos y almacena planes en ubicaciones con permisos de escritura en la sandbox de la App Store; mejoras en el cálculo de enlaces físicos, clones APFS, muestreo de CPU y tiempos de espera
- Flujo de empaquetado para macOS y validación multiarquitectura reforzados: Alineación de versiones y metadatos de compilación en todos los módulos; selección fija de cadenas de herramientas Go y Qt compatibles con macOS 12+; corrección de la verificación de cortes Mach-O en equipos x86_64 con el parámetro `-arch all`; protección contra bytes de relleno en el análisis de firmas y cancelación rigurosa del empaquetado ante fallos
- Interacción de paneles, iconos contextuales y refinamiento de traducciones: Corrección del molesto salto del foco y del desplazamiento hacia arriba al eliminar archivos o actualizar la lista (Fixes #81, #82), desplazando suavemente el foco a la fila adyacente y conservando la posición de la barra; incorporación de iconos vectoriales claros para todas las opciones del menú contextual (Fixes #83, #84); optimización de la barra de estado del visor CSV y revisión de terminología en los 31 idiomas

### 2.4.1 (2026-10-24)

- Renovación de la interacción de encabezados y divisores de columna al estilo Finder: Incorporación del componente `DividerHeaderView` para los encabezados de lista de archivos, trazando sutiles divisores verticales semitransparentes centrados entre columnas para una separación limpia sin bordes pesados; rediseño de `HeaderResizeCursorController` con una zona de tolerancia de 8 px y separación nítida entre la ordenación por clic y el redimensionamiento, eliminando parpadeos del cursor y conflictos de gestos
- Optimización de rendimiento y prevención de bloqueos al cancelar en Preferencias: Optimización de la lógica de cierre del diálogo de opciones, revirtiendo el tema global únicamente si se modificó realmente durante la vista previa; evita el recálculo masivo de hojas de estilo y el repintado innecesario de todos los controles de la interfaz al descartar la configuración sin cambios de tema
- Actualización de iconos de alta resolución y corrección del empaquetado en macOS: Actualización de los recursos gráficos del logotipo oficial a mayor nitidez; corrección de un error en los scripts de compilación de DMG / PKG y Nuitka donde `AppIcon.icns` se eliminaba por error durante la limpieza; soporte de detección adaptativa desde `.app/Contents/Resources/` para garantizar la correcta visualización del icono en el Dock y Finder

### 2.4.0 (2026-10-23)

- Renovación de pestañas en diseño de cápsulas tipo tarjeta nativo de macOS: Rediseño completo de las barras de pestañas en cápsulas redondeadas independientes con fondo acanalado y divisores finos, corrigiendo bordes irregulares y cortes; jerarquía visual definida entre panel activo (cápsula azul) e inactivo (gris neutro); incorporación de iconos vectoriales para pestañas bloqueadas, inicio, raíz y búsquedas; altura estandarizada de 28px alineada al píxel con los selectores de unidades (Fixes #78, #79)
- Detección inteligente de codificación en el visor y editor: Nuevo motor de reconocimiento (`encoding_utils`) que integra comprobación de BOM, análisis de chardet y heurísticas de páginas de códigos; erradicación total de caracteres corruptos al abrir documentos en GBK, GB18030, Big5, Shift-JIS y EUC-KR en el visor universal (F3) y el editor (F4)
- Aligeramiento de arquitectura y drástica reducción de tamaño del instalador: Supresión completa de la dependencia pesada `opencv-python-headless` (ahorro superior a 70 MB), migrando el procesamiento de imágenes y la eliminación de marcas de agua a Pillow y CoreImage nativo de Apple; eliminación de bibliotecas accesorias (libtesseract, libx265), reduciendo significativamente el tamaño del DMG/PKG y el consumo de memoria
- Auditoría de seguridad y refuerzo integral del sistema: Se eliminó el riesgo de truncado de archivos al copiar sobre el mismo destino físico; protección estricta de enlaces simbólicos, avisos de solo lectura y sincronización de reemplazo con caracteres multiocteto y Emoji en el editor; mejoras en el escape de rutas con `cd`, resolución de conflictos en renombrado múltiple, cancelación inmediata de sumas de comprobación, extracción 7z más robusta y corrección de caídas por alineación de escaneo de imágenes

### 2.3.9 (2026-10-22)

- Perfeccionamiento del tema predeterminado y modernización visual: Incorporación de tokens semánticos de diseño y pautas de contraste con adaptación fluida a los modos claro y oscuro; restauración de iconos coloridos, estilo clásico azul y armonización visual entre elementos activos, marcados y con resaltado translúcido al pasar el ratón; barra de herramientas completa con desbordamiento nativo y preservación de barras personalizadas; selector de unidades ligeramente ampliado con barras de capacidad verdes; barra de comandos semánticos oculta por defecto, ventanas de marcadores contenidas en los paneles y distintivos de atajos unificados
- Detección inteligente de codificación en archivos y copia en paneles ZIP: Erradicación definitiva de nombres ilegibles en archivos comprimidos con codificaciones distintas de UTF-8 (GBK, GB18030, CP936, etc.) al empaquetar o descomprimir (Fixes #74); detección automática de juegos de caracteres al explorar y extraer archivos ZIP; compatibilidad completa para copiar elementos seleccionados desde paneles virtuales ZIP
- Límite de anchura máxima en sincronización de directorios y estabilidad: Se definió un ancho máximo en el diálogo de sincronización para evitar que la tabla se expanda horizontalmente sin límite en comparaciones masivas (Fixes #76); consolidación del algoritmo de comparación y robustez en plataformas ARM64 y x86_64
- Mayor accesibilidad (a11y) y acceso al terminal en el menú contextual: Asignación de nombres accesibles a todas las acciones de la barra de herramientas y soporte de navegación por teclado; nueva acción «Abrir terminal del sistema» en el menú contextual para iniciar sesiones en el directorio activo; catálogos de 31 idiomas actualizados para los nuevos controles y estados de capacidad

### 2.3.8 (2026-10-20)

- Renovación de la interacción del panel de archivos y jerarquía visual: Rediseño del delegado de renderizado con resaltado translúcido y bordes redondeados para diferenciar con total claridad el desplazamiento del ratón (Hover) de la selección activa de archivos (Fixes #72); supresión del retardo al hacer clic derecho preservando la selección actual (Fixes #60); incorporación de las acciones «Nuevo archivo» (Shift+F4) y «Nueva carpeta» (F7) directamente en el menú contextual con localización completa en 31 idiomas (Fixes #61, #70); restablecimiento automático de selecciones al cambiar de ruta para evitar operaciones involuntarias entre carpetas (Fixes #67)
- Ejecución en el terminal desde la línea de comandos y navegación ágil: Al pulsar Intro sobre un comando en la línea inferior se inicia automáticamente el terminal del sistema (Terminal.app / iTerm2) ejecutándolo en el directorio actual (Fixes #63); la introducción de rutas o del comando `cd` navega fluidamente con escape seguro de espacios y caracteres especiales
- Gestión integral del ciclo de vida de memoria y búferes circulares de telemetría: Aplicación estricta de `WA_DeleteOnClose` y destrucción explícita en el visor universal (F3), editor (F4) y todos los diálogos modales para erradicar fugas de memoria tras usos continuados; uso de `WeakMethod` en notificaciones de i18n, ruptura de referencias cíclicas en DiskTreeNode e introducción de caché LRU para QIcon; implementación de búferes circulares de 120 muestras y reutilización de widgets en el panel de estado del sistema para eliminar fluctuaciones de memoria
- Corrección de guardado en la barra de herramientas y sincronización en sandbox: Solución a un error que provocaba la sobreescritura y pérdida de nuevos botones al configurar la barra de herramientas intermedia (Fixes #62); sincronización de los avisos de acceso total al disco (FDA) en la barra de estado con el menú de configuración

### 2.3.7 (2026-10-16)

- Integridad de ejecución en macOS y refuerzo del cierre de la aplicación: Se añadieron las importaciones faltantes de `os`, `sys` y `traceback` en los módulos de plataforma y registro, erradicando fallos por `NameError` en modo autónomo; optimización de `MainWindow.closeEvent` eliminando desconexiones redundantes de señales para asegurar una terminación limpia sin errores de segmentación `SIGSEGV`
- Simplificación del asistente de acceso total al disco (FDA) y alternativa defensiva: Se oculta automáticamente el botón de preferencias cuando la función nativa de arrastrar para conceder permisos está disponible, actualizando el estado a «Acceso total al disco concedido ✓» al activarse; incorporación de un mecanismo de respaldo que reactiva el botón si la ventana nativa de Cocoa no se muestra, garantizando la concesión fluida de permisos en cualquier situación

### 2.3.6 (2026-10-16)

- Fijación del compilador Nuitka y erradicación de fallos en Apple Silicon (ARM64): Bloqueo de Nuitka en la versión estable 4.2.2 en todos los flujos de CI, subsanando una corrupción crítica de memoria (`SIGSEGV / EXC_BAD_ACCESS`) introducida por Nuitka 4.3 en PySide6/Shiboken; incorporación de aserciones de integridad en `smoke_test.py` para señales/slots de Qt y la lista libre del compilador; sincronización estricta de los scripts de empaquetado con los pipelines de CI
- Blindaje del ciclo de vida de ventanas y bandeja del sistema en macOS 15 Sequoia: Rediseño de la restauración de ventana, activación (`activate_app`) y visibilidad en el Dock para impedir que WindowServer despache eventos `FocusWindowEvent` erróneos en entornos headless o de pruebas; aislamiento y detención segura de los hilos del detector de atajos globales pynput evitando fugas de ganchos `CGEventTap`; limpieza del portapapeles al salir para erradicar fallos en el destructor de `QMimeData`
- Mayor estabilidad en la batería de pruebas y optimización de CI: Supresión de fallos de segmentación intermitentes al finalizar pruebas de pytest para la bandeja y ventana principal; agilización de los flujos de CI omitiendo la compilación completa cuando solo se modifican archivos de documentación

### 2.3.5 (2026-10-15)

- Integración nativa de almacenamiento en la nube Google Drive y Dropbox con OAuth 2.0: Soporte completo para los sistemas de archivos virtuales Google Drive (`gdrive://`) y Dropbox (`dropbox://`); incorporación de perfiles de nube en el Administrador de conexiones con credenciales personalizadas Client ID / Client Secret y autenticación ágil OAuth 2.0 en el navegador; optimización de rutas rápidas para transferencias en streaming, caché de cuota de disco y carga diferida con guardado automático de conexiones
- Gestión de seguridad centralizada en el llavero y exportación/importación cifrada de credenciales: Reorganización del espacio de nombres del llavero de macOS para suprimir solicitudes redundantes al inicio y consolidar la persistencia de licencias y claves; nueva función de importación y exportación de credenciales cifradas con contraseña para migraciones seguras entre equipos, localizada en 31 idiomas
- Refuerzo de estabilidad en Nuitka y mejoras en la compresión Zip en streaming: Corrección de fallos esporádicos al iniciar binarios generados con Nuitka y ampliación de las pruebas de humo automatizadas en CI; optimización del motor de streaming Zip del archivador y prevención del vaciado de paneles durante la invalidación de caché de nube
- Solución de condiciones de carrera en el ordenamiento y guía detallada de configuración en la nube: Corrección de problemas de concurrencia en las pruebas de ordenamiento natural y de carpetas (Fixes #58); ampliación del capítulo 6 del manual de usuario con tutoriales paso a paso para configurar las API de Google Drive y Dropbox y recomendaciones de seguridad

### 2.3.4 (2026-10-13)

- Renovación del asistente de permisos de sandbox y flujo de autorización unificado: Se restauró e integró la autorización del directorio de inicio (`~`) y de las unidades externas (`/Volumes`) en un flujo de trabajo simplificado con un solo botón («Conceder permisos»); nuevo mecanismo de promoción inteligente de rutas que eleva automáticamente las solicitudes de subcarpetas a la raíz del usuario o del volumen y persiste los marcadores con ámbito de seguridad, eliminando por completo los avisos reiterados de permisos en el sandbox de macOS
- Traducción nativa de botones de diálogo estándar y refuerzo multilingüe en 31 idiomas: Implementación del traductor `_GettextQtTranslator` para interceptar y traducir dinámicamente mediante gettext los botones estándar de Qt (Sí, No, Aceptar, Cancelar, Guardar, Descartar, Aplicar, Cerrar, Abrir, Restablecer), eliminando los aceleradores de teclado (`&`); incorporación de recarga dinámica de idioma (`retranslate_ui`) en las páginas de preferencias (barra de herramientas, atajos, pestañas favoritas, actualización automática), el administrador de conexiones y el visor de colas; actualización y compilación de los catálogos `.po`/`.mo` para los 31 idiomas con pruebas automatizadas

### 2.3.3 (2026-10-10)

- Renovación del compresor, archivado independiente y progreso en streaming: Opción «Crear un archivo comprimido independiente para cada elemento seleccionado» para empaquetar por lotes; seguimiento fluido del progreso en streaming para archivos grandes (≥1 MB) en Zip, Tar y 7z; resolución de colisiones segura para subprocesos (Sobrescribir, Omitir, Autorrenombrar, Cancelar), tolerancia a fallos y gestión fiable de enlaces simbólicos, con traducción en 31 idiomas
- Restauración desde la bandeja del sistema y atajo global de macOS blindado: Restauración exacta de posición, tamaño y estado maximizado de la ventana al reactivarse desde la bandeja; el menú contextual no activa indebidamente la ventana principal; optimización del atajo global de apertura/ocultación en macOS con normalización de la tecla Option y caché en el hilo principal para erradicar aserciones en macOS Sequoia; opción dinámica de minimizar a la bandeja en Preferencias
- Selector de unidades y ventanas de información de volumen mejoradas: Muestra etiquetas de volumen nativas e iconos de disco de hardware en la barra de unidades; cuadros emergentes detallados con punto de montaje, sistema de archivos, espacio libre y capacidad total
- Integridad de compilación con Nuitka y pruebas de humo automatizadas: Inclusión de `--include-package=atbcmder` en todos los scripts de compilación para suprimir errores `ModuleNotFoundError` con diálogos de carga diferida; nuevo modo `--smoke-test` headless integrado en la generación de DMG, PKG de App Store e integración continua para garantizar paquetes infalibles
- Estreno de la página web oficial multilingüe: Publicación del portal web oficial con enrutamiento inteligente de idiomas (español, inglés, chino, japonés, coreano) para mostrar la potencia del gestor de doble panel y la experiencia nativa en macOS

### 2.3.2 (2026-10-07)

- Optimización avanzada de memoria en tiempo de ejecución de PySide6 y compactación de memoria en macOS: Implementación de carga diferida mediante proxys (`_make_lazy_dialog`) y exportaciones PEP 562 para reducir drásticamente el consumo de memoria residente; encapsulación de llamadas a Cocoa/PyObjC en `objc.autorelease_pool()` para erradicar la fuga gradual de memoria durante el sondeo de etiquetas de Finder; integración del mecanismo nativo Darwin `malloc_zone_pressure_relief` para compactar el montón y devolver memoria al sistema en reposo o al cerrar ventanas; limitación de hilos del generador de miniaturas a 4 y optimización de caché de iconos
- Restauración del cursor parpadeante y foco automático en el visor F3 y editor F4: Corrección de la pérdida de foco al abrir el visor y editor, situando automáticamente el foco en el búfer de texto para permitir la edición o navegación inmediata con el teclado; recuperación del cursor parpadeante de 1px visible, desacoplamiento de las opciones de cursor entre visor y editor, y atajo F6 (`cm_ShowCaret`) para alternar la visibilidad del cursor en el visor universal
- Refuerzo del ciclo de vida de recursos y actualización de documentación: Incorporación del atributo `WA_DeleteOnClose` en el visor universal para garantizar la destrucción total del componente al cerrarse; actualización del manual de usuario y capturas ilustrativas

### 2.3.1 (2026-10-06)

- Optimización de la guía de permisos de sandbox y reposicionamiento inteligente de ventana: Al solicitar acceso total al disco (FDA) y abrir Ajustes del Sistema, el diálogo se redimensiona y se desplaza automáticamente hacia la izquierda de la pantalla, situándose en paralelo con la ventana de macOS sin solapamientos
- Guía paso a paso clara y recordatorio de reinicio: Mensajes rediseñados con instrucciones numeradas del 1 al 4 (localizar o añadir ATBCmder, activar el interruptor, cerrar y reiniciar la aplicación) recordando con claridad que los permisos surten efecto tras el reinicio
- Sincronización del glosario y catálogos de traducción en 31 idiomas: Actualización exhaustiva del glosario de términos y recompilación de los catálogos `.po` y `.mo` para los 31 idiomas admitidos, ofreciendo una experiencia de bienvenida impecable en todo el mundo

### 2.3.0 (2026-10-05)

- Etiquetas de color nativas de macOS Finder y sincronización en vivo: Profunda integración con las API macOS Foundation (`NSURLTagNamesKey`) y `NSWorkspace` para mostrar etiquetas de puntos de color nativas de Finder en las listas de archivos; soporte para ordenación según la secuencia de colores de Finder, sondeo del viewport cada 2 segundos para sincronización en tiempo real, visibilidad de columna configurable en Preferencias y localización completa de los nombres de colores
- Renovación exhaustiva de la sincronización de directorios (`cm_SyncDirs`): Rediseño integral del panel de sincronización para eliminar bloqueos de la interfaz y nuevo diálogo dedicado a errores (`SyncErrorsDialog`); añade intercambio de directorios, eliminación bidireccional (`OP_DELETE_BOTH`), sintaxis de exclusión mediante barra vertical `|`, estadísticas de selección en vivo, exportación a CSV, submenús de selección, «Mostrar en Finder» y persistencia de dimensiones y anchos de columna
- Tarjetas de información interactivas con efecto cristal esmerilado Apple HIG: Arquitectura centralizada de tooltips con diseño de cristal translúcido al 80 % adaptado a los modos claro y oscuro de macOS; cobertura unificada en barra principal, divisor, barra de navegación, teclas de función Fx y diálogos con distintivos de atajos nativos de macOS suprimiendo ventanas emergentes redundantes
- Total conformidad con atajos nativos de macOS y eliminación de conflictos: Símbolos y descripciones de atajos adaptados fielmente a los estándares de macOS con estricta sincronización entre menús y barras de herramientas; resolución de conflictos históricos 1 a 1 y deduplicación automática en opciones, registro de comandos y almacenamiento XML
- Cobertura de traducción del 100 % en 31 idiomas y ampliación de demostraciones: Se alcanzó el 100 % de cobertura lingüística y revisión exacta de formas plurales en los 31 idiomas; el visor universal de archivos (F3) incorpora el botón «Abrir en modo texto» y se despliega el nombre completo al pasar el ratón sobre archivos truncados; ampliación de scripts de demostración con filtro rápido, multirrenombrado, VFS de archivos comprimidos, sincronización y vista de árbol

### 2.2.0 (2026-10-03)

- Ergonomía en la barra de herramientas principal y degradados Apple HIG: Iconos ampliados a 38px y altura de barra optimizada a 42px para evitar deformaciones y facilitar el clic en pantallas Retina; nuevos iconos con degradados de color Apple HIG y mayor contraste; escala equilibrada entre la barra principal y central
- Conexión total de preferencias y corrección del editor de código: Conexión exhaustiva de configuraciones previas (zoom de fuentes, opciones por defecto del compresor, sangría automática, ancho de línea del visor); corrección permanente del tamaño de tabulación (`tab_size`) y sangría en `CodeEditorWidget`
- Gestión de memoria y optimización avanzada del rendimiento: Renovación de la memoria caché de iconos y metadatos con inicialización diferida de componentes pesados; ciclo de vida reforzado con referencias débiles para erradicar fugas de memoria en sesiones prolongadas
- Prevención de bloqueos en diálogos y estabilidad de foco en árbol: Se corrigieron bloqueos intermitentes al cerrar `ArchiveDialog` y `SplitLinkDialog`; se mantiene de forma continua el foco del teclado en la pestaña activa al cambiar o navegar en el modo de árbol (Tree View)
- Optimización de empaquetado Nuitka y prevención de errores de inicio: Mejora sustancial en los scripts de empaquetado DMG, reduciendo el consumo de memoria durante la compilación y el peso final de la app; corrección de parámetros para asegurar un arranque infalible

### 2.1.0 (2026-10-02)

- Rediseño Apple HIG de la barra de unidades y pestañas: Renovación completa de la barra de unidades y botones de navegación con controles sin bordes al estilo Apple; la barra de ruta y pestañas se actualizaron con superficies tonales Apple HIG, logrando una estética nativa y pulida en macOS
- Steppers modernos HIG, notas en cápsula y paginación: Los campos numéricos (QSpinBox / QDoubleSpinBox) adoptan selectores paso a paso integrados de macOS HIG; se incorporaron notas flotantes en cápsula translúcida posicionadas bajo los iconos; adaptación de iconos y paginación a estándares HIG
- Barra de herramientas vertical y mejoras en miniaturas: Se agregó un icono exclusivo para «Igualar destino a origen (`cm_TargetEqualSource`)» en la barra central; se corrigió el orden de superposición de las marcas de selección en miniaturas; se solucionó el desbordamiento de botones de zoom en el visor de imágenes
- Revisión integral y armonización terminológica en los 31 idiomas: Auditoría minuciosa de textos, menús y cuadros de diálogo en todos los 31 idiomas admitidos, corrigiendo inconsistencias para una experiencia plenamente nativa
- Optimización de herramientas de desarrollo e infraestructura CI/CD: Estandarización de flujos de traducción (`atb-python-i18n`), perfeccionamiento de la resolución de credenciales auxiliares y fortalecimiento del aislamiento de pruebas en la integración continua

### 2.0.0 (2026-09-28)

- 🎉 Hito arquitectónico mayor de ATBCmder 2.0: Marca la madurez definitiva de la moderna arquitectura del administrador de archivos de doble panel, fusionando el legendario flujo de trabajo por teclado de Double Commander con el rendimiento y diseño nativo de macOS
- Localización global completa en los 31 idiomas: Traducción nativa exhaustiva del proceso de permisos y del panel flotante Drag-to-Grant en todos los 31 idiomas admitidos; recompilación de catálogos binarios .mo e incorporación de pruebas de regresión multilingües
- Concesión revolucionaria de acceso total al disco «Drag-to-Grant»: Panel Cocoa NonactivatingPanel que permite arrastrar el icono directamente a Ajustes del Sistema sin alterar el foco; el asistente se acopla junto a los ajustes ofreciendo «Salir y volver a abrir», sin temporizadores forzados
- Perfeccionamiento del flujo de doble panel e interacción: El doble clic en el divisor o barra central iguala al instante los paneles a un ratio equilibrado de 50:50; la barra de herramientas principal integra la cápsula de monitorización del sistema con cierre rápido y menú contextual
- Editor de texto moderno y potente suite del sistema ATBSys: El editor integrado incorpora compatibilidad total con teclas Inicio/Fin en macOS y Smart Home; integración fluida con el demonio Go `atbsys` para limpieza de datos en 64 bits y desinstalación profunda de aplicaciones

### 1.9.9 (2026-09-27)

- Concesión de acceso total al disco mediante arrastrar y soltar (Drag-to-Grant): Innovador panel flotante basado en Cocoa NonactivatingPanel que permite arrastrar el icono directamente a Ajustes del Sistema sin perder el foco; el diálogo de guía se alinea automáticamente junto a Ajustes del Sistema y ofrece «Salir y volver a abrir» tras conceder el permiso, eliminando los reinicios forzados por temporizador
- Nivelación rápida 5:5 de paneles dobles y mejoras en la barra central: Un doble clic en la barra intermedia o en el divisor restablece al instante los paneles en una proporción exacta de 50:50 con información sobre herramientas localizada; se eliminaron fugas de suscripciones de idioma y bloqueos del cursor del ratón
- Ergonomía del teclado en el editor (Home/End e inicio inteligente): El editor integrado ahora admite plenamente las teclas Inicio y Fin en macOS con función «Smart Home» (alterna entre el primer carácter sin espacios y el inicio absoluto de la línea)
- Control de la cápsula de estado del sistema y menú contextual: La cápsula de estado del sistema está visible por defecto en la barra de herramientas principal con un botón de cierre rápido (×); se añadió un menú contextual de clic derecho para alternar fácilmente los componentes de la barra
- Paridad de ordenación mixta de carpetas y renderizado de fuentes optimizado: El modo de ordenación mixta (`sort_folder_mode = mixed`) intercala de forma continua archivos y carpetas en todas las columnas; se eliminaron pseudo-fuentes para reducir la carga de CoreText y se perfeccionó la interacción del tutorial

### 1.9.8 (2026-09-24)

- Precisión de 64 bits (>2 GB) en herramientas del sistema y mejoras del desinstalador: Se corrigió el desbordamiento de señales de enteros de 32 bits y la pérdida de precisión de 64 bits al informar tamaños de limpieza superiores a 2 GB; se añadió la visualización y ordenación por fecha de instalación en el desinstalador de aplicaciones
- Cumplimiento del sandbox de Mac App Store y propagación del directorio personal real: Transmisión del directorio de inicio real del usuario (`real_home`) al puente `atbsys` para una detección precisa de archivos residuales bajo App Sandbox; refuerzo de la elevación de permisos, ejecución de terminal y scripts conforme a las directrices de revisión de App Store
- Controles de diseño en preferencias y correcciones en favoritos de directorios (Hotlist): Se añadieron controles de visibilidad de diseño en Preferencias generales y se desactivó por defecto la cápsula de estado del sistema en la barra de herramientas principal para una interfaz más limpia; se corrigieron los menús desplegables vacíos y la retraducción dinámica en las opciones de Hotlist
- Unificación terminológica y selector de idioma mejorado: Se estandarizó la traducción al chino de «Directory Hotlist» como «路径收藏夹» y se mejoró el selector de idioma en Preferencias mostrando tanto el nombre nativo como el nombre traducido
- Preservación de ACL del llavero de macOS y fiabilidad de copia por flujo: Se conservaron las listas de control de acceso (ACL) existentes en el Llavero de macOS y se eliminaron las escrituras redundantes al iniciar para evitar solicitudes repetidas de autorización; se garantizó la emisión determinista de `operation_completed` antes de finalizar el hilo en `StreamCopyWorker`

### 1.9.7 (2026-09-23)

- Aplicación inmediata de preferencias en tiempo de ejecución (Hot Reload): Todas las configuraciones en 7 páginas principales (Operaciones de archivos, Editor, Visor, Búsqueda rápida y filtro, Pestañas, Iconos y Ordenación) ahora surten efecto al instante sin reiniciar la aplicación; se agregó el modo de ordenación de carpetas (Carpetas primero, Archivos primero, Mezclado)
- Seguridad y paridad en la sincronización de directorios: Auditoría integral de la sincronización de directorios (Sync Dirs) alineando la experiencia con el clásico Double Commander; comprobaciones de estado bidireccionales reforzadas para evitar riesgos de sincronización asimétrica
- Información sobre herramientas inteligente para nombres truncados con precisión CJK: Las notas flotantes ahora se muestran exclusivamente cuando el nombre se recorta con puntos suspensivos por falta de espacio; cálculo exacto del ancho de caracteres CJK para evitar errores de detección
- Perfeccionamiento del flujo de trabajo de doble panel: La compresión y extracción mediante clic derecho establece por defecto el panel opuesto como destino con foco en el botón Iniciar; optimización del diálogo de confirmación de eliminación; restitución del cursor de mano en la barra de herramientas central
- Directorio de inicio real y acceso total al disco (FDA) en el sandbox de MAS: Implementación del mecanismo `real_home` para resolver con precisión la carpeta de usuario y los favoritos bajo App Sandbox; corrección de la detección de Acceso total al disco (FDA) con cierre automático tras autorización; métricas de CPU adaptadas con Mach host statistics

### 1.9.6 (2026-09-21)

- Modo de cambio de tamaño personalizado en el editor de imágenes: Se añadió el modo «Tamaño personalizado (Custom Size)» al diálogo de redimensionamiento, permitiendo ingresar directamente los píxeles de ancho y alto con bloqueo de relación de aspecto opcional para un escalado exacto
- Refuerzo de seguridad en el sandbox y cumplimiento para Mac App Store: Cumplimiento riguroso de las directrices de revisión de Apple 2.4.5(v) y 2.5.2; se eliminaron las solicitudes de autorización del directorio raíz en modo sandbox y se deshabilitaron la interfaz y la lógica de terminación de procesos (SIGKILL/SIGTERM) en la versión de App Store
- Desbordamiento adaptativo en la barra de herramientas y estabilidad de Diff Viewer: Se incorporó la gestión automática del desbordamiento en la barra de herramientas principal para agrupar botones excedentes en un menú desplegable en pantallas reducidas; se solucionó un bloqueo intermitente en el visor de diferencias en macOS x86
- Localización del menú «Herramientas» en los 30 idiomas: Traducción completa y pulida del menú superior «Herramientas (Tools)» y sus opciones en los 30 idiomas disponibles
- Rendimiento de la interfaz y robustez en CI/CD: Eliminación de referencias residuales en el panel de texto para acelerar drásticamente el cambio de temas; actualización de los flujos de trabajo de CI para admitir ejecutores ARM64 parametrizados y reintentos automáticos en la transferencia de artefactos

### 1.9.5 (2026-09-19)

- Herencia de App Sandbox para ejecutables auxiliares en Mac App Store: Se incorporaron permisos dedicados (`com.apple.security.app-sandbox` y `com.apple.security.inherit`) para todos los ejecutables auxiliares (como el binario de herramientas del sistema `atbsys`) en `Contents/MacOS/`, garantizando que los procesos secundarios hereden las políticas de seguridad del contenedor principal y cumplan plenamente las directrices de revisión de Mac App Store
- Firma de código con Hardened Runtime para ejecutables en DMG: Activación de Hardened Runtime (`--options runtime`) junto con sus permisos correspondientes en todos los ejecutables Mach-O auxiliares para distribuciones DMG, asegurando el cumplimiento riguroso de los estándares de firma Developer ID y notarización de Apple
- Depuración de estructura del paquete y pruebas de integración: Eliminación automática de directorios de binarios redundantes (`Contents/Resources/bin`) para optimizar el bundle; se agregaron pruebas de integración automatizadas para validar los permisos de sandbox, Hardened Runtime y la integridad de los scripts de empaquetado

### 1.9.4 (2026-09-19)

- Suite de herramientas y mantenimiento del sistema ATBSys: Integración nativa completa de herramientas de mantenimiento del sistema, incluyendo una cápsula de estado en la barra de herramientas principal (monitoreo en tiempo real de CPU, memoria, disco y velocidad de red con menú contextual de pausa/intervalo/ocultar y selector en preferencias), panel integral de estado del sistema (métricas de recursos y gestión de procesos con finalización/forzado de cierre mediante clic derecho), analizador de espacio en disco (visualización jerárquica Treemap, ordenación interactiva por columnas, acciones de mostrar en Finder/enviar a la papelera y exportación de informes a CSV/TXT), limpiador seguro en dos etapas (análisis y limpieza de cachés de usuario, registros, archivos residuales, categorías Homebrew, CocoaPods, Docker y protección por lista blanca `~/.config/mole/whitelist`), y desinstalador profundo de aplicaciones con detección de residuos
- Motor nativo en Go de alto rendimiento y registros de auditoría: Impulsado por el binario independiente y ligero `atbsys` escrito en Go nativo, con comunicación asíncrona no bloqueante mediante QProcess; empaquetado como Universal Binary con integración total en el flujo de empaquetado y CI/CD; todas las operaciones de limpieza y desinstalación se registran de forma estructurada en registros de auditoría en el directorio de registros de ATBCmder
- Tutorial interactivo ampliado a 27 pasos: El plan de incorporación para principiantes se amplía con lecciones prácticas dedicadas a las utilidades del sistema; se rediseña el motor de resaltado de la barra de menús nativa de macOS para garantizar una alineación precisa e independiente del idioma seleccionado
- Localización exhaustiva a 30 idiomas y documentación oficial: Traducción completa de todas las utilidades ATBSys, menús de la cápsula, ajustes y tutorial en los 30 idiomas admitidos; guía de usuario en inglés ampliada con el Capítulo 7 («Chapter 7 System Tools & Maintenance»)
- Detalles de interfaz y robustez de empaquetado: Ensanchamiento de la cápsula de estado y de las etiquetas de velocidad de red para evitar el truncamiento de texto durante transferencias de alta velocidad; perfeccionamiento del diseño acoplado a la derecha y de la desvinculación de atajos; verificación de seguridad reforzada en la inyección de dylibs de arquitectura simple y universales en ejecutores macOS 12 x86_64

### 1.9.3 (2026-09-17)

- Vista previa de archivos .ini en el visor universal: Soporte nativo para previsualizar archivos de configuración `.ini` como texto plano en el Visor Universal (F3) y en la Vista Rápida (`Ctrl+Q` / `⌘Q`), facilitando la inspección directa sin abrir editores externos
- Empaquetado para App Store y firmado de bibliotecas dinámicas: Compilación e inyección automatizada de `libATBLicenseKit.dylib` en `Contents/Frameworks/` para compilaciones de Mac App Store y DMG; incorporación de firmado de código y notarización para bibliotecas dinámicas, mejora en la detección de rutas en tiempo de ejecución y fusión segura de binarios universales
- Estabilidad del tutorial interactivo: Se corrigieron los tiempos de espera y bloqueos en los pasos de navegación del hotlist de favoritos, se restablecieron correctamente los estados de transición pendientes y se desconectaron señales obsoletas para evitar fugas de eventos

### 1.9.2 (2026-09-17)

- Sistema de licencias y prueba StoreKit 2: Sistema nativo de compra y licencias de Mac App Store basado en Swift StoreKit 2, con seguimiento de prueba por días naturales, validación de recibos sin conexión y restauración de compras; insignia en la barra de herramientas, diálogo de pago y compatibilidad universal desde macOS 12+ (Apple Silicon e Intel)
- Ejecución de comandos Shell integrada: La barra de comandos inferior permite ejecutar comandos de shell directamente en el terminal del sistema (Terminal / iTerm2); autocompletado con Tab y navegación directa de paneles con `cd`
- Renovación de sincronización de carpetas y Diff por palabras: Sincronización (`cm_SyncDirs`) rediseñada en vista clásica de 7 columnas con integración de Diff por doble clic y prevención de pérdida de datos; el visor de diferencias añade resaltado por palabras/caracteres y navegación rápida
- Alineación con el almacenamiento de macOS y robustecimiento de VFS: Visualización de capacidad y espacio libre sincronizada con el panel "Almacenamiento" de macOS; VFS de red (SFTP/FTP/Samba/WebDAV) optimizado con comprobaciones de conexión, reconexión automática y FTPS; icono de bandeja minimalista monocromático

### 1.9.1 (2026-09-14)

- Nueva etapa de búsqueda rápida en el tutorial interactivo: El plan de aprendizaje se amplía a 25 pasos con entrenamiento práctico de búsqueda y filtrado rápido (`⌘S` / `Ctrl+S`); nuevo acceso en el menú Comandos y limpieza fluida de la interfaz superpuesta
- Robustecimiento del flujo de compilación CI: Restauración de la dependencia `ebooklib` para asegurar la visualización completa de EPUB; mejora de la limpieza del espacio de trabajo para evitar conflictos de permisos

### 1.9.0 (2026-09-13)

- Sistema de tutorial interactivo para principiantes: Nuevo recorrido de aprendizaje de 24 pasos con diálogo de bienvenida en el primer inicio (accesible desde "Ayuda → Tutorial interactivo"); incluye máscara de foco resaltado, tarjetas flotantes adaptativas y visualización dual de menú y atajos nativos
- Actualización de seguridad de red SFTP: Sustitución de la aceptación automática de claves por una estricta política TOFU (confianza en el primer uso); confirmación interactiva de huella SHA-256 para prevenir ataques MITM y guardado seguro en `known_hosts`
- Atajos de teclado nativos y navegación macOS: Corrección de conflictos en `Command+Arriba` (directorio superior) y `Command+Shift+F1` (vista en miniatura) con estandarización de símbolos macOS (⌘, ⌥, ⌃, ⇧)
- Rendimiento del núcleo y automatización de versiones: Optimización del emparejamiento de plantillas semánticas y autocompletado; rediseño de GitHub Actions con protecciones contra fallos del sandbox de AppKit

### 1.8.0 (2026-09-11)

- Soporte de paquetes universales: Compatibilidad con paquetes universales para arquitecturas x86_64 y ARM
- Flujo de compilación automatizado: Compilación y empaquetado automáticos a través de GitHub Actions
- Asociaciones de archivos inteligentes y apps externas: Nuevo sistema de asociaciones (`extassoc.xml`) para configurar acciones, editores y visores externos por extensión; alternancia inteligente con macOS LaunchServices y diálogo "Abrir con"
- Transferencia de archivos grandes y protección contra desbordamiento de 64 bits: Eliminación de desbordamientos de enteros de 32 bits en señales de progreso para garantizar transferencias fluidas de archivos superiores a 2 GB
- Jerarquía unificada de salida con tecla ESC en visor: Control escalonado de la tecla ESC (barra de búsqueda → filtro → pantalla completa → cerrar ventana) para evitar conflictos de atajos
- Localización dinámica en tiempo real: La barra de teclas de función inferior (F3–F8) se actualiza de inmediato al cambiar el idioma en las preferencias sin necesidad de reiniciar

### 1.7.0 (2026-09-06)

- Universal File Viewer y Office Preview Suite: se agregaron motores de vista previa nativos para hojas de cálculo de Excel (con carga virtual diferida), documentos de Word (con paginación y representación de imágenes incrustadas) y presentaciones de PowerPoint (vista de tarjeta de diapositivas); se agregaron vistas previas para bases de datos SQLite, Markdown (con TOC), Jupyter Notebooks, fuentes, archivos, audio y EML; Implementado desplazamiento infinito de transmisión instantánea para archivos de texto grandes. 
- Visor de diferencias de archivos lado a lado: herramienta de comparación bidireccional integrada estilo vimdiff con resaltado de diferencias a nivel de caracteres, copia de fragmentos, edición en vivo, deshacer/rehacer y preservación de codificación. 
- Motor de búsqueda de archivos avanzado: subsistema de búsqueda reescrito con coincidencia de subcadenas difusa predeterminada, compatibilidad con expresiones regulares y un modo de pestaña "Alimentar al cuadro de lista"; La limitación de la interfaz de usuario por lotes elimina las congelaciones de la interfaz de usuario en resultados de búsqueda masivos 
- Operaciones de archivos y refuerzo de la interfaz de usuario: se corrigieron mensajes de sobrescritura duplicados durante movimientos entre dispositivos y bloqueos en la cola de transferencia; se agregaron marcas de tiempo de creación de archivos en el cuadro de diálogo de propiedades; barra de herramientas central vertical habilitada de forma predeterminada e indicadores visuales del panel activo refinados

### 1.6.2 (2026-09-03)

- Selección e interacción de arrastre con banda elástica: se agregó selección de arrastre con banda elástica del mouse tanto en la vista de tabla de archivos como en la vista de miniaturas, además de hacer clic en el espacio vacío para anular la selección de todos. 
- Tecla de acceso directo de ventana global y entrada de acceso directo: se agregó una tecla de acceso rápido global configurable para mostrar/ocultar la ventana de la aplicación; Entrada fija de combinaciones de modificadores de 4 teclas en la configuración de teclas de acceso rápido. 
- Solución de restauración de bandeja y base de macOS: se resolvió un problema por el cual hacer clic en el icono de base mientras estaba minimizado en la bandeja podía no restaurar la ventana principal o mostrar un marco en blanco. 
- Mejoras en el endurecimiento y la estabilidad del núcleo: se corrigieron posibles fallas de segmento del ciclo de vida, se fortalecieron los backends de VFS y se estabilizaron los conjuntos de prueba y desmontaje de subprocesos.

### 1.6.1 (2026-08-27)

- Revisión integral de UI/UX de macOS: basada en Apple HIG con paletas claras/oscuras refinadas, contraste de resaltado del panel estilo Finder, información sobre herramientas de tarjetas nativas y animaciones de control segmentadas suaves 
- Motor de íconos vectoriales y widgets modernos: se agregó un generador de íconos vectoriales independiente de la resolución inspirado en SF Symbols y barras de unidad, rutas de navegación y cuadros combinados modernizados 
- Interacción y diseño pulido: cambio de nombre múltiple rediseñado con un diseño de 2 columnas y detección de colisiones de nombres en tiempo real; La vista en miniatura admite `Cmd + Wheel` zoom dinámico; Se agregaron vistas unificadas de estado vacío.

### 1.6.0 (27/08/2026)

- Canal de distribución dual: se establecieron flujos de trabajo de compilación automatizados separados diseñados para la distribución independiente de DMG y el lanzamiento de Mac App Store (MAS). 
- Cumplimiento de la política de la App Store: ajusta dinámicamente los menús de la interfaz de usuario en las compilaciones MAS eliminando elementos de verificación de actualizaciones externas para cumplir estrictamente con las pautas de revisión de Apple, al tiempo que conserva las comprobaciones de actualización manuales en las compilaciones DMG. 
- `itms-services` Binary Patcher: se agregó un escáner binario automatizado y un parche seguro para eliminar cadenas de protocolo privadas en artefactos compilados de PySide6/Qt, lo que garantiza una validación automatizada impecable de App Store Connect.

### 1.5.6 (22/08/2026)

- Modos de vista independientes por pestaña: cada pestaña ahora conserva su propio diseño de vista independiente (vista plana/modo de árbol), sincroniza automáticamente el estado del menú y persiste sin problemas durante las restauraciones de la sesión. 
- Apertura inteligente de archivos y respaldo del sistema: se agregó un detector de tipo de archivo multicapa (bytes mágicos/MIME/extensión) para abrir medios y documentos compatibles en el visor/editor integrado mientras recurre limpiamente a las aplicaciones predeterminadas del sistema operativo para archivos no compatibles.

### 1.5.5 (2026-08-21)

- Optimización de la política de verificación de actualizaciones: comprobaciones de actualización automáticas deshabilitadas al iniciar la aplicación de forma predeterminada; Las actualizaciones ahora se pueden verificar manualmente a través de `Help` -> `Check for Updates...`, lo que mejora la velocidad de inicio y la privacidad fuera de línea.

### 1.5.4 (2026-08-21)

- Enfoque del panel y pulido de selección: se corrigieron los contornos de enfoque persistentes en los paneles divididos inactivos al cambiar de panel; lógica de reinicio de selección mejorada después de mover archivos entre paneles para evitar operaciones accidentales

### 1.5.3 (2026-08-19)

- Pulido de submenús en cascada con ruta de navegación: alineó con precisión la posición vertical de los menús de subcarpetas en cascada con la fila resaltada, eliminando los saltos de diseño y suavizando el recorrido profundo de las carpetas.

### 1.5.2 (2026-08-19)

- Solución de notas de lanzamiento y de inicio: se solucionó un problema por el cual el cuadro de diálogo de Notas de lanzamiento aparecía repetidamente en cada inicio de la aplicación; manejo de respaldo predeterminado mejorado `Config.get` para garantizar que las notas de la versión solo aparezcan en el lanzamiento inicial o en las actualizaciones de versión

### 1.5.1 (2026-08-19)

- Notas de la versión multilingüe: se agregaron 7 nuevas notas de la versión en idiomas principales (zh_TW, ja, ko, de, fr, ru, es) con descubrimiento dinámico y respaldo jerárquico de 5 niveles. 
- Polaco de firma y compilación de código de macOS: secuencias de comandos de empaquetado refactorizadas con orientación binaria Mach-O y envoltorios de reintento de marca de tiempo, lo que elimina fallas de firma y limitaciones

### 1.5.0 (2026-08-17)

- Administrador de sesión global: persistencia de sesión implementada a nivel de aplicación que restaura sin problemas todas las pestañas del panel izquierdo/derecho, rutas, modos de visualización (plano/árbol), proporciones de paneles y límites de ventanas de varios monitores al reiniciar 
- Importación/exportación de configuraciones: se agregó exportación e importación ZIP con 1 clic para todas las configuraciones y datos de la aplicación, lo que agiliza la migración entre dispositivos. 
- Mejoras en el editor de imágenes: se agregó un cambio de tamaño de imagen personalizado con bloqueo de relación de aspecto y resoluciones preestablecidas rápidas

### 1.4.9 (2026-08-17)

- Editor de imágenes avanzado: se agregó recorte de imágenes, rotación fina, ajustes de filtro y un módulo de eliminación y pintura de marcas de agua con IA basado en OpenCV. 
- Visor de imágenes mejorado: soporte completo para GIF animados, zoom, panorámica, rotación, extracción de metadatos EXIF y modo de presentación de diapositivas. 
- Integración de búsqueda de Spotlight: Spotlight nativo de macOS profundamente integrado para búsqueda instantánea de archivos y navegación mejorada con enfoque en los resultados de búsqueda

### 1.4.8 (2026-08-16)

- Localización integral (i18n): auditoría completa y finalización de la traducción en la interfaz de usuario, el visor F3 y el editor F4, lo que mejora significativamente la localización de los reproductores multimedia y los componentes de vista previa. 
- Optimizaciones del visor F3: manejo mejorado de enlaces externos y lógica envolvente de búsqueda en el lector EPUB alternativo (SimpleEpubPanel); Simplificó la barra de herramientas del visor de PDF eliminando botones de rotación redundantes.

### 1.4.7 (2026-08-16)

- Mejoras en el reproductor multimedia: UI, UX y estabilidad significativamente mejoradas de los reproductores de audio y vídeo integrados 
- Refactorización del sistema de compilación: se cambió el nombre de `BUILD_EPUB` env flag a `BUILD_WEBENGINE` para reflejar con precisión el comportamiento del empaquetado. 
- Corrección de dependencias de empaquetado: se garantiza que `ebooklib` siempre esté incluido en compilaciones DMG livianas para el lector EPUB alternativo.

### 1.4.6 (2026-08-16)

- Lector de EPUB ligero (SimpleEpubPanel): se agregó un lector de EPUB alternativo sin WebEngine con navegación y búsqueda de capítulos, además de un argumento CLI `--epub-reader` para anular el motor predeterminado 
- Menús de ruta de navegación en cascada: se refactorizó el menú desplegable de ruta de navegación en un diseño desplazable de una sola columna con infinitos submenús en cascada, solucionando problemas de superposición y bloqueo del mouse.

### 1.4.5 (2026-08-15)

- Visor de código avanzado (F3): resaltado de sintaxis agregado (Pygments), seguimiento de archivos en vivo, búsqueda de expresiones regulares y números de línea 
- Editor de código avanzado (F4): Se agregó codificación dinámica/conversión EOL, guardado atómico seguro, sangría inteligente y buscar/reemplazar 
- Arrastrar y soltar externo global: arrastre archivos sin problemas, incluidos contenidos de archivos profundamente anidados, directamente al escritorio macOS o a editores de terceros (por ejemplo, VSCode)

### 1.4.4 (2026-08-15)

- Mejoras en la tipografía: aumento del tamaño de fuente en menús, botones, información sobre herramientas y diálogo de configuración para una mejor legibilidad 
- Correcciones de cambio de tamaño del cursor: se restauraron los cursores de cambio de tamaño del mouse que faltaban en los bordes de las ventanas, los divisores y los encabezados de las columnas de las tablas. 
- Correcciones en la interfaz de usuario de macOS: se resolvieron los fondos de selección negros en los menús desplegables y se corrigieron los desbordamientos de títulos en los cuadros de grupo

### 1.4.3 (2026-08-14)

- Nueva interfaz de usuario nativa de macOS (Aqua Blue Theme): presentada como el nuevo tema predeterminado, que incluye navegación interactiva con ruta de navegación (con desglose de subcarpetas en cascada), medidor de almacenamiento estilo Mac (desbordamiento de TB fijo) y selección de cápsulas redondeadas 
- Pulido profundo de la interfaz de usuario: diseño refinado del botón de cierre de pestañas, superposición fija del símbolo del sistema y fondos, divisores y bordes de paneles de la barra de herramientas unificados en todos los temas. 
- i18n y actualización de la aplicación: auditoría completa de cobertura del proyecto i18n; Se agregó compatibilidad con API compartida AList/OpenList en el módulo de actualización automática.

### 1.4.2 (2026-08-13)

- Filtro semántico de IA mejorado: admite el análisis de extensiones más comunes, formas plurales y está totalmente integrado con i18n 
- Semantic Search UX: se reemplazó el cursor de espera con QProgressBar y se mejoró el comportamiento de la tecla Intro para las finalizaciones. 
- Análisis semántico central: detección mejorada del tipo de destino y eliminación de palabras clave para una búsqueda en lenguaje natural más precisa

### 1.4.1 (2026-08-13)

- Revisión y refactorización integral del código base (Batches A-D) 
- Mejoras de seguridad: se corrigieron posibles vulnerabilidades de acceso y recorrido de ruta 
- Simultaneidad y rendimiento: seguridad mejorada de subprocesos en segundo plano y eficiencia de ejecución 
- Arquitectura: estabilidad mejorada y gestión de recursos en componentes centrales

### 1.4.0 (2026-08-12)

- Correcciones profundas de red VFS: compatibilidad con codificación múltiple, controladores de protocolo, montaje de archivos encadenados y resolución de conflictos 
- Módulo de actualización de aplicaciones mejorado: correcciones de verificación SSL, validación de descarga de DMG e integración de UI 
- UI de la nota de la versión: muestra el historial completo de versiones durante las actualizaciones automáticas

### 1.3.9 (2026-08-12)

- Se agregó un lector de EPUB incorporado (vista rápida F3) 
- Mecanismo de detección de actualización de aplicaciones implementado 
- Se corrigió la congelación del trabajador de VFS durante la resolución de conflictos de archivos.

### 1.3.8 (2026-08-08)

- Refinamiento de la interfaz de usuario de vista de árbol 
- Integración de red fsspec refactorizada 
- Manejo mejorado de caracteres de archivos no válidos.

### 1.3.7 (2026-08-06)

- Arquitectura VFS de red: revisión de los sistemas de archivos de red (FTP/WebDAV/SMB) usando `fsspec`, implementación de async `VfsTableModel`, streaming `StreamCopyWorker`, operaciones remotas de archivos (mkdir/rename/delete/overwrites) y visualización/edición remota F3/F4 
- Bandeja del sistema y teclas de acceso rápido: admite minimizar en la bandeja del sistema, acceso directo global (`Option+Cmd+H`), alternar ícono de Dock de macOS e integración de ícono de plantilla nativa
 - Configuración de LLM: introduzca el recurso `default_llm.xml` y el singleton para el filtrado semántico de IA y la interfaz de usuario de opciones 
- Mejoras en la navegación: admite accesos directos de navegación Re Pág / Av Pág / Inicio / Fin / Fn en paneles de archivos y ventanas emergentes de listas activas 
- Internacionalización: empaquete todos los mensajes de error de VFS, las etiquetas del panel de Vista rápida y las cadenas del menú de la bandeja con catálogos de traducción i18n.

### 1.3.6 (2026-08-04)

- Mejoras de Network VFS: agregue detección automática UTF-8/GBK, actualización dinámica de codificación de archivos MAKE, manejo de respaldo y restablecimiento de socket para FTP; resolver el tiempo de espera y responder desincronización 
- Correcciones de WebDAV y SMB: corrige la eliminación de la ruta raíz de WebDAV/SMB, la propagación del último error, la confiabilidad de la conexión, los íconos VFS y la visualización de títulos de pestañas 
- Navegación en miniatura: implemente una navegación fluida con flechas de cuadrícula 2D para la vista en miniatura 
- i18n y calidad de código: corrige traducciones corruptas de Cerrar pestaña en catálogos zh_CN/zh_TW y completa auditoría de optimización de la base de código

### 1.3.5 (2026-08-03)

- Panel de vista rápida: implemente la función Vista rápida (`cm_QuickView`, `Cmd+Q`/`Ctrl+Q`) que admite vistas previas multiformato, propiedades de archivos de respaldo, giro simétrico, integración de menú Mostrar e i18n completo 
- Widgets de vista rápida: agregue `QuickViewContainer` y `QuickViewPropertiesWidget` integrados en FilePanel 
- UI Polish: corrige la alineación del encabezado de la pestaña y los problemas de aplastamiento de la página del diálogo de opciones en el tema claro

### 1.3.4 (2026-08-02)

- Interfaz de usuario del panel de archivos: agregue selección por lotes Mayús+RePág/Mayús+AvPág en las vistas del panel de archivos 
- Operaciones de archivos: corrige defectos de copia F5 y movimiento de archivos/directorios F6 
- Cree scripts: establezca nombres de identidad de certificados exactos, agregue marcas de tiempo al diseño del código y maneje con elegancia el estado no válido de la certificación notarial

### 1.3.3 (2026-08-01)

- Transfer Engine: calcule la velocidad de transferencia precisa en tiempo real y ETA en ProcessTransferWorker 
- Permisos y zona de pruebas: verificaciones separadas de la zona de pruebas de macOS del flujo de detección de acceso total al disco 
- Scripts de compilación: actualice la configuración del script de compilación para las compilaciones firmadas 1.3.3 DMG

### 1.3.2 (2026-08-01)

- Subprocess Transfer Worker: soluciona el error de congelamiento/inicio en el modo de paquete independiente de la App Store de Nuitka 
- Habilidades del agente: agregue la verificación de auditoría de integridad de i18n a la habilidad de revisión de código, optimización y auditoría

### 1.3.1 (2026-08-01)

- macOS Sandbox: corrige el estado falso de 'Acceso total al disco concedido' causado por la verificación `os.access` 
- Tareas simultáneas: resuelve la conversación cruzada de estado para operaciones simultáneas en segundo plano. 
- i18n: agregue traducción al chino para la casilla de verificación por lotes en el cuadro de diálogo de eliminación permanente 
- Habilidades del agente: agregue y actualice la habilidad de auditoría de optimización de revisión de código

### 1.3.0 (2026-08-01)

- Motor de transferencia aislado de procesos: implemente ProcessTransferWorker y ProcessIOEngine para descargar archivos, copiar/mover E/S desde el subproceso de la interfaz de usuario. 
- Rendimiento de transferencia y capacidad de respuesta: limitación de velocidad IPC de 10 Hz, almacenamiento en búfer adaptativo y optimización de macOS `F_NOCACHE` para evitar la tartamudez de la GUI 
- Auditoría y refuerzo de código: refactorización de 4 fases que incluye bloqueos mutex de simultaneidad, refuerzo de seguridad y limpiezas de arquitectura. 
- Correcciones de interfaz de usuario: corrige el error de eliminación de Shiboken C++, el diseño del modo de panel horizontal y las señales indicadoras de progreso de tareas en segundo plano.

### 1.2.0 (2026-07-30)

- Implementar un grupo de procesos de E/S global (IoWorkerPool) para aislar las operaciones de E/S de archivos de bloqueo y evitar que la GUI se congele. 
- Control de versiones de configuración: lea/escriba app_version en el nodo raíz XML y agregue el registro del ejecutor de migración automatizado 
- Arrastrar y soltar/Portapapeles: integre el puente Finder nativo de macOS, las carpetas con resorte y la máquina de estado del portapapeles 
- Expansión de ruta: agregue la utilidad compartida `expand_path` que admita `~`, `$VAR`, `%VAR%` y `%COMMANDER_PATH%` 
- Lista activa: implementar HotlistConfig singleton independiente y configuración de lista activa predeterminada

### 1.1.0 (2026-07-29)

- Se corrigió el orden de entrada de las notas de la versión para garantizar una clasificación cronológica inversa debajo del encabezado de la Nota de la versión. 
- Se corrigió el script del administrador de versiones para admitir el nodo XML System/LastVersion en default_config.xml 
- Teclas de acceso rápido: agregue accesos directos predeterminados Meta+Tab y Meta+Shift+Tab para la navegación por pestañas 
- Pestañas favoritas: agregue migración automática y limpieza para pestañas favoritas heredadas desde la configuración principal 
- Visor de archivos: optimice el rendimiento de carga de archivos grandes y el uso de memoria

### 1.0.1 (22/07/2026)

> Solucionar el error de vista previa de texto F3 en entornos sandbox de App Store

### 1.0.0 (2026-07-18)

> Implementación inicial del puerto Python de TotalCommander.