# Capítulo 11: Download e instalação

Obrigado pelo seu interesse no ATBCmder! O ATBCmder está disponível nativamente para **macOS** (`arm64` Apple Silicon e `x86_64` Intel) e **Linux** (`x86_64` e `arm64` / `aarch64`). Escolha abaixo a seção referente ao seu sistema operacional.

---

## 1. macOS

> [!IMPORTANT]
> **Requisitos de sistema e arquitetura (a partir da v3.2.0)**  
>
> - **Edição da Mac App Store**: A partir da **versão 3.2.0**, o lançamento na Mac App Store é distribuído exclusivamente para **Apple Silicon (`arm64`)** e requer **macOS 13.0 (Ventura) ou posterior** (incluindo macOS 14 Sonoma e macOS 15 Sequoia).  
> - **Instaladores DMG independentes**: Disponibilizados como pacotes nativos separados **`arm64` DMG** (Apple Silicon) e **`x86_64` DMG** (Intel), ambos compatíveis com **macOS 12.0 (Monterey) ou posterior**.

> [!TIP]
> **Teste gratuito completo de 90 dias (sem assinatura)**  
> Tanto a edição da Mac App Store quanto os instaladores DMG independentes incluem um **teste gratuito de 90 dias com todos os recursos**, sem pagamento antecipado nem cobrança recorrente — faça uma compra única para licença vitalícia apenas se gostar.

| Configuração do seu Mac | Opção recomendada | Sistema mínimo exigido |
| :--- | :--- | :--- |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 13.0 ou posterior | **Mac App Store** (recomendado) ou `macos-arm64` DMG | macOS 13.0 (App Store) / macOS 12.0 (DMG) |
| **Apple Silicon (M1 / M2 / M3 / M4)** + macOS 12 (Monterey) | **`macos-arm64` DMG** independente | macOS 12.0 |
| **Intel (`x86_64`)** + macOS 12.0 ou posterior | **`macos-x86_64` DMG** independente | macOS 12.0 |

*Dica: Não tem certeza de qual chip ou versão do macOS você usa? Clique em ** > Sobre Este Mac** no canto superior esquerdo para verificar o Chip/Processador e a versão do macOS.*

### 1.1 Mac App Store (recomendado)

Este é o método de instalação recomendado para **Macs Apple Silicon (M1 / M2 / M3 / M4) executando macOS 13.0 ou posterior**. O download pela Mac App Store oficial garante atualizações automáticas contínuas, proteção nativa de sandbox do macOS e a melhor integração com o sistema.

- **Mac App Store**: [Baixe ATBCmder na Mac App Store](https://apps.apple.com/app/atbcmder/id6792398333) *(a partir da v3.2.0: apenas Apple Silicon `arm64` e macOS 13.0+)*

*Observação: Se você usa um **Mac Intel (`x86_64`)** ou o **macOS 12 (Monterey)**—incluindo usuários atuais da Mac App Store na v3.1.0 ou anterior que desejam atualizar para a v3.2.0+—baixe o instalador DMG independente correspondente abaixo.*

### 1.2 Instalador DMG independente

Se você usa um **Mac Intel (`x86_64`)**, executa o **macOS 12 (Monterey)** ou prefere downloads diretos fora da Mac App Store, baixe o arquivo DMG correspondente à arquitetura do seu Mac em qualquer um dos canais abaixo (ambos compatíveis com **macOS 12.0 ou posterior**):

- **GitHub Releases**: [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **Espelho de download**: [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)
  - **`ATBCmder-<version>-macos-arm64.dmg`**: Para Macs Apple Silicon (M1 / M2 / M3 / M4, macOS 12.0+)
  - **`ATBCmder-<version>-macos-x86_64.dmg`**: Para Macs Intel (`x86_64`, macOS 12.0+)

*Observação: Ao instalar via DMG, o Gatekeeper do macOS pode solicitar que você confirme a abertura do aplicativo em **Ajustes do Sistema > Privacidade e Segurança** na primeira vez que executá-lo.*

### 1.3 Conceder acesso total ao disco

ATBCmder é uma ferramenta de gerenciamento de arquivos e requer permissões explícitas de gerenciamento de disco do usuário. Siga estas etapas: 

1. Clique no ícone da Apple no canto superior esquerdo da tela e selecione **Configurações do Sistema** (ou "Preferências do Sistema" em versões mais antigas do macOS). 
2. Navegue até **Privacidade e segurança** no menu esquerdo ou direito. 
3. Role para baixo e selecione **Acesso total ao disco**. 
4. Encontre o aplicativo (**ATBCmder**) na lista e alterne o botão para ativá-lo. Se o aplicativo não estiver na lista, clique no botão **+** na parte inferior para adicioná-lo manualmente. 
5. O sistema solicitará que você insira sua senha de login do Mac ou use o Touch ID para confirmar as alterações.

---

## 2. Linux

O ATBCmder roda nativamente em **Wayland** e **X11** (`QT_QPA_PLATFORM` usa `wayland;xcb` por padrão) em distribuições Linux **`x86_64`** (`amd64`) e **`arm64`** (`aarch64`):

- **`x86_64` (`amd64`)**: `glibc >= 2.28`, `libstdc++` (`GLIBCXX >= 3.4.25`) — Ubuntu 20.04+, Debian 10+, Fedora 36+, RHEL / AlmaLinux / Rocky Linux 8+, openSUSE Leap 15+, Arch Linux.
- **`arm64` (`aarch64`)**: `glibc >= 2.31`, `libstdc++` (`GLIBCXX >= 3.4.28`) — Ubuntu 20.04+, Debian 11+, Raspberry Pi OS Bullseye+, Fedora 36+, RHEL / AlmaLinux / Rocky Linux 9+, Arch Linux ARM.

### 2.1 Instalar via repositórios oficiais de pacotes (recomendado)

A instalação a partir dos nossos repositórios assinados com GPG integra o ATBCmder ao gerenciador de pacotes da sua distribuição, permitindo que versões futuras sejam atualizadas automaticamente junto com as atualizações do sistema.

#### Ubuntu / Debian / Linux Mint / Deepin (`apt` — `amd64` e `arm64`)

1. Adicione a chave de assinatura e a fonte do repositório uma única vez:
   ```bash
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.gpg | sudo tee /usr/share/keyrings/atbcmder.gpg >/dev/null
   curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.sources | sudo tee /etc/apt/sources.list.d/atbcmder.sources >/dev/null
   ```

2. Instale o ATBCmder:
   ```bash
   sudo apt update
   sudo apt install atbcmder
   ```

- **Atualizar**: `sudo apt update && sudo apt install --only-upgrade atbcmder`
- **Desinstalar**: `sudo apt remove atbcmder`

#### Fedora / RHEL / Rocky Linux / AlmaLinux (`dnf` — `x86_64` e `aarch64`)

1. Adicione a definição do repositório e instale o ATBCmder (o `dnf` importa e verifica automaticamente a chave GPG na primeira instalação):
   ```bash
   sudo curl -fsSL https://aitobox.github.io/ATBCmder/atbcmder.repo -o /etc/yum.repos.d/atbcmder.repo
   sudo dnf install atbcmder
   ```

- **Atualizar**: `sudo dnf upgrade`
- **Desinstalar**: `sudo dnf remove atbcmder`

#### openSUSE (`zypper` — `x86_64` e `aarch64`)

1. Importe a chave de assinatura, adicione o repositório e instale o ATBCmder:
   ```bash
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper addrepo -f https://aitobox.github.io/ATBCmder/atbcmder.repo
   sudo zypper refresh
   sudo zypper install atbcmder
   ```

- **Atualizar**: `sudo zypper update atbcmder`
- **Desinstalar**: `sudo zypper remove atbcmder`

#### Arch Linux / Manjaro / EndeavourOS

- **Compilar diretamente a partir de um `PKGBUILD` de lançamento** (baixe o `PKGBUILD` em [GitHub Releases](https://github.com/aitobox/ATBCmder/releases)):
  ```bash
  makepkg -si
  ```

- **Via auxiliar AUR** *(assim que `atbcmder-bin` for publicado no AUR)*:
  ```bash
  yay -S atbcmder-bin    # ou: paru -S atbcmder-bin
  ```

- **Desinstalar**: `sudo pacman -R atbcmder-bin`

### 2.2 Download manual e instalação de pacotes

Se preferir instalação offline, não puder adicionar repositórios externos ou não tiver privilégios de root (AppImage portátil / `.tar.gz`), baixe o pacote correspondente à sua distribuição e arquitetura de CPU em:

- **GitHub Releases**: [github.com/aitobox/ATBCmder/releases](https://github.com/aitobox/ATBCmder/releases)
- **Espelho de download**: [storage.aitobox.com/@s/atbcenter/ATBCmder](https://storage.aitobox.com/@s/atbcenter/ATBCmder)

*(Verifique sua arquitetura com `uname -m`: `x86_64` corresponde a `amd64` / `x86_64`; `aarch64` corresponde a `arm64` / `aarch64`.)*

1. **Pacote local `.deb` para Debian / Ubuntu** (`x86_64` ou `arm64`):
   ```bash
   sudo apt update
   sudo apt install ./ATBCmder-<version>-linux-x86_64.deb    # ou -linux-arm64.deb em ARM64
   ```
   Instala o pacote `atbcmder` em `/opt/atbcmder`, disponibiliza `atbcmder` em `/usr/bin/atbcmder` e registra o ícone do lançador da área de trabalho.

2. **Pacote local `.rpm` para Fedora / RHEL / openSUSE** (`x86_64` ou `arm64`):
   ```bash
   # Fedora / RHEL / Rocky / AlmaLinux
   sudo dnf install ./ATBCmder-<version>-linux-x86_64.rpm    # ou -linux-arm64.rpm em ARM64

   # openSUSE (importe a chave GPG primeiro para verificação de RPM assinado)
   sudo rpm --import https://aitobox.github.io/ATBCmder/atbcmder.asc
   sudo zypper install ./ATBCmder-<version>-linux-x86_64.rpm    # ou -linux-arm64.rpm em ARM64
   ```
   *Dica: Prefira `dnf` ou `zypper` em vez de `rpm -i` direto para que as dependências compartilhadas de desktop (`libxcb-cursor`, `mesa-libGL`, etc.) sejam resolvidas automaticamente.*

3. **AppImage portátil** (`x86_64`, sem necessidade de root):
   ```bash
   chmod +x ATBCmder-<version>-linux-x86_64.AppImage
   ./ATBCmder-<version>-linux-x86_64.AppImage
   ```
   Se o seu sistema não possuir FUSE 2 (`libfuse2` / `libfuse2t64`), execute sem FUSE:
   ```bash
   ./ATBCmder-<version>-linux-x86_64.AppImage --appimage-extract-and-run
   ```

4. **Arquivo binário portátil (`.tar.gz` — `x86_64` e `arm64`, sem necessidade de root)**:
   ```bash
   tar -xzf ATBCmder-<version>-linux-x86_64.tar.gz    # ou -linux-arm64.tar.gz
   ./ATBCmder-<version>-linux-x86_64/bin/atbcmder
   ```
   Opcional: crie um link simbólico de `./bin/atbcmder` em `~/.local/bin/atbcmder` e copie `atbcmder.desktop` / `atbcmder.svg` para `~/.local/share/`.

5. **Verificar somas de verificação e atualizações**:
   - Verifique qualquer pacote baixado antes de instalar usando seu arquivo `.sha256` correspondente:
     ```bash
     sha256sum -c ATBCmder-<version>-linux-x86_64.tar.gz.sha256
     ```

   - **Atualizações**: As compilações portáteis `.AppImage` e `.tar.gz` oferecem suporte a **atualizações no aplicativo** (**Ajuda → Verificar atualizações**, verificadas via SHA-256 e `.sig` Ed25519). Instalações via `.deb`, `.rpm` e AUR são **apenas de notificação** no aplicativo e são atualizadas normalmente via `apt`, `dnf`, `zypper` ou `makepkg`/AUR.

---

## 3. Guia de nomenclatura de pacotes de lançamento

Todos os pacotes de lançamento disponíveis para download no macOS e Linux seguem a convenção unificada **`ATBCmder-<version>-<platform>-<arch>.<ext>`** (enquanto os metadados internos Debian/RPM continuam usando o nome de pacote `atbcmder`, mantendo inalterados comandos como `sudo apt install atbcmder` e `sudo dnf install atbcmder`).

| Nome do arquivo no GitHub Releases | Plataforma | Arquitetura | Formato / Finalidade |
|---|---|---|---|
| `ATBCmder-<ver>-macos-arm64.dmg` | macOS 12+ | Apple Silicon (`arm64`) | Instalador independente de imagem de disco macOS |
| `ATBCmder-<ver>-macos-x86_64.dmg` | macOS 12+ | Intel (`x86_64`) | Instalador independente de imagem de disco macOS |
| `ATBCmder-<ver>-macos-arm64.pkg` | macOS 13+ | Apple Silicon (`arm64`) | PKG assinado para Mac App Store (Apple Silicon) |
| `ATBCmder-<ver>-macos-universal.pkg` | macOS 12+ | Universal (`arm64` + `x86_64`) | PKG universal assinado para Mac App Store |
| `ATBCmder-<ver>-linux-x86_64.AppImage` | Linux | `x86_64` | AppImage portátil de arquivo único |
| `ATBCmder-<ver>-linux-x86_64.tar.gz` | Linux | `x86_64` | Arquivo portátil para extrair e executar |
| `ATBCmder-<ver>-linux-arm64.tar.gz` | Linux | `arm64` / `aarch64` | Arquivo portátil para extrair e executar |
| `ATBCmder-<ver>-linux-x86_64.deb` | Debian / Ubuntu | `x86_64` (`amd64`) | Pacote `.deb` nativo (nome do pacote: `atbcmder`) |
| `ATBCmder-<ver>-linux-arm64.deb` | Debian / Ubuntu | `arm64` (`aarch64`) | Pacote `.deb` nativo (nome do pacote: `atbcmder`) |
| `ATBCmder-<ver>-linux-x86_64.rpm` | Fedora / RHEL / openSUSE | `x86_64` | Pacote `.rpm` nativo (nome do pacote: `atbcmder`) |
| `ATBCmder-<ver>-linux-arm64.rpm` | Fedora / RHEL / openSUSE | `arm64` (`aarch64`) | Pacote `.rpm` nativo (nome do pacote: `atbcmder`) |
| `PKGBUILD`, `.SRCINFO` | Arch Linux | `x86_64` | Receita de compilação AUR / `makepkg` (usa `linux-x86_64.tar.gz`) |
| `*.sha256`, `*.sig`, `checksums.txt`, `latest.json` | Todos | Todas | Somas de verificação de integridade, assinaturas Ed25519 e manifesto do atualizador |
| `Packages`, `Packages.gz`, `Release`, `Release.gpg`, `InRelease`, `atbcmder.gpg`, `atbcmder.asc` | Linux (APT) | `amd64`, `arm64` | Metadados de repositório APT plano assinados com GPG (usados automaticamente pelo `apt`; quem baixa manualmente pode ignorá-los) |

> [!NOTE]
> **Versões mais antigas (`3.5.0` / `3.5.1` e anteriores)** usavam nomes de arquivo legados como `ATBCmder-3.5.0-arm64.dmg`, `ATBCmder-3.5.0-x86_64.AppImage`, `atbcmder_<ver>_amd64.deb` / `_arm64.deb` e `atbcmder-<ver>-1.x86_64.rpm` / `.aarch64.rpm`. O atualizador integrado do ATBCmder aceita tanto os nomes legados quanto os unificados.
