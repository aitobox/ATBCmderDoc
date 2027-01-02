# 第 11 章：软件下载与安装指南

感谢您对 ATBCmder 的关注与支持！ATBCmder 原生支持 **macOS**（`arm64` Apple Silicon 与 `x86_64` Intel）和 **Linux**（`x86_64` 与 `arm64` / `aarch64`）。请根据您的操作系统选择下方对应的安装指南。

---

## 1. macOS

> [!IMPORTANT]
> **系统与硬件架构要求（v3.2.0 起）**  
>
> - **Mac App Store 商店版**：自 **3.2.0 版本**起默认仅发布 **Apple Silicon (`arm64`)** 版本，最低系统要求 **macOS 13.0 (Ventura) 及更高版本**（支持 macOS 13 Ventura、macOS 14 Sonoma、macOS 15 Sequoia 及更新系统）。  
> - **独立 DMG 安装包**：按芯片架构拆分为独立的 **`arm64` DMG**（Apple Silicon）与 **`x86_64` DMG**（Intel）安装包，均支持 **macOS 12.0 (Monterey) 及更高版本**。

> [!TIP]
> **90 天全功能免费试用（非订阅）**  
> Mac App Store 商店版与独立 DMG 安装包均提供 **90 天全功能免费试用**，下载后无需立刻付款、不自动扣费；满意后再通过一次性买断获得永久授权。

| 您的 Mac 配置 | 推荐安装方式 | 最低系统要求 |
| :--- | :--- | :--- |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 13.0 及以上 | **Mac App Store 商店版**（首选）或 `macos-arm64` DMG | macOS 13.0（商店版）/ macOS 12.0（DMG） |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 12 (Monterey) | 独立 **`macos-arm64` DMG** 安装包 | macOS 12.0 |
| **Intel (`x86_64`)** + macOS 12.0 及以上 | 独立 **`macos-x86_64` DMG** 安装包 | macOS 12.0 |

*提示：不确定您的芯片或系统版本？点击屏幕左上角 ** > 关于本机** 即可查看“芯片 / 处理器”和“macOS 版本”。*

### 1.1 Mac App Store 商店版（推荐）

对于使用 **Apple Silicon 芯片（M1 / M2 / M3 / M4）且运行 macOS 13.0 及更高版本**的用户，这是最推荐的安装方式。通过官方商店下载，可享受全自动后台静默更新、原生 macOS 应用沙盒安全保护以及最深度的系统级整合。

- **Mac App Store 官方下载**：[在 Mac App Store 中下载 ATBCmder](https://apps.apple.com/app/atbcmder/id6792398333)（自 v3.2.0 起仅支持 Apple Silicon `arm64` 与 macOS 13.0+）

*注意：如果您使用的是 **Intel (`x86_64`) Mac** 或系统版本为 **macOS 12 (Monterey)**（包括此前通过 App Store 安装 3.1.0 及更早版本的老用户），请通过下方的独立 DMG 安装包获取 3.2.0 及后续版本。*

### 1.2 独立 DMG 安装包下载

若您使用 **Intel (`x86_64`) Mac**、系统版本为 **macOS 12 (Monterey)**，或偏好在 Mac App Store 之外直接下载独立安装包，请从下方任一渠道获取与您 Mac 芯片架构对应的 DMG 安装包（两个架构版本均支持 **macOS 12.0 及更高版本**）：

- **GitHub Releases**: [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **下载镜像站**: [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)
  - **`ATBCmder-<version>-macos-arm64.dmg`**：适用于 Apple Silicon (M1 / M2 / M3 / M4) 芯片 Mac（macOS 12.0+）
  - **`ATBCmder-<version>-macos-x86_64.dmg`**：适用于 Intel (`x86_64`) 芯片 Mac（macOS 12.0+）

*注意：通过 DMG 首次打开应用时，macOS Gatekeeper 安全机制可能会提示需要您前往 **系统设置 > 隐私与安全性** 确认允许打开应用。*

### 1.3 授予“完全磁盘访问权限”

ATBCmder 作为专业级双面板文件管理器，需要访问并管理您的全盘文件。为保证全部功能顺畅运行，请按照以下步骤授予权限：

1. 点击屏幕左上角 Apple 图标（），打开 **系统设置**（较早的 macOS 版本中为“系统偏好设置”）。
2. 在左侧或主菜单中找到并点击 **隐私与安全性**。
3. 向下滚动列表，点击进入 **完全磁盘访问权限**（Full Disk Access）。
4. 在应用列表中找到 **ATBCmder** 并打开右侧开关。若列表中未显示，可点击下方的 **+** 号按钮手动添加。
5. 系统将提示您输入 Mac 登录密码或轻触 Touch ID 确认更改。

---

## 2. Linux

ATBCmder 原生支持 **Wayland** 与 **X11**（`QT_QPA_PLATFORM` 默认为 `wayland;xcb`），覆盖 **`x86_64`**（`amd64`）与 **`arm64`**（`aarch64`）架构的 Linux 发行版：

- **`x86_64` (`amd64`)**：`glibc >= 2.28`、`libstdc++`（`GLIBCXX >= 3.4.25`）— Ubuntu 20.04+、Debian 10+、Fedora 36+、RHEL / AlmaLinux / Rocky Linux 8+、openSUSE Leap 15+、Arch Linux。
- **`arm64` (`aarch64`)**：`glibc >= 2.31`、`libstdc++`（`GLIBCXX >= 3.4.28`）— Ubuntu 20.04+、Debian 11+、Raspberry Pi OS Bullseye+、Fedora 36+、RHEL / AlmaLinux / Rocky Linux 9+、Arch Linux ARM。

### 2.1 通过官方软件源安装（推荐）

从经过 GPG 签名的官方软件仓库安装，可将 ATBCmder 接入发行版自带的包管理器，后续版本发布时即可随系统更新自动升级。

#### Ubuntu / Debian / Linux Mint / Deepin（`apt` — `amd64` 与 `arm64`）

1. 添加一次签名密钥与软件源配置：
   ```bash
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.gpg | sudo tee /usr/share/keyrings/atbcmder.gpg >/dev/null
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.sources | sudo tee /etc/apt/sources.list.d/atbcmder.sources >/dev/null
   ```

2. 安装 ATBCmder：
   ```bash
   sudo apt update
   sudo apt install atbcmder
   ```

- **升级**：`sudo apt update && sudo apt install --only-upgrade atbcmder`
- **卸载**：`sudo apt remove atbcmder`

#### Fedora / RHEL / Rocky Linux / AlmaLinux（`dnf` — `x86_64` 与 `aarch64`）

1. 添加软件源定义并安装 ATBCmder（`dnf` 会在首次安装时自动导入并校验 GPG 密钥）：
   ```bash
   sudo curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.repo -o /etc/yum.repos.d/atbcmder.repo
   sudo dnf install atbcmder
   ```

- **升级**：`sudo dnf upgrade`
- **卸载**：`sudo dnf remove atbcmder`

#### openSUSE（`zypper` — `x86_64` 与 `aarch64`）

1. 导入签名密钥、添加软件源并安装 ATBCmder：
   ```bash
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper addrepo -f https://aitobox.github.io/ATBCmder/atbcmder.repo
   sudo zypper refresh
   sudo zypper install atbcmder
   ```

- **升级**：`sudo zypper update atbcmder`
- **卸载**：`sudo zypper remove atbcmder`

#### Arch Linux / Manjaro / EndeavourOS

- **从 Release `PKGBUILD` 直接构建安装**（从 [GitHub Releases](https://github.com/aitobox/ATBCmder/releases) 下载 `PKGBUILD`）：
  ```bash
  makepkg -si
  ```

- **通过 AUR 助手安装** *（待 `atbcmder-bin` 上线 AUR 后可用）*：
  ```bash
  yay -S atbcmder-bin    # 或：paru -S atbcmder-bin
  ```

- **卸载**：`sudo pacman -R atbcmder-bin`

### 2.2 手动下载安装包与便携版运行

如果您需要离线安装、不便添加外部软件源，或没有 root 权限（便携版 AppImage / `.tar.gz`），请从以下地址下载匹配您发行版与 CPU 架构的安装包：

- **GitHub Releases**: [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **下载镜像站**: [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)

*（可通过 `uname -m` 查看本机架构：`x86_64` 对应 `amd64` / `x86_64`；`aarch64` 对应 `arm64` / `aarch64`。）*

1. **Debian / Ubuntu 本地 `.deb` 安装包**（`x86_64` 或 `arm64`）：
   ```bash
   sudo apt update
   sudo apt install ./ATBCmder-<version>-linux-x86_64.deb    # ARM64 请使用 -linux-arm64.deb
   ```
   将软件包 `atbcmder` 安装至 `/opt/atbcmder`，并在 `/usr/bin/atbcmder` 创建命令入口与桌面应用启动器图标。

2. **Fedora / RHEL / openSUSE 本地 `.rpm` 安装包**（`x86_64` 或 `arm64`）：
   ```bash
   # Fedora / RHEL / Rocky / AlmaLinux
   sudo dnf install ./ATBCmder-<version>-linux-x86_64.rpm    # ARM64 请使用 -linux-arm64.rpm

   # openSUSE（请先导入 GPG 密钥以通过 RPM 签名校验）
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper install ./ATBCmder-<version>-linux-x86_64.rpm    # ARM64 请使用 -linux-arm64.rpm
   ```
   *提示：建议优先使用 `dnf` 或 `zypper` 而非直接使用 `rpm -i`，以便自动解析并安装桌面共享依赖（如 `libxcb-cursor`、`mesa-libGL` 等）。*

3. **便携版 AppImage**（`x86_64`，无需 root 权限）：
   ```bash
   chmod +x ATBCmder-<version>-linux-x86_64.AppImage
   ./ATBCmder-<version>-linux-x86_64.AppImage
   ```
   如果您的系统缺少 FUSE 2（`libfuse2` / `libfuse2t64`），可免 FUSE 直接解压运行：
   ```bash
   ./ATBCmder-<version>-linux-x86_64.AppImage --appimage-extract-and-run
   ```

4. **便携版二进制压缩包（`.tar.gz` — `x86_64` 与 `arm64`，无需 root 权限）**：
   ```bash
   tar -xzf ATBCmder-<version>-linux-x86_64.tar.gz    # 或 -linux-arm64.tar.gz
   ./ATBCmder-<version>-linux-x86_64/bin/atbcmder
   ```
   可选：将 `./bin/atbcmder` 软链接至 `~/.local/bin/atbcmder`，并将 `atbcmder.desktop` / `atbcmder.svg` 复制到 `~/.local/share/`。

5. **校验哈希与更新方式**：
   - 安装前可使用随附的 `.sha256` 校验文件验证任意下载包的完整性：
     ```bash
     sha256sum -c ATBCmder-<version>-linux-x86_64.tar.gz.sha256
     ```

   - **更新说明**：便携版 `.AppImage` 与 `.tar.gz` 支持**应用内更新**（**帮助 → 检查更新**，通过 SHA-256 与 Ed25519 `.sig` 签名校验）。`.deb`、`.rpm` 与 AUR 安装在应用内为**仅提醒更新**，可通过 `apt`、`dnf`、`zypper` 或 `makepkg`/AUR 平滑升级。

---

## 3. 发布包命名规范指南

macOS 与 Linux 平台下所有可供下载的发布包均统一采用 **`ATBCmder-<version>-<platform>-<arch>.<ext>`** 命名规范（Debian/RPM 内部元数据仍沿用软件包名 `atbcmder`，因此 `sudo apt install atbcmder` 与 `sudo dnf install atbcmder` 等命令保持不变）。

| GitHub Releases 文件名 | 适用平台 | 架构 | 格式 / 用途 |
|---|---|---|---|
| `ATBCmder-<ver>-macos-arm64.dmg` | macOS 12+ | Apple Silicon (`arm64`) | 独立 macOS 磁盘映像安装程序 |
| `ATBCmder-<ver>-macos-x86_64.dmg` | macOS 12+ | Intel (`x86_64`) | 独立 macOS 磁盘映像安装程序 |
| `ATBCmder-<ver>-macos-arm64.pkg` | macOS 13+ | Apple Silicon (`arm64`) | 已签名的 Mac App Store PKG 安装包（Apple Silicon） |
| `ATBCmder-<ver>-macos-universal.pkg` | macOS 12+ | Universal (`arm64` + `x86_64`) | 已签名的 Mac App Store 通用架构 PKG 安装包 |
| `ATBCmder-<ver>-linux-x86_64.AppImage` | Linux | `x86_64` | 单文件便携版 AppImage |
| `ATBCmder-<ver>-linux-x86_64.tar.gz` | Linux | `x86_64` | 解压即用便携版归档 |
| `ATBCmder-<ver>-linux-arm64.tar.gz` | Linux | `arm64` / `aarch64` | 解压即用便携版归档 |
| `ATBCmder-<ver>-linux-x86_64.deb` | Debian / Ubuntu | `x86_64` (`amd64`) | 原生 `.deb` 软件包（软件包名：`atbcmder`） |
| `ATBCmder-<ver>-linux-arm64.deb` | Debian / Ubuntu | `arm64` (`aarch64`) | 原生 `.deb` 软件包（软件包名：`atbcmder`） |
| `ATBCmder-<ver>-linux-x86_64.rpm` | Fedora / RHEL / openSUSE | `x86_64` | 原生 `.rpm` 软件包（软件包名：`atbcmder`） |
| `ATBCmder-<ver>-linux-arm64.rpm` | Fedora / RHEL / openSUSE | `arm64` (`aarch64`) | 原生 `.rpm` 软件包（软件包名：`atbcmder`） |
| `PKGBUILD`, `.SRCINFO` | Arch Linux | `x86_64` | AUR / `makepkg` 构建配方（基于 `linux-x86_64.tar.gz`） |
| `*.sha256`, `*.sig`, `checksums.txt`, `latest.json` | 全部 | 全部 | 完整性校验和、Ed25519 签名及更新器清单 |
| `Packages`, `Packages.gz`, `Release`, `Release.gpg`, `InRelease`, `atbcmder.gpg`, `atbcmder.asc` | Linux (APT) | `amd64`, `arm64` | 经过 GPG 签名的扁平 APT 仓库元数据（供 `apt` 自动读取，手动下载用户可忽略） |

> [!NOTE]
> **早期版本（`3.5.0` / `3.5.1` 及更早版本）** 使用了旧版文件名，例如 `ATBCmder-3.5.0-arm64.dmg`、`ATBCmder-3.5.0-x86_64.AppImage`、`atbcmder_<ver>_amd64.deb` / `_arm64.deb` 以及 `atbcmder-<ver>-1.x86_64.rpm` / `.aarch64.rpm`。ATBCmder 内置更新器同时兼容旧版与统一命名格式。
