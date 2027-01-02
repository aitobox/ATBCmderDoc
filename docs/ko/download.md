# 제11장: 다운로드 및 설치 가이드

ATBCmder에 관심을 가져주셔서 감사합니다! ATBCmder는 **macOS**(`arm64` Apple Silicon 및 `x86_64` Intel)와 **Linux**(`x86_64` 및 `arm64` / `aarch64`)를 네이티브로 지원합니다. 아래에서 사용 중인 운영체제에 맞는 안내를 확인하세요.

---

## 1. macOS

> [!IMPORTANT]
> **시스템 및 아키텍처 요구 사항 (v3.2.0부터)**  
>
> - **Mac App Store 버전**: **v3.2.0**부터 Mac App Store 배포판은 기본적으로 **Apple Silicon(`arm64`)** 전용으로 제공되며 최소 **macOS 13.0(Ventura) 이상**(macOS 14 Sonoma 및 macOS 15 Sequoia 포함)이 필요합니다.  
> - **독립형 DMG 설치 프로그램**: 칩 아키텍처별로 분리된 **`arm64` DMG**(Apple Silicon) 및 **`x86_64` DMG**(Intel) 패키지로 제공되며 두 패키지 모두 **macOS 12.0(Monterey) 이상**을 지원합니다.

> [!TIP]
> **90일 전체 기능 무료 체험 (구독 없음)**  
> Mac App Store 버전과 독립 실행형 DMG 설치 파일 모두 **90일 전체 기능 무료 체험**을 제공합니다. 다운로드 시 선결제나 자동 결제가 없으며, 마음에 드실 때 일회성 구매로 영구 라이선스를 이용하실 수 있습니다.

| 사용자의 Mac 구성 | 권장 설치 방식 | 최소 시스템 요구 사항 |
| :--- | :--- | :--- |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 13.0 이상 | **Mac App Store**(권장) 또는 `macos-arm64` DMG | macOS 13.0 (App Store) / macOS 12.0 (DMG) |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 12 (Monterey) | 독립형 **`macos-arm64` DMG** | macOS 12.0 |
| **Intel (`x86_64`)** + macOS 12.0 이상 | 독립형 **`macos-x86_64` DMG** | macOS 12.0 |

*팁: 사용 중인 칩이나 macOS 버전을 확인하려면 화면 왼쪽 상단의 ** > 이 Mac에 관하여**를 클릭하여 칩/프로세서 및 macOS 버전을 확인하세요.*

### 1.1 맥 앱스토어(권장)

**macOS 13.0 이상을 실행하는 Apple Silicon(M1 / M2 / M3 / M4) Mac** 사용자에게 가장 권장되는 설치 방법입니다. 공식 Mac App Store를 통해 다운로드하면 원활한 자동 업데이트, 기본 macOS 샌드박스 보호 및 최고의 시스템 통합을 이용할 수 있습니다.

- **Mac App Store**: [Mac App Store에서 ATBCmder 다운로드](https://apps.apple.com/app/atbcmder/id6792398333) *(v3.2.0부터 Apple Silicon `arm64` 및 macOS 13.0+ 전용)*

*참고: **Intel(`x86_64`) Mac** 또는 **macOS 12(Monterey)**를 사용 중인 경우(기존에 App Store에서 v3.1.0 이하를 설치한 사용자 포함) 아래의 해당 독립형 DMG 패키지를 다운로드하여 설치하세요.*

### 1.2 독립형 DMG 설치 프로그램

**Intel(`x86_64`) Mac** 또는 **macOS 12(Monterey)**를 사용 중이거나 Mac App Store 외의 직접 다운로드를 선호하는 경우, 아래 채널 중 한 곳에서 Mac 아키텍처에 맞는 DMG를 다운로드하세요(두 패키지 모두 **macOS 12.0 이상** 지원):

- **GitHub Releases**: [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **다운로드 미러**: [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)
  - **`ATBCmder-<version>-macos-arm64.dmg`**: Apple Silicon(M1 / M2 / M3 / M4) Mac용 (macOS 12.0+)
  - **`ATBCmder-<version>-macos-x86_64.dmg`**: Intel(`x86_64`) Mac용 (macOS 12.0+)

*참고: DMG를 통해 설치하는 경우 처음 실행할 때 macOS Gatekeeper가 **시스템 설정 > 개인정보 보호 및 보안**에서 앱 열기를 확인하도록 요청할 수 있습니다.*

### 1.3 전체 디스크 액세스 권한 부여

ATBCmder는 파일 관리 도구이며 사용자의 명시적인 디스크 관리 권한이 필요합니다. 다음 단계를 따르십시오. 

1. 화면 왼쪽 상단에 있는 Apple 아이콘을 클릭하고 **시스템 설정**(또는 이전 macOS 버전에서는 "시스템 환경설정")을 선택합니다. 
2. 왼쪽 또는 오른쪽 메뉴에서 **개인정보 및 보안**으로 이동합니다. 
3. 아래로 스크롤하여 **전체 디스크 액세스**를 선택합니다. 
4. 목록에서 애플리케이션(**ATBCmder**)을 찾아 스위치를 토글하여 켭니다. 해당 애플리케이션이 목록에 없으면 하단의 **+** 버튼을 클릭하여 수동으로 추가하세요. 
5. 시스템에서 Mac 로그인 비밀번호를 입력하거나 Touch ID를 사용하여 변경 사항을 확인하라는 메시지가 표시됩니다.

---

## 2. Linux

ATBCmder는 **`x86_64`**(`amd64`) 및 **`arm64`**(`aarch64`) Linux 배포판의 **Wayland**와 **X11** 환경에서 네이티브로 실행됩니다(`QT_QPA_PLATFORM` 기본값은 `wayland;xcb`입니다):

- **`x86_64` (`amd64`)**: `glibc >= 2.28`, `libstdc++` (`GLIBCXX >= 3.4.25`) — Ubuntu 20.04+, Debian 10+, Fedora 36+, RHEL / AlmaLinux / Rocky Linux 8+, openSUSE Leap 15+, Arch Linux.
- **`arm64` (`aarch64`)**: `glibc >= 2.31`, `libstdc++` (`GLIBCXX >= 3.4.28`) — Ubuntu 20.04+, Debian 11+, Raspberry Pi OS Bullseye+, Fedora 36+, RHEL / AlmaLinux / Rocky Linux 9+, Arch Linux ARM.

### 2.1 공식 패키지 저장소를 통한 설치 (권장)

GPG 서명이 적용된 공식 저장소에서 설치하면 배포판의 패키지 관리자와 통합되어 이후 새 버전이 출시될 때 시스템 업데이트와 함께 자동으로 업그레이드됩니다.

#### Ubuntu / Debian / Linux Mint / Deepin (`apt` — `amd64` 및 `arm64`)

1. 서명 키와 저장소 소스를 한 번 추가합니다:
   ```bash
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.gpg | sudo tee /usr/share/keyrings/atbcmder.gpg >/dev/null
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.sources | sudo tee /etc/apt/sources.list.d/atbcmder.sources >/dev/null
   ```

2. ATBCmder를 설치합니다:
   ```bash
   sudo apt update
   sudo apt install atbcmder
   ```

- **업그레이드**: `sudo apt update && sudo apt install --only-upgrade atbcmder`
- **제거**: `sudo apt remove atbcmder`

#### Fedora / RHEL / Rocky Linux / AlmaLinux (`dnf` — `x86_64` 및 `aarch64`)

1. 저장소 정의를 추가하고 ATBCmder를 설치합니다(`dnf`는 첫 설치 시 GPG 키를 자동으로 가져와 검증합니다):
   ```bash
   sudo curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.repo -o /etc/yum.repos.d/atbcmder.repo
   sudo dnf install atbcmder
   ```

- **업그레이드**: `sudo dnf upgrade`
- **제거**: `sudo dnf remove atbcmder`

#### openSUSE (`zypper` — `x86_64` 및 `aarch64`)

1. 서명 키를 가져오고 저장소를 추가한 뒤 ATBCmder를 설치합니다:
   ```bash
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper addrepo -f https://aitobox.github.io/ATBCmder/atbcmder.repo
   sudo zypper refresh
   sudo zypper install atbcmder
   ```

- **업그레이드**: `sudo zypper update atbcmder`
- **제거**: `sudo zypper remove atbcmder`

#### Arch Linux / Manjaro / EndeavourOS

- **릴리스 `PKGBUILD`에서 직접 빌드**([GitHub Releases](https://github.com/aitobox/ATBCmder/releases)에서 `PKGBUILD` 다운로드):
  ```bash
  makepkg -si
  ```

- **AUR 헬퍼 사용** *(`atbcmder-bin`이 AUR에 게시된 후 사용 가능)*:
  ```bash
  yay -S atbcmder-bin    # 또는: paru -S atbcmder-bin
  ```

- **제거**: `sudo pacman -R atbcmder-bin`

### 2.2 패키지 수동 다운로드 및 설치

오프라인 설치를 선호하거나 외부 저장소를 추가할 수 없는 경우, 또는 root 권한이 없는 경우(포터블 AppImage / `.tar.gz`) 아래에서 배포판과 CPU 아키텍처에 맞는 패키지를 다운로드하세요:

- **GitHub Releases**: [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **다운로드 미러**: [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)

*(`uname -m`으로 아키텍처를 확인할 수 있습니다: `x86_64`는 `amd64` / `x86_64`에, `aarch64`는 `arm64` / `aarch64`에 해당합니다.)*

1. **Debian / Ubuntu 로컬 `.deb` 패키지** (`x86_64` 또는 `arm64`):
   ```bash
   sudo apt update
   sudo apt install ./ATBCmder-<version>-linux-x86_64.deb    # ARM64에서는 -linux-arm64.deb 사용
   ```
   `atbcmder` 패키지를 `/opt/atbcmder`에 설치하며, `/usr/bin/atbcmder`에 실행 명령을 등록하고 데스크톱 런처 아이콘을 추가합니다.

2. **Fedora / RHEL / openSUSE 로컬 `.rpm` 패키지** (`x86_64` 또는 `arm64`):
   ```bash
   # Fedora / RHEL / Rocky / AlmaLinux
   sudo dnf install ./ATBCmder-<version>-linux-x86_64.rpm    # ARM64에서는 -linux-arm64.rpm 사용

   # openSUSE (서명된 RPM 검증을 위해 먼저 GPG 키 가져오기)
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper install ./ATBCmder-<version>-linux-x86_64.rpm    # ARM64에서는 -linux-arm64.rpm 사용
   ```
   *팁: 공유 데스크톱 의존성(`libxcb-cursor`, `mesa-libGL` 등)이 자동으로 해결되도록 `rpm -i` 직접 실행 대신 `dnf` 또는 `zypper` 사용을 권장합니다.*

3. **포터블 AppImage** (`x86_64`, root 권한 불필요):
   ```bash
   chmod +x ATBCmder-<version>-linux-x86_64.AppImage
   ./ATBCmder-<version>-linux-x86_64.AppImage
   ```
   시스템에 FUSE 2(`libfuse2` / `libfuse2t64`)가 없는 경우 FUSE 없이 실행하세요:
   ```bash
   ./ATBCmder-<version>-linux-x86_64.AppImage --appimage-extract-and-run
   ```

4. **포터블 바이너리 Tarball (`.tar.gz` — `x86_64` 및 `arm64`, root 권한 불필요)**:
   ```bash
   tar -xzf ATBCmder-<version>-linux-x86_64.tar.gz    # 또는 -linux-arm64.tar.gz
   ./ATBCmder-<version>-linux-x86_64/bin/atbcmder
   ```
   선택 사항: `./bin/atbcmder`를 `~/.local/bin/atbcmder`로 심볼릭 링크하고 `atbcmder.desktop` / `atbcmder.svg`를 `~/.local/share/`에 복사할 수 있습니다.

5. **체크섬 검증 및 업데이트**:
   - 설치 전에 해당 `.sha256` 사이드카 파일로 다운로드한 패키지를 검증하세요:
     ```bash
     sha256sum -c ATBCmder-<version>-linux-x86_64.tar.gz.sha256
     ```

   - **업데이트**: 포터블 `.AppImage` 및 `.tar.gz` 빌드는 **앱 내 업데이트**(**도움말 → 업데이트 확인**, SHA-256 및 Ed25519 `.sig`로 검증)를 지원합니다. `.deb`, `.rpm` 및 AUR 설치는 앱 내에서 **알림 전용**으로 동작하며 `apt`, `dnf`, `zypper` 또는 `makepkg`/AUR을 통해 깔끔하게 업데이트됩니다.

---

## 3. 릴리스 패키지 명명 가이드

macOS와 Linux의 모든 다운로드 가능한 릴리스 패키지는 통합된 **`ATBCmder-<version>-<platform>-<arch>.<ext>`** 규칙을 따릅니다(Debian/RPM 내부 메타데이터는 계속해서 패키지 이름 `atbcmder`를 사용하므로 `sudo apt install atbcmder`, `sudo dnf install atbcmder` 등의 명령은 변경되지 않습니다).

| GitHub Releases 파일명 | 플랫폼 | 아키텍처 | 형식 / 용도 |
|---|---|---|---|
| `ATBCmder-<ver>-macos-arm64.dmg` | macOS 12+ | Apple Silicon (`arm64`) | 독립형 macOS 디스크 이미지 설치 프로그램 |
| `ATBCmder-<ver>-macos-x86_64.dmg` | macOS 12+ | Intel (`x86_64`) | 독립형 macOS 디스크 이미지 설치 프로그램 |
| `ATBCmder-<ver>-macos-arm64.pkg` | macOS 13+ | Apple Silicon (`arm64`) | 서명된 Mac App Store PKG (Apple Silicon) |
| `ATBCmder-<ver>-macos-universal.pkg` | macOS 12+ | Universal (`arm64` + `x86_64`) | 서명된 Mac App Store 유니버설 PKG |
| `ATBCmder-<ver>-linux-x86_64.AppImage` | Linux | `x86_64` | 단일 파일 포터블 AppImage |
| `ATBCmder-<ver>-linux-x86_64.tar.gz` | Linux | `x86_64` | 압축 해제 후 실행하는 포터블 아카이브 |
| `ATBCmder-<ver>-linux-arm64.tar.gz` | Linux | `arm64` / `aarch64` | 압축 해제 후 실행하는 포터블 아카이브 |
| `ATBCmder-<ver>-linux-x86_64.deb` | Debian / Ubuntu | `x86_64` (`amd64`) | 네이티브 `.deb` 패키지 (패키지 이름: `atbcmder`) |
| `ATBCmder-<ver>-linux-arm64.deb` | Debian / Ubuntu | `arm64` (`aarch64`) | 네이티브 `.deb` 패키지 (패키지 이름: `atbcmder`) |
| `ATBCmder-<ver>-linux-x86_64.rpm` | Fedora / RHEL / openSUSE | `x86_64` | 네이티브 `.rpm` 패키지 (패키지 이름: `atbcmder`) |
| `ATBCmder-<ver>-linux-arm64.rpm` | Fedora / RHEL / openSUSE | `arm64` (`aarch64`) | 네이티브 `.rpm` 패키지 (패키지 이름: `atbcmder`) |
| `PKGBUILD`, `.SRCINFO` | Arch Linux | `x86_64` | AUR / `makepkg` 빌드 레시피 (`linux-x86_64.tar.gz` 사용) |
| `*.sha256`, `*.sig`, `checksums.txt`, `latest.json` | 전체 | 전체 | 무결성 체크섬, Ed25519 서명 및 업데이터 매니페스트 |
| `Packages`, `Packages.gz`, `Release`, `Release.gpg`, `InRelease`, `atbcmder.gpg`, `atbcmder.asc` | Linux (APT) | `amd64`, `arm64` | GPG 서명된 플랫 APT 저장소 메타데이터 (`apt`가 자동 사용하며 수동 다운로더는 무시해도 됨) |

> [!NOTE]
> **이전 릴리스(`3.5.0` / `3.5.1` 이하)**에서는 `ATBCmder-3.5.0-arm64.dmg`, `ATBCmder-3.5.0-x86_64.AppImage`, `atbcmder_<ver>_amd64.deb` / `_arm64.deb`, `atbcmder-<ver>-1.x86_64.rpm` / `.aarch64.rpm`과 같은 기존 파일명을 사용했습니다. ATBCmder의 내장 업데이터는 기존 파일명과 통합 파일명을 모두 허용합니다.
