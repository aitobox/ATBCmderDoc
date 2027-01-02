# 第11章：ダウンロードとインストール

ATBCmder にご興味をお持ちいただきありがとうございます。ATBCmder は **macOS**（`arm64` Apple Silicon および `x86_64` Intel）と **Linux**（`x86_64` および `arm64` / `aarch64`）にネイティブ対応しています。ご利用の OS に合わせて以下のセクションをご覧ください。

---

## 1. macOS

> [!IMPORTANT]
> **システムとアーキテクチャの要件（v3.2.0 以降）**  
>
> - **Mac App Store 版**：**v3.2.0** 以降、デフォルトで **Apple Silicon (`arm64`)** 専用となり、最低システム要件は **macOS 13.0 (Ventura) 以降**（macOS 14 Sonoma、macOS 15 Sequoia などに対応）となります。  
> - **スタンドアロン DMG インストーラー**：チップ別に独立した **`arm64` DMG**（Apple Silicon）と **`x86_64` DMG**（Intel）パッケージを提供しており、どちらも **macOS 12.0 (Monterey) 以降**に対応しています。

> [!TIP]
> **90 日間フル機能無料試用（サブスクリプション不要）**  
> Mac App Store 版およびスタンドアロン DMG インストーラーのいずれも、**90 日間のフル機能無料試用**が含まれています。ダウンロード時の事前決済や自動課金はなく、気に入った場合のみ買い切りで永久ライセンスをご購入いただけます。

| ご利用の Mac 環境 | 推奨インストール方法 | 最低システム要件 |
| :--- | :--- | :--- |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 13.0 以降 | **Mac App Store 版**（推奨）または `macos-arm64` DMG | macOS 13.0（App Store）/ macOS 12.0（DMG） |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 12 (Monterey) | スタンドアロン **`macos-arm64` DMG** | macOS 12.0 |
| **Intel (`x86_64`)** + macOS 12.0 以降 | スタンドアロン **`macos-x86_64` DMG** | macOS 12.0 |

*ヒント：チップや macOS バージョンが不明な場合は、画面左上の ** > この Mac について** から「チップ／プロセッサ」と「macOS バージョン」をご確認ください。*

### 1.1 Mac App Store (推奨)

**Apple Silicon (M1 / M2 / M3 / M4) 搭載で macOS 13.0 以降**をご利用の方に最もおすすめの方法です。公式 Mac App Store からダウンロードすると、シームレスな自動更新、ネイティブ macOS サンドボックス保護、最適なシステム統合をご利用いただけます。

- **Mac App Store**: [Mac App Store で ATBCmder をダウンロード](https://apps.apple.com/app/atbcmder/id6792398333)（v3.2.0 以降は Apple Silicon `arm64`・macOS 13.0 以降のみ対応）

*注意：**Intel (`x86_64`) Mac** または **macOS 12 (Monterey)** をお使いの場合（以前に App Store から v3.1.0 以前をインストール済みの方を含む）は、下記のスタンドアロン DMG から v3.2.0 以降をインストールしてください。*

### 1.2 スタンドアロン DMG インストーラー

**Intel (`x86_64`) Mac** や **macOS 12 (Monterey)** をお使いの場合、または Mac App Store 以外の直接ダウンロードをご希望の場合は、以下のいずれかの配布元からお使いの Mac アーキテクチャに合った DMG をダウンロードしてください（どちらも **macOS 12.0 以降**に対応しています）。

- **GitHub Releases**: [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **ダウンロードミラー**: [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)
  - **`ATBCmder-<version>-macos-arm64.dmg`**：Apple Silicon (M1 / M2 / M3 / M4) 搭載 Mac 向け（macOS 12.0 以降）
  - **`ATBCmder-<version>-macos-x86_64.dmg`**：Intel (`x86_64`) 搭載 Mac 向け（macOS 12.0 以降）

*注意：DMG 経由でインストールした場合、初回起動時に macOS の Gatekeeper により **システム設定 > プライバシーとセキュリティ** でアプリの起動許可を求められることがあります。*

### 1.3 フルディスクアクセスを許可する

ATBCmder はファイル管理ツールであり、ユーザーからの明示的なディスク管理権限が必要です。 次の手順に従ってください。 

1. 画面の左上隅にある Apple アイコンをクリックし、**システム設定** (古い macOS バージョンでは「システム環境設定」) を選択します。 
2. 左側または右側のメニューで [**プライバシーとセキュリティ**] に移動します。 
3. 下にスクロールして、**フルディスクアクセス**を選択します。 
4. リストでアプリケーション (**ATBCmder**) を見つけ、スイッチを切り替えてオンにします。 アプリケーションがリストにない場合は、下部にある **+** ボタンをクリックして手動で追加します。 
5. システムは、Mac ログイン パスワードを入力するか、Touch ID を使用して変更を確認するように求めます。

---

## 2. Linux

ATBCmder は **`x86_64`**（`amd64`）および **`arm64`**（`aarch64`）の Linux ディストリビューションにおいて、**Wayland** と **X11** の両方でネイティブ動作します（`QT_QPA_PLATFORM` のデフォルトは `wayland;xcb`）：

- **`x86_64` (`amd64`)**：`glibc >= 2.28`、`libstdc++`（`GLIBCXX >= 3.4.25`）— Ubuntu 20.04+、Debian 10+、Fedora 36+、RHEL / AlmaLinux / Rocky Linux 8+、openSUSE Leap 15+、Arch Linux。
- **`arm64` (`aarch64`)**：`glibc >= 2.31`、`libstdc++`（`GLIBCXX >= 3.4.28`）— Ubuntu 20.04+、Debian 11+、Raspberry Pi OS Bullseye+、Fedora 36+、RHEL / AlmaLinux / Rocky Linux 9+、Arch Linux ARM。

### 2.1 公式パッケージリポジトリからインストール（推奨）

GPG 署名付きの公式リポジトリからインストールすると、ディストリビューションのパッケージマネージャーと統合され、今後の新バージョンもシステム更新とあわせて自動的にアップグレードされます。

#### Ubuntu / Debian / Linux Mint / Deepin（`apt` — `amd64` & `arm64`）

1. 署名鍵とリポジトリ設定を一度だけ追加します：
   ```bash
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.gpg | sudo tee /usr/share/keyrings/atbcmder.gpg >/dev/null
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.sources | sudo tee /etc/apt/sources.list.d/atbcmder.sources >/dev/null
   ```

2. ATBCmder をインストールします：
   ```bash
   sudo apt update
   sudo apt install atbcmder
   ```

- **アップグレード**：`sudo apt update && sudo apt install --only-upgrade atbcmder`
- **アンインストール**：`sudo apt remove atbcmder`

#### Fedora / RHEL / Rocky Linux / AlmaLinux（`dnf` — `x86_64` & `aarch64`）

1. リポジトリ定義を追加し、ATBCmder をインストールします（初回インストール時に `dnf` が自動的に GPG 鍵をインポートして検証します）：
   ```bash
   sudo curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.repo -o /etc/yum.repos.d/atbcmder.repo
   sudo dnf install atbcmder
   ```

- **アップグレード**：`sudo dnf upgrade`
- **アンインストール**：`sudo dnf remove atbcmder`

#### openSUSE（`zypper` — `x86_64` & `aarch64`）

1. 署名鍵のインポート、リポジトリの追加、ATBCmder のインストールを行います：
   ```bash
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper addrepo -f https://aitobox.github.io/ATBCmder/atbcmder.repo
   sudo zypper refresh
   sudo zypper install atbcmder
   ```

- **アップグレード**：`sudo zypper update atbcmder`
- **アンインストール**：`sudo zypper remove atbcmder`

#### Arch Linux / Manjaro / EndeavourOS

- **リリースの `PKGBUILD` から直接ビルド**（[GitHub Releases](https://github.com/aitobox/ATBCmder/releases) から `PKGBUILD` をダウンロード）：
  ```bash
  makepkg -si
  ```

- **AUR ヘルパー経由** *（`atbcmder-bin` が AUR に公開され次第利用可能）*：
  ```bash
  yay -S atbcmder-bin    # または: paru -S atbcmder-bin
  ```

- **アンインストール**：`sudo pacman -R atbcmder-bin`

### 2.2 パッケージの手動ダウンロードとインストール

オフライン環境でのインストール、外部リポジトリを追加できない環境、または root 権限がない場合（ポータブル版 AppImage / `.tar.gz`）は、お使いのディストリビューションと CPU アーキテクチャに一致するパッケージを以下からダウンロードしてください：

- **GitHub Releases**: [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **ダウンロードミラー**: [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)

*（`uname -m` でアーキテクチャを確認できます：`x86_64` は `amd64` / `x86_64` に、`aarch64` は `arm64` / `aarch64` に対応します。）*

1. **Debian / Ubuntu ローカル `.deb` パッケージ**（`x86_64` または `arm64`）：
   ```bash
   sudo apt update
   sudo apt install ./ATBCmder-<version>-linux-x86_64.deb    # ARM64 の場合は -linux-arm64.deb
   ```
   パッケージ `atbcmder` が `/opt/atbcmder` にインストールされ、`/usr/bin/atbcmder` にコマンドを公開し、デスクトップランチャーアイコンを登録します。

2. **Fedora / RHEL / openSUSE ローカル `.rpm` パッケージ**（`x86_64` または `arm64`）：
   ```bash
   # Fedora / RHEL / Rocky / AlmaLinux
   sudo dnf install ./ATBCmder-<version>-linux-x86_64.rpm    # ARM64 の場合は -linux-arm64.rpm

   # openSUSE（署名付き RPM の検証のため先に GPG 鍵をインポート）
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper install ./ATBCmder-<version>-linux-x86_64.rpm    # ARM64 の場合は -linux-arm64.rpm
   ```
   *ヒント：`libxcb-cursor` や `mesa-libGL` などの共有デスクトップ依存関係が自動解決されるよう、生の `rpm -i` ではなく `dnf` または `zypper` の使用をおすすめします。*

3. **ポータブル AppImage**（`x86_64`、root 権限不要）：
   ```bash
   chmod +x ATBCmder-<version>-linux-x86_64.AppImage
   ./ATBCmder-<version>-linux-x86_64.AppImage
   ```
   システムに FUSE 2（`libfuse2` / `libfuse2t64`）がない場合は、FUSE なしで実行できます：
   ```bash
   ./ATBCmder-<version>-linux-x86_64.AppImage --appimage-extract-and-run
   ```

4. **ポータブルバイナリ Tarball（`.tar.gz` — `x86_64` & `arm64`、root 権限不要）**：
   ```bash
   tar -xzf ATBCmder-<version>-linux-x86_64.tar.gz    # または -linux-arm64.tar.gz
   ./ATBCmder-<version>-linux-x86_64/bin/atbcmder
   ```
   任意：`./bin/atbcmder` を `~/.local/bin/atbcmder` へシンボリックリンクし、`atbcmder.desktop` / `atbcmder.svg` を `~/.local/share/` にコピーできます。

5. **チェックサム検証とアップデート**：
   - インストール前に、対応する `.sha256` サイドカーファイルでダウンロードしたパッケージを検証できます：
     ```bash
     sha256sum -c ATBCmder-<version>-linux-x86_64.tar.gz.sha256
     ```

   - **アップデート**：ポータブル版の `.AppImage` および `.tar.gz` ビルドは**アプリ内アップデート**に対応しています（**ヘルプ → アップデートを確認**、SHA-256 および Ed25519 `.sig` による検証付き）。`.deb`、`.rpm`、および AUR でインストールした場合はアプリ内では**通知のみ**となり、`apt`、`dnf`、`zypper`、または `makepkg`/AUR からクリーンに更新できます。

---

## 3. リリースパッケージ命名ガイド

macOS および Linux 向けにダウンロード可能なすべてのリリースパッケージは、統一された **`ATBCmder-<version>-<platform>-<arch>.<ext>`** の命名規則に従います（Debian/RPM の内部メタデータでは引き続きパッケージ名 `atbcmder` が使用されるため、`sudo apt install atbcmder` や `sudo dnf install atbcmder` などのコマンドは変わりません）。

| GitHub Releases 上のファイル名 | プラットフォーム | アーキテクチャ | 形式 / 用途 |
|---|---|---|---|
| `ATBCmder-<ver>-macos-arm64.dmg` | macOS 12+ | Apple Silicon (`arm64`) | スタンドアロン macOS ディスクイメージインストーラー |
| `ATBCmder-<ver>-macos-x86_64.dmg` | macOS 12+ | Intel (`x86_64`) | スタンドアロン macOS ディスクイメージインストーラー |
| `ATBCmder-<ver>-macos-arm64.pkg` | macOS 13+ | Apple Silicon (`arm64`) | 署名済み Mac App Store PKG（Apple Silicon） |
| `ATBCmder-<ver>-macos-universal.pkg` | macOS 12+ | Universal (`arm64` + `x86_64`) | 署名済み Mac App Store ユニバーサル PKG |
| `ATBCmder-<ver>-linux-x86_64.AppImage` | Linux | `x86_64` | 単一ファイルのポータブル AppImage |
| `ATBCmder-<ver>-linux-x86_64.tar.gz` | Linux | `x86_64` | 展開してすぐ使えるポータブルアーカイブ |
| `ATBCmder-<ver>-linux-arm64.tar.gz` | Linux | `arm64` / `aarch64` | 展開してすぐ使えるポータブルアーカイブ |
| `ATBCmder-<ver>-linux-x86_64.deb` | Debian / Ubuntu | `x86_64` (`amd64`) | ネイティブ `.deb` パッケージ（パッケージ名：`atbcmder`） |
| `ATBCmder-<ver>-linux-arm64.deb` | Debian / Ubuntu | `arm64` (`aarch64`) | ネイティブ `.deb` パッケージ（パッケージ名：`atbcmder`） |
| `ATBCmder-<ver>-linux-x86_64.rpm` | Fedora / RHEL / openSUSE | `x86_64` | ネイティブ `.rpm` パッケージ（パッケージ名：`atbcmder`） |
| `ATBCmder-<ver>-linux-arm64.rpm` | Fedora / RHEL / openSUSE | `arm64` (`aarch64`) | ネイティブ `.rpm` パッケージ（パッケージ名：`atbcmder`） |
| `PKGBUILD`, `.SRCINFO` | Arch Linux | `x86_64` | AUR / `makepkg` ビルドレシピ（`linux-x86_64.tar.gz` を使用） |
| `*.sha256`, `*.sig`, `checksums.txt`, `latest.json` | すべて | すべて | 整合性チェックサム、Ed25519 署名、およびアップデーターマニフェスト |
| `Packages`, `Packages.gz`, `Release`, `Release.gpg`, `InRelease`, `atbcmder.gpg`, `atbcmder.asc` | Linux (APT) | `amd64`, `arm64` | GPG 署名済みフラット APT リポジトリメタデータ（`apt` が自動使用するため、手動ダウンロード時は無視して構いません） |

> [!NOTE]
> **旧リリース（`3.5.0` / `3.5.1` 以前）** では、`ATBCmder-3.5.0-arm64.dmg`、`ATBCmder-3.5.0-x86_64.AppImage`、`atbcmder_<ver>_amd64.deb` / `_arm64.deb`、`atbcmder-<ver>-1.x86_64.rpm` / `.aarch64.rpm` のような旧形式のファイル名が使用されていました。ATBCmder の内蔵アップデーターは旧形式と統一形式の両方のファイル名に対応しています。
