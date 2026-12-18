# Bienvenido a ATBCmder

[![macOS](https://img.shields.io/badge/platform-macOS%2012%2B-blue.svg)](download.md) 
[![Architecture](https://img.shields.io/badge/arch-ARM64%20%7C%20x86__64-blue.svg)](download.md) 
[![Release](https://img.shields.io/badge/release-latest-green.svg)](release_notes.md) 
[![Privacy](https://img.shields.io/badge/telemetry-zero%20tracking-brightgreen.svg)](privacy_policy.md) 

<div align="center">
  <img src="images/treeview+thumbview.png" alt="Demostración de la interfaz del administrador de archivos de doble panel ATBCmder" style="width: 100%; height: auto;">
</div>

Bienvenido al portal de documentación oficial de **ATBCmder**: el administrador de archivos rápido, de panel dual y con teclado, diseñado específicamente para macOS. ATBCmder une la herencia de velocidad y comando de los administradores de archivos ortodoxos (Total Commander, Double Commander, Norton Commander) con un diseño moderno de macOS, integración nativa del sistema y herramientas eléctricas avanzadas. 

---

## La filosofía del panel dual

Los administradores de archivos de escritorio tradicionales de ventana única, como macOS Finder, obligan a los usuarios a un ciclo interminable de abrir ventanas superpuestas, perder la pista de las carpetas de origen y destino y correr el riesgo de caídas accidentales en subcarpetas equivocadas. 

```
Navegación tradicional (Finder):
┌────────────────────────┐      ┌────────────────────────┐
│ Carpeta A (¿Dónde era?)│ ──?  │ Carpeta B (¿Cuál era?) │  → Ventanas superpuestas, foco
└────────────────────────┘      └────────────────────────┘    perdido y arrastres erróneos

El modo ATBCmder (Doble panel ortodoxo):
┌───────────────────────────────┬───────────────────────────────┐
│      PANEL ACTIVO (Origen)    │     PANEL INACTIVO (Destino)  │
│  Archivos listos para operar  │  Destino claro y predecible   │
│  [ Copiar / Mover / Comparar  ═════════════════════════════► ]│
└───────────────────────────────┴───────────────────────────────┘
```
 

ATBCmder resuelve esto a través del **paradigma de panel dual fuente-destino**: 

- **Orientación clara y constante**: dos vistas de directorio independientes están visibles una al lado de la otra en todo momento. 
- **Operaciones direccionales predecibles**: cuando activa Copiar (`F5`) o Mover (`F6`), ATBCmder transfiere automáticamente elementos del **Panel activo** (donde está el cursor) al **Panel inactivo** (la vista opuesta). Sin arrastrar, sin adivinar, sin buscar ventanas de destinos ocultos. 
- **Fluidez total con el teclado**: mantén las manos en el teclado. Vaya a directorios, seleccione archivos con comodines, inspeccione archivos y ejecute transformaciones por lotes en milisegundos. 
- **Zero Finder Window Clutter**: una ventana maneja todo: volúmenes locales, servidores de red (FTP, SFTP, SMB, WebDAV), contenidos de archivos (`.zip`, `.7z`, `.tar`) y colas de transferencia en segundo plano. 

---

## Recorrido por la interfaz y zonas clave

ATBCmder organiza toda su potencia y productividad en un diseño limpio e intuitivo diseñado para brindarle conocimiento instantáneo de la situación de ambos directorios. 

```
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│ [1] Barra de menú: Archivo   Marcar   Comandos   Ver   Configuración   Ayuda             │
├──────────────────────────────────────────────────────────────────────────────────────────┤
│ [2] Barra principal: [🔍 Buscar]  [⚡ Cola]  [⚙️ Preferencias]  [📁 Discos]               │
├─────────────────────────────────────────────┬────────────────────────────────────────────┤
│ [3] Ruta de navegación: 🏠 > Users > brain  │ [3] Ruta de navegación: 💾 > Volumes       │
├─────────────────────────────────────────────┼────────────────────────────────────────────┤
│ [4] Pestañas: [Proyecto Alfa ✕] [Docs] [+]  │ [4] Pestañas: [Archivo 2026 ✕] [+]         │
├──────────────────────────────────────┬──────┼────────────────────────────────────────────┤
│ [5] Panel izquierdo (Activo / Origen)│ [6]  │ [5] Panel derecho (Inactivo / Destino)     │
│ 📁 .. [Carpeta superior]             │  M   │ 📁 .. [Carpeta superior]                   │
│ 📁 assets                            │  E   │ 📁 archive_2025                            │
│ 📁 src                               │  D   │ 📁 release_builds                          │
│ 📄 Cargo.toml             1.2 KB     │  I   │ 📄 CHANGELOG.md                 14.8 KB    │
│ 📄 main.rs                8.4 KB     │  A   │ 📄 README.md                     4.1 KB    │
│ 📄 config.json            2.1 KB     │      │ 📦 backup_bundle.zip           128.4 MB    │
│                                      │      │                                            │
├──────────────────────────────────────┴──────┴────────────────────────────────────────────┤
│ [7] Barra de estado: 6 elementos | 2 selecc.     │ Disco: 142.6 GB libres / 494.3 GB      │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

### Referencia de puntos de referencia de la interfaz de usuario

1. **Barra de menú e integración nativa de macOS (`[1]`)**: compatibilidad completa con el menú de la aplicación macOS, accesos directos estándar (`⌘,`, `⌘Q`, `⌘W`) y acceso completo al menú para cada comando interno de Commander (`cm_*`). 
2. **Barra de herramientas principal y lanzadores rápidos (`[2]`)**: acceso inmediato con un clic a Búsqueda (`Alt+F7`), Cola de transferencia en segundo plano (`cm_OperationsPanel`), Preferencias (`Cmd+,`) y selectores de unidades. 
3. **Barra de ruta de navegación interactiva (`[3]`)**: haga clic en cualquier segmento de directorio en la ruta para saltar directamente hacia arriba en la jerarquía, haga clic en el cheurón para explorar las carpetas hermanas o haga clic en el botón de lápiz **Ingresar ruta completa e ir** (`btn_edit_path` / `Cmd+Shift+G` / `cm_EditPath`) para pegar y saltar directamente a cualquier carpeta o archivo.
4. **Pestañas de carpetas y espacios de trabajo (`[4]`)**: abra pestañas adyacentes (`Cmd+T`), cierre pestañas (`Cmd+W`), active el bloqueo de pestañas con `Cmd+K` (`cm_ToggleLockTab` con insignia `*`) al lado accesos directos visibles del menú contextual de macOS y guardar espacios de trabajo completos con pestañas de panel dual (`cm_SaveFavoriteTabs` / `Cmd+Shift+D`).
5. **Paneles de archivos duales (`[5]`)**: tablas de archivos independientes impulsadas por íconos vectoriales de Semantic Lucide y un caché singleton compartido. Incluye navegación por el historial del trackpad con dos dedos, búsqueda rápida en Pinyin chino con límites arbitrarios, máscaras de archivos personalizadas (`Cmd+F11` / `Cmd+F10`) y cambio de enfoque instantáneo con `Tab`. 
6. **Barra de herramientas intermedia y divisor arrastrable (`[6]`)**: una tira vertical de acción rápida colocada directamente en el divisor del panel. Proporciona activadores con un solo clic para Ver (`F3`), Editar (`F4`), Copiar (`F5`), Mover (`F6`), Nueva carpeta (`F7`), Eliminar (`F8`), Borrar e intercambiar paneles. (`cm_Exchange`). Arrastre el divisor hacia la izquierda o hacia la derecha para cambiar el tamaño de los paneles. 
7. **Barra de estado y medidor de almacenamiento en unidad (`[7]`)**: muestra recuentos de archivos en vivo, estadísticas de elementos seleccionados, tamaños de bytes agregados, autorización persistente de unidades en la nube (OneDrive, Google Drive, iCloud) y un indicador de capacidad de almacenamiento de volumen activo con cálculo de espacio libre.

---

## Muestra de interfaz

Explore las capacidades de ATBCmder a través de características clave destacadas:

### Paneles dobles y vista de árbol

![Tree View and Thumbnail Display](images/treeview+thumbview.png)  
*Diseño de panel dual con árbol de directorios y vista previa en miniatura.*

### Barra de herramientas de acción rápida central

![Middle Toolbar](images/middle_toolbar.png)  
*Banda de acciones rápidas: Ver, Editar, Copiar, Mover, MkDir, Eliminar, Limpiar.*

### Comandos de lenguaje natural

![Natural Language File Search](images/semantic_command.png)  
*Búsqueda instantánea impulsada por macOS Spotlight y análisis de consultas semánticas.*

### Vista de rama plana recursiva

![Flat View of Nested Directories](images/branch_view.png)  
*Vista de sucursal (`Cmd+B`) que muestra contenidos anidados en una única lista plana.*

### Red y VFS remoto

![Network VFS](images/network_vfs.png)  
*Conéctese a redes compartidas FTP, SFTP, WebDAV y SMB/Samba.*

### Archivo VFS (no se necesita extracción)

![Archive VFS](images/archive_vfs.png)  
*Explore y edite dentro de archivos ZIP, TAR y 7z como carpetas estándar.* 

---

## Elige tu camino

Ya sea que nunca antes haya tocado una herramienta de panel dual o haya pasado dos décadas usando Total Commander, ATBCmder proporciona un camino optimizado a seguir:

### 🟢 Pista A: ¿Nuevo en los administradores de archivos de panel dual?

*Bienvenido a una forma más rápida y limpia de administrar archivos en macOS.* 

Inicie el **Tutorial interactivo** integrado de 32 pasos (**Ayuda ➔ Tutorial interactivo...** / `cm_Tutorial`) directamente dentro de la aplicación, o siga nuestras guías; una vez que aprenda los patrones principales, nunca querrá volver a arrastrar archivos por ventanas dispersas:

1. **Comience con los conceptos básicos**: lea el [Capítulo 1: Fundamentos y configuración de macOS](getting_started.md) para comprender los paneles activos e inactivos, la barra de herramientas intermedia y cómo otorgar permisos de disco a macOS. 
2. **Domine las operaciones diarias**: aprenda a copiar, mover, cambiar el nombre y eliminar sin tocar el mouse en el [Capítulo 3: Cola y operaciones diarias de archivos](file_operations.md). 
3. **Vista previa de todo al instante**: descubra cómo obtener una vista previa de imágenes, escuchar archivos de audio, leer códigos e inspeccionar archivos PDF con una sola pulsación de tecla en el [Capítulo 4: Listadores y editores universales](viewers_and_editors.md). 
4. **Siga guías prácticas**: Consulte flujos de trabajo cotidianos y preguntas frecuentes en el [Capítulo 10: Soluciones prácticas y resolución de problemas](faq_howtos.md).

---

### ⚡ Pista B: ¿Migrar desde Total Commander / Double Commander?

*Toda la potencia y los reflejos del teclado que conoces, diseñados de forma nativa para macOS.* 

ATBCmder fue creado para llevar la experiencia auténtica de Commander a macOS moderno sin ejecutar X11 torpe, envoltorios de vino o puertos heredados sin mantenimiento: 

1. **Domine los atajos de matriz dual**: Revise nuestra guía de atajos completa comparando atajos nativos de macOS con teclas de función clásicas en el [Capítulo 9: Referencia maestra de atajos de teclado](keyboard_shortcuts.md).
2. **Aproveche las herramientas eléctricas avanzadas**: utilice la herramienta de cambio de nombre múltiple por lotes (`Ctrl+M`), la diferenciación de archivos en paralelo (`Meta+Shift+F12`), la sincronización de carpetas (`Shift+F12`) y la búsqueda avanzada en el [Capítulo 5: Herramientas eléctricas y automatización] (power_tools.md). 
3. **Conéctese a sistemas virtuales y remotos**: explore y edite directamente dentro de los archivos `.zip` y `.tar` con reempaquetado en vivo, o administre servidores remotos a través de SFTP, SMB y WebDAV en el [Capítulo 6: Red y sistemas de archivos virtuales] (network_and_vfs.md). 
4. **Supervisar el sistema y mantener el almacenamiento**: Use la cápsula de estado en tiempo real (`⌘⇧M`), el analizador de disco Treemap (`⌘⇧D`), el limpiador de sistema seguro (`⌘⇧C`) y el desinstalador profundo de aplicaciones (`⌘⇧U`) en el [Capítulo 7: Herramientas del sistema y mantenimiento](system_tools.md).
5. **Personalice y migre su configuración**: Reasigne comandos, configure la actualización automática y exporte su configuración XML en el [Capítulo 8: Preferencias y personalización](preferences_and_customization.md).

---

## Tabla maestra de contenidos

Explore el conjunto completo de documentación de ATBCmder:

### 🚀 [Capítulo 1: Fundamentos y configuración de macOS](getting_started.md)

Comprenda la filosofía del panel dual, explore la anatomía de la interfaz, configure los permisos de la zona de pruebas de la aplicación macOS a través del asistente de incorporación (`cm_GrantFilesystemAccess`), establezca anulaciones de idioma del sistema en más de 30 configuraciones regionales y adapte temas claros/oscuros.

### 🧭 [Capítulo 2: Navegación y pestañas de carpetas](navigation_and_tabs.md) 
Muévase sin esfuerzo a través de árboles de directorios usando rutas de navegación interactivas, saltos de teclado (`Ctrl+\`, `Backspace`), navegación por historial con trackpad con dos dedos, organización de múltiples pestañas con apertura de pestañas adyacentes y bloqueo de pestañas TC (`*`), conjuntos de espacios de trabajo favoritos de doble panel (`cm_SaveFavoriteTabs`), marcadores de lista activa de directorios (`Ctrl+D`), búsqueda rápida en pinyin chino, máscaras de archivos personalizadas (`Cmd+F10`/`Cmd+F11`) y modos de vista flexibles (breve, columnas completas, miniaturas, vista de árbol y vista de rama plana `Cmd+B`). 

### 📁 [Capítulo 3: Cola y operaciones diarias de archivos](file_operations.md) 
Realice operaciones de archivos rápidas y sólidas: copiar (`F5`), mover (`F6`), nueva carpeta (`F7`), eliminar a la papelera (`F8`), cambio rápido de nombre en línea (`F2`) y cálculo ergonómico del espacio en el directorio (`Alt+Shift+Return`). / `⌥⇧⏎`). Selecciones de atributos y comodines maestros, interoperabilidad de arrastrar y soltar, resolución de conflictos de colisiones, salvaguardias de preparación atómica contra la pérdida de datos, permisos octales de UNIX (`Alt+Enter`) y monitoreo de transferencia asincrónica a través de la cola de operaciones en segundo plano (`cm_OperationsPanel`). 

### 👁️ [Capítulo 4: Lister universal y editores integrados](viewers_and_editors.md) 
Inspeccione archivos sin iniciar software pesado de terceros. Utilice Vista rápida (`Ctrl+Q` / `Cmd+Q`) para obtener vistas previas en vivo del panel lateral y Universal Lister (`F3`) para documentos de Word, hojas de cálculo, bases de datos SQLite, cuadernos Jupyter, EPUB, código resaltado de sintaxis, inspección de bytes hexadecimales sin formato (`2`), imagen. anotaciones y marcas de agua (`F4`), lector de documentos PDF y reproductores multimedia de audio/vídeo integrados con reproducción de audio de fondo. Edite archivos directamente con el editor de texto integrado (`F4`) que presenta una moderna barra de herramientas de acción vectorial y protección de guardado atómico.

### ⚡ [Capítulo 5: Herramientas eléctricas y automatización](power_tools.md)

Automatice desafíos complejos de administración de archivos: cambio de nombre múltiple por lotes (`Ctrl+M`) con tokens y sustitución de expresiones regulares, diferenciación visual de archivos en paralelo (`Meta+Shift+F12`), sincronización de directorios bidireccional (`Shift+F12`), búsqueda avanzada de múltiples filtros (`Alt+F7`) con "Feed to Listbox", Spotlight & comandos semánticos de lenguaje natural (`/`), divisor y vinculador de archivos, verificación de suma de comprobación (MD5, SHA-256, CRC32), borrado seguro de múltiples pasadas (`cm_Wipe`) y terminal integrado (`Ctrl+J`).

### 🌐 [Capítulo 6: Red y sistemas de archivos virtuales](network_and_vfs.md)

Trate los servidores remotos y los archivos comprimidos como carpetas locales normales utilizando URI `vfs://` unificados. Navegue dentro de archivos `.zip`, `.tar` y `.7z` sin descomprimirlos, edite archivos en el lugar con reempaquetado en vivo automatizado, cree archivos cifrados (`Alt+F5`) y administre conexiones persistentes a través de FTP, SFTP (claves SSH), WebDAV, recursos compartidos de red SMB/Samba, Google Drive y almacenamiento en la nube de Dropbox.

### 🛠️ [Capítulo 7: Herramientas del sistema y mantenimiento](system_tools.md)
Supervise el rendimiento del sistema en tiempo real desde la cápsula de estado de la barra de herramientas o la consola de diagnóstico completa (`cm_SystemStatus`), analice el uso del almacenamiento con treemaps interactivos (`cm_DiskUsageAnalyzer`), limpie cachés, registros y artefactos de desarrollo de forma segura mediante análisis de riesgo en dos etapas (`cm_CleanSystem`) y realice una desinstalación profunda de aplicaciones eliminando restos huérfanos en `~/Library/` (`cm_UninstallApp`).

### ⚙️ [Capítulo 8: Preferencias y personalización](preferences_and_customization.md)

Configure ATBCmder para que coincida con su estilo de trabajo exacto. Busque y vincule teclas de acceso rápido primarias/secundarias con advertencias de conflictos en tiempo real, personalice las columnas de la tabla de archivos y las reglas de ajuste automático, ajuste la sensibilidad de actualización automática del observador de archivos, defina asociaciones de extensiones de archivos personalizadas y exporte/importe perfiles de configuración portátiles (`cm_ExportConfiguration`).

### ⌨️ [Capítulo 9: Referencia maestra de atajos de teclado](keyboard_shortcuts.md)

Guía de referencia completa de atajos de matriz dual que compara los atajos nativos de macOS (modificadores `Cmd`) con las teclas de función clásicas de Commander (`F1`-`F12`). Incluye instrucciones dedicadas para el comportamiento del modificador `Fn` del teclado Apple y la configuración de las "teclas de función estándar" de macOS.

### ❓ [Capítulo 10: Soluciones prácticas y resolución de problemas](faq_howtos.md)

Tutoriales prácticos paso a paso para tareas comunes del mundo real: sincronización de copias de seguridad de directorios, cambio de nombre por lotes de bibliotecas de fotografías de cámaras con marcas de tiempo, montaje de unidades NAS de red, actualización de archivos de configuración dentro de archivos remotos y diagnóstico de errores de permisos de entorno aislado de macOS o problemas de actualización automática.

### 📥 [Capítulo 11: Descarga e instalación](download.md)

Opciones de instalación para macOS 12.0+ Monterey hasta Sequoia. A partir de la v3.2.0, la edición de Mac App Store está dirigida a Apple Silicon (`arm64`) en macOS 13.0+, mientras que los instaladores DMG independientes separados `arm64` y `x86_64` (Intel) son compatibles con macOS 12.0+.


### 📋 [Notas de la versión](release_notes.md)

Registro cronológico completo de todas las versiones de ATBCmder: nuevas funciones, mejoras de rendimiento, compatibilidad de plataformas y corrección de errores.

---

### 🔒 [Apéndice: Política de privacidad y seguridad de datos](privacy_policy.md)

Nuestro compromiso fundamental con la privacidad del usuario: ATBCmder incluye cero seguimiento, cero registros telemétricos y cero análisis en segundo plano. Todas las operaciones con archivos, credenciales de red e índices de búsqueda permanecen estrictamente locales en su Mac. 

--- 

<div align="center"> 
<p>¿Listo para comenzar?</p> 
<p><strong><a href="getting_started.md">Continúe con el Capítulo 1: Fundamentos y configuración de macOS →ATB_HTML_00006__</strong></p> 
</div>
