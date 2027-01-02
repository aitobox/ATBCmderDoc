# Глава 11: Скачивание и установка

Благодарим вас за интерес к ATBCmder! ATBCmder доступен нативно для **macOS** (`arm64` Apple Silicon и `x86_64` Intel) и **Linux** (`x86_64` и `arm64` / `aarch64`). Выберите раздел ниже в соответствии с вашей операционной системой.

---

## 1. macOS

> [!IMPORTANT]
> **Требования к системе и архитектуре (с версии v3.2.0)**  
>
> - **Версия из Mac App Store**: Начиная с **v3.2.0**, выпуск в Mac App Store публикуется исключительно для **Apple Silicon (`arm64`)** и требует **macOS 13.0 (Ventura) или новее** (включая macOS 14 Sonoma и macOS 15 Sequoia).  
> - **Автономные установщики DMG**: Предоставляются в виде отдельных нативных пакетов **`arm64` DMG** (Apple Silicon) и **`x86_64` DMG** (Intel), оба поддерживают **macOS 12.0 (Monterey) или новее**.

> [!TIP]
> **90 дней полного бесплатного тестирования (без подписки)**  
> Как версия из Mac App Store, так и автономные установщики DMG включают **90-дневную полнофункциональную бесплатную пробную версию** без предоплаты и автосписаний — вы приобретаете бессрочную лицензию разовой покупкой, только если приложение вам понравится.

| Конфигурация вашего Mac | Рекомендуемый вариант | Минимальная ОС |
| :--- | :--- | :--- |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 13.0 или новее | **Mac App Store** (рекомендуется) или `macos-arm64` DMG | macOS 13.0 (App Store) / macOS 12.0 (DMG) |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 12 (Monterey) | Автономный **`macos-arm64` DMG** | macOS 12.0 |
| **Intel (`x86_64`)** + macOS 12.0 или новее | Автономный **`macos-x86_64` DMG** | macOS 12.0 |

*Совет: Не уверены, какой у вас чип или версия macOS? Нажмите ** > Об этом Mac** в левом верхнем углу экрана, чтобы проверить чип/процессор и версию macOS.*

### 1.1 Mac App Store (рекомендуется)

Это рекомендуемый способ установки для **Mac с Apple Silicon (M1 / M2 / M3 / M4) под управлением macOS 13.0 или новее**. Загрузка через официальный Mac App Store гарантирует автоматические обновления, встроенную защиту песочницы macOS и тесную интеграцию с системой.

- **Mac App Store**: [Загрузите ATBCmder в Mac App Store](https://apps.apple.com/app/atbcmder/id6792398333) *(с v3.2.0: только Apple Silicon `arm64` и macOS 13.0+)*

*Примечание: Если вы используете **Mac с Intel (`x86_64`)** или **macOS 12 (Monterey)** — включая действующих пользователей Mac App Store с версией v3.1.0 или ниже, желающих обновиться до v3.2.0+ — пожалуйста, скачайте соответствующий автономный пакет DMG ниже.*

### 1.2 Автономный установщик DMG

Если вы используете **Mac с Intel (`x86_64`)**, **macOS 12 (Monterey)** или предпочитаете прямую загрузку вне Mac App Store, скачайте образ DMG для архитектуры вашего Mac из любого канала ниже (оба поддерживают **macOS 12.0 или новее**):

- **GitHub Releases**: [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **Зеркало загрузки**: [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)
  - **`ATBCmder-<version>-macos-arm64.dmg`**: Для Mac с Apple Silicon (M1 / M2 / M3 / M4, macOS 12.0+)
  - **`ATBCmder-<version>-macos-x86_64.dmg`**: Для Mac с Intel (`x86_64`, macOS 12.0+)

*Примечание: При установке через DMG система macOS Gatekeeper может попросить вас подтвердить запуск приложения в разделе **Системные настройки > Конфиденциальность и безопасность** при первом открытии.*

### 1.3 Предоставить полный доступ к диску

ATBCmder — это инструмент управления файлами, требующий от пользователя явных разрешений на управление дисками. Пожалуйста, выполните следующие действия: 

1. Нажмите значок Apple в верхнем левом углу экрана и выберите **Системные настройки** (или «Системные настройки» в старых версиях macOS). 
2. Перейдите к **Конфиденциальность и безопасность** в левом или правом меню. 
3. Прокрутите вниз и выберите **Полный доступ к диску**. 
4. Найдите приложение (**ATBCmder**) в списке и включите его, переключив переключатель. Если приложения нет в списке, нажмите кнопку **+** внизу, чтобы добавить его вручную. 
5. Система попросит вас ввести пароль для входа в Mac или использовать Touch ID для подтверждения изменений.

---

## 2. Linux

ATBCmder нативно работает в **Wayland** и **X11** (`QT_QPA_PLATFORM` по умолчанию использует `wayland;xcb`) на дистрибутивах Linux для архитектур **`x86_64`** (`amd64`) и **`arm64`** (`aarch64`):

- **`x86_64` (`amd64`)**: `glibc >= 2.28`, `libstdc++` (`GLIBCXX >= 3.4.25`) — Ubuntu 20.04+, Debian 10+, Fedora 36+, RHEL / AlmaLinux / Rocky Linux 8+, openSUSE Leap 15+, Arch Linux.
- **`arm64` (`aarch64`)**: `glibc >= 2.31`, `libstdc++` (`GLIBCXX >= 3.4.28`) — Ubuntu 20.04+, Debian 11+, Raspberry Pi OS Bullseye+, Fedora 36+, RHEL / AlmaLinux / Rocky Linux 9+, Arch Linux ARM.

### 2.1 Установка из официальных репозиториев (рекомендуется)

Установка из наших репозиториев с GPG-подписью интегрирует ATBCmder с пакетным менеджером вашего дистрибутива, благодаря чему последующие выпуски будут обновляться автоматически вместе с системой.

#### Ubuntu / Debian / Linux Mint / Deepin (`apt` — `amd64` и `arm64`)

1. Один раз добавьте ключ подписи и источник репозитория:
   ```bash
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.gpg | sudo tee /usr/share/keyrings/atbcmder.gpg >/dev/null
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.sources | sudo tee /etc/apt/sources.list.d/atbcmder.sources >/dev/null
   ```

2. Установите ATBCmder:
   ```bash
   sudo apt update
   sudo apt install atbcmder
   ```

- **Обновление**: `sudo apt update && sudo apt install --only-upgrade atbcmder`
- **Удаление**: `sudo apt remove atbcmder`

#### Fedora / RHEL / Rocky Linux / AlmaLinux (`dnf` — `x86_64` и `aarch64`)

1. Добавьте описание репозитория и установите ATBCmder (`dnf` автоматически импортирует и проверит GPG-ключ при первой установке):
   ```bash
   sudo curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.repo -o /etc/yum.repos.d/atbcmder.repo
   sudo dnf install atbcmder
   ```

- **Обновление**: `sudo dnf upgrade`
- **Удаление**: `sudo dnf remove atbcmder`

#### openSUSE (`zypper` — `x86_64` и `aarch64`)

1. Импортируйте ключ подписи, добавьте репозиторий и установите ATBCmder:
   ```bash
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper addrepo -f https://aitobox.github.io/ATBCmder/atbcmder.repo
   sudo zypper refresh
   sudo zypper install atbcmder
   ```

- **Обновление**: `sudo zypper update atbcmder`
- **Удаление**: `sudo zypper remove atbcmder`

#### Arch Linux / Manjaro / EndeavourOS

- **Сборка напрямую из релизного `PKGBUILD`** (скачайте `PKGBUILD` со страницы [GitHub Releases](https://github.com/aitobox/ATBCmder/releases)):
  ```bash
  makepkg -si
  ```

- **Через AUR-помощник** *(как только `atbcmder-bin` будет опубликован в AUR)*:
  ```bash
  yay -S atbcmder-bin    # или: paru -S atbcmder-bin
  ```

- **Удаление**: `sudo pacman -R atbcmder-bin`

### 2.2 Ручная загрузка и установка пакетов

Если вы предпочитаете офлайн-установку, не можете добавлять внешние репозитории или не имеете прав root (портативный AppImage / `.tar.gz`), скачайте пакет для вашего дистрибутива и архитектуры ЦП по ссылкам:

- **GitHub Releases**: [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **Зеркало загрузки**: [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)

*(Узнать архитектуру можно командой `uname -m`: `x86_64` соответствует `amd64` / `x86_64`; `aarch64` соответствует `arm64` / `aarch64`.)*

1. **Локальный `.deb`-пакет для Debian / Ubuntu** (`x86_64` или `arm64`):
   ```bash
   sudo apt update
   sudo apt install ./ATBCmder-<version>-linux-x86_64.deb    # или -linux-arm64.deb на ARM64
   ```
   Устанавливает пакет `atbcmder` в `/opt/atbcmder`, добавляет команду `/usr/bin/atbcmder` и регистрирует ярлык рабочего стола.

2. **Локальный `.rpm`-пакет для Fedora / RHEL / openSUSE** (`x86_64` или `arm64`):
   ```bash
   # Fedora / RHEL / Rocky / AlmaLinux
   sudo dnf install ./ATBCmder-<version>-linux-x86_64.rpm    # или -linux-arm64.rpm на ARM64

   # openSUSE (сначала импортируйте GPG-ключ для проверки подписанного RPM)
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper install ./ATBCmder-<version>-linux-x86_64.rpm    # или -linux-arm64.rpm на ARM64
   ```
   *Совет: Используйте `dnf` или `zypper` вместо прямого `rpm -i`, чтобы общие зависимости рабочего стола (`libxcb-cursor`, `mesa-libGL` и др.) разрешались автоматически.*

3. **Портативный AppImage** (`x86_64`, права root не требуются):
   ```bash
   chmod +x ATBCmder-<version>-linux-x86_64.AppImage
   ./ATBCmder-<version>-linux-x86_64.AppImage
   ```
   Если в вашей системе отсутствует FUSE 2 (`libfuse2` / `libfuse2t64`), запустите без FUSE:
   ```bash
   ./ATBCmder-<version>-linux-x86_64.AppImage --appimage-extract-and-run
   ```

4. **Портативный бинарный архив (`.tar.gz` — `x86_64` и `arm64`, права root не требуются)**:
   ```bash
   tar -xzf ATBCmder-<version>-linux-x86_64.tar.gz    # или -linux-arm64.tar.gz
   ./ATBCmder-<version>-linux-x86_64/bin/atbcmder
   ```
   Необязательно: создайте символическую ссылку `./bin/atbcmder` в `~/.local/bin/atbcmder` и скопируйте `atbcmder.desktop` / `atbcmder.svg` в `~/.local/share/`.

5. **Проверка контрольных сумм и обновления**:
   - Проверьте любой загруженный пакет перед установкой с помощью соответствующего файла `.sha256`:
     ```bash
     sha256sum -c ATBCmder-<version>-linux-x86_64.tar.gz.sha256
     ```

   - **Обновления**: Портативные сборки `.AppImage` и `.tar.gz` поддерживают **внутрипрограммные обновления** (**Справка → Проверить обновления** с проверкой SHA-256 и подписи Ed25519 `.sig`). Установки из `.deb`, `.rpm` и AUR работают внутри приложения **только в режиме уведомлений** и штатно обновляются через `apt`, `dnf`, `zypper` или `makepkg`/AUR.

---

## 3. Руководство по именованию релизных пакетов

Все загружаемые релизные пакеты для macOS и Linux следуют единой схеме **`ATBCmder-<version>-<platform>-<arch>.<ext>`** (при этом во внутренних метаданных Debian/RPM по-прежнему используется имя пакета `atbcmder`, поэтому команды вроде `sudo apt install atbcmder` и `sudo dnf install atbcmder` остаются без изменений).

| Имя файла на GitHub Releases | Платформа | Архитектура | Формат / Назначение |
|---|---|---|---|
| `ATBCmder-<ver>-macos-arm64.dmg` | macOS 12+ | Apple Silicon (`arm64`) | Автономный установщик образа диска macOS |
| `ATBCmder-<ver>-macos-x86_64.dmg` | macOS 12+ | Intel (`x86_64`) | Автономный установщик образа диска macOS |
| `ATBCmder-<ver>-macos-arm64.pkg` | macOS 13+ | Apple Silicon (`arm64`) | Подписанный PKG для Mac App Store (Apple Silicon) |
| `ATBCmder-<ver>-macos-universal.pkg` | macOS 12+ | Universal (`arm64` + `x86_64`) | Подписанный универсальный PKG для Mac App Store |
| `ATBCmder-<ver>-linux-x86_64.AppImage` | Linux | `x86_64` | Портативный однофайловый AppImage |
| `ATBCmder-<ver>-linux-x86_64.tar.gz` | Linux | `x86_64` | Портативный архив формата «распакуй и запускай» |
| `ATBCmder-<ver>-linux-arm64.tar.gz` | Linux | `arm64` / `aarch64` | Портативный архив формата «распакуй и запускай» |
| `ATBCmder-<ver>-linux-x86_64.deb` | Debian / Ubuntu | `x86_64` (`amd64`) | Нативный `.deb`-пакет (имя пакета: `atbcmder`) |
| `ATBCmder-<ver>-linux-arm64.deb` | Debian / Ubuntu | `arm64` (`aarch64`) | Нативный `.deb`-пакет (имя пакета: `atbcmder`) |
| `ATBCmder-<ver>-linux-x86_64.rpm` | Fedora / RHEL / openSUSE | `x86_64` | Нативный `.rpm`-пакет (имя пакета: `atbcmder`) |
| `ATBCmder-<ver>-linux-arm64.rpm` | Fedora / RHEL / openSUSE | `arm64` (`aarch64`) | Нативный `.rpm`-пакет (имя пакета: `atbcmder`) |
| `PKGBUILD`, `.SRCINFO` | Arch Linux | `x86_64` | Рецепт сборки AUR / `makepkg` (использует `linux-x86_64.tar.gz`) |
| `*.sha256`, `*.sig`, `checksums.txt`, `latest.json` | Все | Все | Контрольные суммы целостности, подписи Ed25519 и манифест обновления |
| `Packages`, `Packages.gz`, `Release`, `Release.gpg`, `InRelease`, `atbcmder.gpg`, `atbcmder.asc` | Linux (APT) | `amd64`, `arm64` | Метаданные плоского APT-репозитория с GPG-подписью (используются `apt` автоматически; при ручной загрузке можно игнорировать) |

> [!NOTE]
> **В более ранних выпусках (`3.5.0` / `3.5.1` и старше)** использовались старые имена файлов, такие как `ATBCmder-3.5.0-arm64.dmg`, `ATBCmder-3.5.0-x86_64.AppImage`, `atbcmder_<ver>_amd64.deb` / `_arm64.deb` и `atbcmder-<ver>-1.x86_64.rpm` / `.aarch64.rpm`. Встроенная система обновлений ATBCmder принимает как старые, так и унифицированные имена файлов.
