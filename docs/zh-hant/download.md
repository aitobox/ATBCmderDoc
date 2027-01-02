# 第 11 章：軟體下載與安裝指南

感謝您對 ATBCmder 的關注與支援！ATBCmder 原生支援 **macOS**（`arm64` Apple Silicon 與 `x86_64` Intel）與 **Linux**（`x86_64` 與 `arm64` / `aarch64`）。請根據您的作業系統選擇下方對應的安裝指南。

---

## 1. macOS

> [!IMPORTANT]
> **系統與硬體架構要求（v3.2.0 起）**  
>
> - **Mac App Store 商店版**：自 **3.2.0 版本**起預設僅發佈 **Apple Silicon (`arm64`)** 版本，最低系統要求 **macOS 13.0 (Ventura) 及更高版本**（支援 macOS 13 Ventura、macOS 14 Sonoma、macOS 15 Sequoia 及更新系統）。  
> - **獨立 DMG 安裝包**：按晶片架構拆分為獨立的 **`arm64` DMG**（Apple Silicon）與 **`x86_64` DMG**（Intel）安裝包，均支援 **macOS 12.0 (Monterey) 及更高版本**。

> [!TIP]
> **90 天全功能免費試用（非訂閱）**  
> Mac App Store 商店版與獨立 DMG 安裝包均提供 **90 天全功能免費試用**，下載後無需立即付款、不自動扣費；滿意後再透過一次性買斷取得永久授權。

| 您的 Mac 配置 | 推薦安裝方式 | 最低系統要求 |
| :--- | :--- | :--- |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 13.0 及以上 | **Mac App Store 商店版**（首選）或 `macos-arm64` DMG | macOS 13.0（商店版）/ macOS 12.0（DMG） |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 12 (Monterey) | 獨立 **`macos-arm64` DMG** 安裝包 | macOS 12.0 |
| **Intel (`x86_64`)** + macOS 12.0 及以上 | 獨立 **`macos-x86_64` DMG** 安裝包 | macOS 12.0 |

*提示：不確定您的晶片或系統版本？點選螢幕左上角 ** > 關於本機** 即可檢視「晶片 / 處理器」和「macOS 版本」。*

### 1.1 Mac App Store 商店版（推薦）

對於使用 **Apple Silicon 晶片（M1 / M2 / M3 / M4）且執行 macOS 13.0 及更高版本**的使用者，這是最推薦的安裝方式。透過官方商店下載，可享受全自動後臺靜默更新、原生 macOS 應用沙盒安全保護以及最深度的系統級整合。

- **Mac App Store 官方下載**：[在 Mac App Store 中下載 ATBCmder](https://apps.apple.com/app/atbcmder/id6792398333)（自 v3.2.0 起僅支援 Apple Silicon `arm64` 與 macOS 13.0+）

*注意：如果您使用的是 **Intel (`x86_64`) Mac** 或系統版本為 **macOS 12 (Monterey)**（包括此前透過 App Store 安裝 3.1.0 及更早版本的老使用者），請透過下方的獨立 DMG 安裝包獲取 3.2.0 及後續版本。*

### 1.2 獨立 DMG 安裝包下載

若您使用 **Intel (`x86_64`) Mac**、系統版本為 **macOS 12 (Monterey)**，或偏好在 Mac App Store 之外直接下載獨立安裝包，請從下方任一管道取得與您 Mac 晶片架構對應的 DMG 安裝包（兩個架構版本均支援 **macOS 12.0 及更高版本**）：

- **GitHub Releases**: [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **下載鏡像站**: [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)
  - **`ATBCmder-<version>-macos-arm64.dmg`**：適用於 Apple Silicon (M1 / M2 / M3 / M4) 晶片 Mac（macOS 12.0+）
  - **`ATBCmder-<version>-macos-x86_64.dmg`**：適用於 Intel (`x86_64`) 晶片 Mac（macOS 12.0+）

*注意：透過 DMG 首次開啟應用時，macOS Gatekeeper 安全機制可能會提示需要您前往 **系統設定 > 隱私與安全性** 確認允許開啟應用。*

### 1.3 授予“完全磁碟訪問許可權”

ATBCmder 作為專業級雙面板檔案管理器，需要訪問並管理您的全盤檔案。為保證全部功能順暢執行，請按照以下步驟授予許可權：

1. 點選螢幕左上角 Apple 圖示（），開啟 **系統設定**（較早的 macOS 版本中為“系統偏好設定”）。
2. 在左側或主選單中找到並點選 **隱私與安全性**。
3. 向下滾動列表，點選進入 **完全磁碟訪問許可權**（Full Disk Access）。
4. 在應用列表中找到 **ATBCmder** 並開啟右側開關。若列表中未顯示，可點選下方的 **+** 號按鈕手動新增。
5. 系統將提示您輸入 Mac 登入密碼或輕觸 Touch ID 確認更改。

---

## 2. Linux

ATBCmder 原生支援 **Wayland** 與 **X11**（`QT_QPA_PLATFORM` 預設為 `wayland;xcb`），涵蓋 **`x86_64`**（`amd64`）與 **`arm64`**（`aarch64`）架構的 Linux 發行版：

- **`x86_64` (`amd64`)**：`glibc >= 2.28`、`libstdc++`（`GLIBCXX >= 3.4.25`）— Ubuntu 20.04+、Debian 10+、Fedora 36+、RHEL / AlmaLinux / Rocky Linux 8+、openSUSE Leap 15+、Arch Linux。
- **`arm64` (`aarch64`)**：`glibc >= 2.31`、`libstdc++`（`GLIBCXX >= 3.4.28`）— Ubuntu 20.04+、Debian 11+、Raspberry Pi OS Bullseye+、Fedora 36+、RHEL / AlmaLinux / Rocky Linux 9+、Arch Linux ARM。

### 2.1 透過官方軟體來源安裝（推薦）

從經過 GPG 簽署的官方軟體儲存庫安裝，可將 ATBCmder 整合進發行版內建的套件管理器，後續版本發佈時即可隨系統更新自動升級。

#### Ubuntu / Debian / Linux Mint / Deepin（`apt` — `amd64` 與 `arm64`）

1. 新增一次簽署金鑰與軟體來源設定：
   ```bash
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.gpg | sudo tee /usr/share/keyrings/atbcmder.gpg >/dev/null
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.sources | sudo tee /etc/apt/sources.list.d/atbcmder.sources >/dev/null
   ```

2. 安裝 ATBCmder：
   ```bash
   sudo apt update
   sudo apt install atbcmder
   ```

- **升級**：`sudo apt update && sudo apt install --only-upgrade atbcmder`
- **移除**：`sudo apt remove atbcmder`

#### Fedora / RHEL / Rocky Linux / AlmaLinux（`dnf` — `x86_64` 與 `aarch64`）

1. 新增軟體來源定義並安裝 ATBCmder（`dnf` 會在首次安裝時自動匯入並驗證 GPG 金鑰）：
   ```bash
   sudo curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.repo -o /etc/yum.repos.d/atbcmder.repo
   sudo dnf install atbcmder
   ```

- **升級**：`sudo dnf upgrade`
- **移除**：`sudo dnf remove atbcmder`

#### openSUSE（`zypper` — `x86_64` 與 `aarch64`）

1. 匯入簽署金鑰、新增軟體來源並安裝 ATBCmder：
   ```bash
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper addrepo -f https://aitobox.github.io/ATBCmder/atbcmder.repo
   sudo zypper refresh
   sudo zypper install atbcmder
   ```

- **升級**：`sudo zypper update atbcmder`
- **移除**：`sudo zypper remove atbcmder`

#### Arch Linux / Manjaro / EndeavourOS

- **從 Release `PKGBUILD` 直接建置安裝**（從 [GitHub Releases](https://github.com/aitobox/ATBCmder/releases) 下載 `PKGBUILD`）：
  ```bash
  makepkg -si
  ```

- **透過 AUR 助手安裝** *（待 `atbcmder-bin` 上架 AUR 後可用）*：
  ```bash
  yay -S atbcmder-bin    # 或：paru -S atbcmder-bin
  ```

- **移除**：`sudo pacman -R atbcmder-bin`

### 2.2 手動下載安裝包與可攜版執行

如果您需要離線安裝、不便新增外部軟體來源，或沒有 root 權限（可攜版 AppImage / `.tar.gz`），請從以下位址下載符合您發行版與 CPU 架構的安裝包：

- **GitHub Releases**: [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **下載鏡像站**: [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)

*（可透過 `uname -m` 查看本機架構：`x86_64` 對應 `amd64` / `x86_64`；`aarch64` 對應 `arm64` / `aarch64`。）*

1. **Debian / Ubuntu 本機 `.deb` 安裝包**（`x86_64` 或 `arm64`）：
   ```bash
   sudo apt update
   sudo apt install ./ATBCmder-<version>-linux-x86_64.deb    # ARM64 請使用 -linux-arm64.deb
   ```
   將套件 `atbcmder` 安裝至 `/opt/atbcmder`，並在 `/usr/bin/atbcmder` 建立指令入口與桌面應用啟動器圖示。

2. **Fedora / RHEL / openSUSE 本機 `.rpm` 安裝包**（`x86_64` 或 `arm64`）：
   ```bash
   # Fedora / RHEL / Rocky / AlmaLinux
   sudo dnf install ./ATBCmder-<version>-linux-x86_64.rpm    # ARM64 請使用 -linux-arm64.rpm

   # openSUSE（請先匯入 GPG 金鑰以通過 RPM 簽章驗證）
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper install ./ATBCmder-<version>-linux-x86_64.rpm    # ARM64 請使用 -linux-arm64.rpm
   ```
   *提示：建議優先使用 `dnf` 或 `zypper` 而非直接使用 `rpm -i`，以便自動解析並安裝桌面共用相依套件（如 `libxcb-cursor`、`mesa-libGL` 等）。*

3. **可攜版 AppImage**（`x86_64`，無需 root 權限）：
   ```bash
   chmod +x ATBCmder-<version>-linux-x86_64.AppImage
   ./ATBCmder-<version>-linux-x86_64.AppImage
   ```
   如果您的系統缺少 FUSE 2（`libfuse2` / `libfuse2t64`），可免 FUSE 直接解壓執行：
   ```bash
   ./ATBCmder-<version>-linux-x86_64.AppImage --appimage-extract-and-run
   ```

4. **可攜版二進位壓縮檔（`.tar.gz` — `x86_64` 與 `arm64`，無需 root 權限）**：
   ```bash
   tar -xzf ATBCmder-<version>-linux-x86_64.tar.gz    # 或 -linux-arm64.tar.gz
   ./ATBCmder-<version>-linux-x86_64/bin/atbcmder
   ```
   選用：將 `./bin/atbcmder` 符號連結至 `~/.local/bin/atbcmder`，並將 `atbcmder.desktop` / `atbcmder.svg` 複製到 `~/.local/share/`。

5. **驗證校驗碼與更新方式**：
   - 安裝前可使用隨附的 `.sha256` 校驗檔驗證任何下載包的完整性：
     ```bash
     sha256sum -c ATBCmder-<version>-linux-x86_64.tar.gz.sha256
     ```

   - **更新說明**：可攜版 `.AppImage` 與 `.tar.gz` 支援**應用程式內更新**（**說明 → 檢查更新**，透過 SHA-256 與 Ed25519 `.sig` 簽章驗證）。`.deb`、`.rpm` 與 AUR 安裝在應用程式內為**僅提醒更新**，可透過 `apt`、`dnf`、`zypper` 或 `makepkg`/AUR 平滑升級。

---

## 3. 發佈包命名規範指南

macOS 與 Linux 平台下所有可供下載的發佈包均統一採用 **`ATBCmder-<version>-<platform>-<arch>.<ext>`** 命名規範（Debian/RPM 內部中繼資料仍沿用套件名稱 `atbcmder`，因此 `sudo apt install atbcmder` 與 `sudo dnf install atbcmder` 等指令保持不變）。

| GitHub Releases 檔案名稱 | 適用平台 | 架構 | 格式 / 用途 |
|---|---|---|---|
| `ATBCmder-<ver>-macos-arm64.dmg` | macOS 12+ | Apple Silicon (`arm64`) | 獨立 macOS 磁碟映像安裝程式 |
| `ATBCmder-<ver>-macos-x86_64.dmg` | macOS 12+ | Intel (`x86_64`) | 獨立 macOS 磁碟映像安裝程式 |
| `ATBCmder-<ver>-macos-arm64.pkg` | macOS 13+ | Apple Silicon (`arm64`) | 已簽署的 Mac App Store PKG 安裝包（Apple Silicon） |
| `ATBCmder-<ver>-macos-universal.pkg` | macOS 12+ | Universal (`arm64` + `x86_64`) | 已簽署的 Mac App Store 通用架構 PKG 安裝包 |
| `ATBCmder-<ver>-linux-x86_64.AppImage` | Linux | `x86_64` | 單檔可攜版 AppImage |
| `ATBCmder-<ver>-linux-x86_64.tar.gz` | Linux | `x86_64` | 解壓即用可攜版封存檔 |
| `ATBCmder-<ver>-linux-arm64.tar.gz` | Linux | `arm64` / `aarch64` | 解壓即用可攜版封存檔 |
| `ATBCmder-<ver>-linux-x86_64.deb` | Debian / Ubuntu | `x86_64` (`amd64`) | 原生 `.deb` 套件（套件名稱：`atbcmder`） |
| `ATBCmder-<ver>-linux-arm64.deb` | Debian / Ubuntu | `arm64` (`aarch64`) | 原生 `.deb` 套件（套件名稱：`atbcmder`） |
| `ATBCmder-<ver>-linux-x86_64.rpm` | Fedora / RHEL / openSUSE | `x86_64` | 原生 `.rpm` 套件（套件名稱：`atbcmder`） |
| `ATBCmder-<ver>-linux-arm64.rpm` | Fedora / RHEL / openSUSE | `arm64` (`aarch64`) | 原生 `.rpm` 套件（套件名稱：`atbcmder`） |
| `PKGBUILD`, `.SRCINFO` | Arch Linux | `x86_64` | AUR / `makepkg` 建置配方（基於 `linux-x86_64.tar.gz`） |
| `*.sha256`, `*.sig`, `checksums.txt`, `latest.json` | 全部 | 全部 | 完整性校驗和、Ed25519 簽章及更新器清單 |
| `Packages`, `Packages.gz`, `Release`, `Release.gpg`, `InRelease`, `atbcmder.gpg`, `atbcmder.asc` | Linux (APT) | `amd64`, `arm64` | 經過 GPG 簽署的扁平 APT 儲存庫中繼資料（供 `apt` 自動讀取，手動下載使用者可忽略） |

> [!NOTE]
> **早期版本（`3.5.0` / `3.5.1` 及更早版本）** 使用了舊版檔案名稱，例如 `ATBCmder-3.5.0-arm64.dmg`、`ATBCmder-3.5.0-x86_64.AppImage`、`atbcmder_<ver>_amd64.deb` / `_arm64.deb` 以及 `atbcmder-<ver>-1.x86_64.rpm` / `.aarch64.rpm`。ATBCmder 內建更新器同時相容舊版與統一命名格式。
