# Bem-vindo ao ATBCmder

[![macOS](https://img.shields.io/badge/platform-macOS%2012%2B-blue.svg)](download.md) 
[![Architecture](https://img.shields.io/badge/arch-ARM64%20%7C%20x86__64-blue.svg)](download.md) 
[![Release](https://img.shields.io/badge/release-latest-green.svg)](release_notes.md) 
[![Privacy](https://img.shields.io/badge/telemetry-zero%20tracking-brightgreen.svg)](privacy_policy.md) 

<div align="center">
  <img src="images/treeview+thumbview.png" alt="Demonstração da interface do gerenciador de arquivos de painel duplo ATBCmder" style="width: 100%; height: auto;">
</div>

Bem-vindo ao portal de documentação oficial do **ATBCmder** — o gerenciador de arquivos rápido, com teclado duplo e painel duplo, projetado especificamente para macOS. ATBCmder une a herança de velocidade e comando de gerenciadores de arquivos ortodoxos (Total Commander, Double Commander, Norton Commander) com design moderno do macOS, integração de sistema nativo e ferramentas elétricas avançadas. 

---

## A filosofia do painel duplo

Os gerenciadores de arquivos tradicionais de janela única para desktop, como o macOS Finder, forçam os usuários a um ciclo interminável de abertura de janelas sobrepostas, perda de controle das pastas de origem e destino e risco de quedas acidentais em subpastas erradas. 

```
Navegação tradicional (Finder):
┌────────────────────────┐      ┌────────────────────────┐
│ Pasta A (Onde eu tava?)│ ──?  │ Pasta B (Qual delas?)  │  → Janelas sobrepostas, foco
└────────────────────────┘      └────────────────────────┘    perdido e solturas erradas

O jeito ATBCmder (Painel duplo ortodoxo):
┌───────────────────────────────┬───────────────────────────────┐
│      PAINEL ATIVO (Origem)    │     PAINEL INATIVO (Destino)  │
│  Arquivos prontos para ação   │  Destino claro e previsível   │
│  [ Copiar / Mover / Sincroniz ═════════════════════════════► ]│
└───────────────────────────────┴───────────────────────────────┘
```
 

ATBCmder resolve isso por meio do **Paradigma de Painel Duplo Fonte-Target**: 

- **Orientação clara e constante**: Duas visualizações de diretório independentes ficam sempre visíveis lado a lado. 
- **Operações direcionais previsíveis**: quando você aciona Copiar (`F5`) ou Mover (`F6`), o ATBCmder transfere automaticamente itens do **Painel Ativo** (onde está o cursor) para o **Painel Inativo** (a visualização oposta). Sem arrastar, sem adivinhar, sem procurar janelas de destino ocultas. 
- **Agilidade total com o teclado**: Mantenha as mãos no teclado. Percorra diretórios, selecione arquivos com curingas, inspecione arquivos e execute transformações em lote em milissegundos. 
- **Zero confusão na janela do Finder**: uma janela cuida de tudo: volumes locais, servidores de rede (FTP, SFTP, SMB, WebDAV), conteúdo de arquivo (`.zip`, `.7z`, `.tar`) e filas de transferência em segundo plano. 

---

## Tour e pontos de referência da interface visual

O ATBCmder organiza o poder em um layout limpo e intuitivo, projetado para fornecer consciência situacional instantânea de ambos os diretórios. 

```
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│ [1] Barra de menus: Arquivo   Marcar   Comandos   Exibir   Ajustes   Ajuda               │
├──────────────────────────────────────────────────────────────────────────────────────────┤
│ [2] Barra principal: [🔍 Buscar]  [⚡ Fila]  [⚙️ Ajustes]  [📁 Discos]                    │
├─────────────────────────────────────────────┬────────────────────────────────────────────┤
│ [3] Navegação: 🏠 > Users > brain > work    │ [3] Navegação: 💾 > Volumes > Backup       │
├─────────────────────────────────────────────┼────────────────────────────────────────────┤
│ [4] Abas: [Projeto Alfa ✕] [Docs] [+]       │ [4] Abas: [Arquivo 2026 ✕] [+]             │
├──────────────────────────────────────┬──────┼────────────────────────────────────────────┤
│ [5] Painel esquerdo (Ativo / Origem) │ [6]  │ [5] Painel direito (Inativo / Destino)     │
│ 📁 .. [Pasta superior]               │  M   │ 📁 .. [Pasta superior]                     │
│ 📁 assets                            │  E   │ 📁 archive_2025                            │
│ 📁 src                               │  I   │ 📁 release_builds                          │
│ 📄 Cargo.toml             1.2 KB     │  O   │ 📄 CHANGELOG.md                 14.8 KB    │
│ 📄 main.rs                8.4 KB     │      │ 📄 README.md                     4.1 KB    │
│ 📄 config.json            2.1 KB     │      │ 📦 backup_bundle.zip           128.4 MB    │
│                                      │      │                                            │
├──────────────────────────────────────┴──────┴────────────────────────────────────────────┤
│ [7] Barra de status: 6 itens | 2 selecionados    │ Disco: 142.6 GB livres / 494.3 GB      │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

### Referência de marco da UI

1. **Integração com barra de menu e macOS nativo (`[1]`)**: suporte completo ao menu do aplicativo macOS, atalhos padrão (`⌘,`, `⌘Q`, `⌘W`) e acesso completo ao menu para todos os comandos internos do Commander (`cm_*`). 
2. **Barra de ferramentas principal e iniciadores rápidos (`[2]`)**: acesso imediato com um clique à Pesquisa (`Alt+F7`), Fila de transferência em segundo plano (`cm_OperationsPanel`), Preferências (`Cmd+,`) e seletores de unidade. 
3. **Barra de caminho de navegação atual (`[3]`)**: Clique em qualquer segmento de diretório no caminho para pular diretamente para cima na hierarquia, clique na divisa para navegar pelas pastas irmãs ou clique no botão de lápis **Inserir caminho completo e ir** (`btn_edit_path` / `Cmd+Shift+G` / `cm_EditPath`) para colar e vá direto para qualquer pasta ou arquivo.
4. **Guias de pastas e espaços de trabalho (`[4]`)**: Abra guias adjacentes (`Cmd+T`), feche guias (`Cmd+W`), alterne o bloqueio de guias com `Cmd+K` (`cm_ToggleLockTab` com `*` emblema) junto com os atalhos visíveis do menu de contexto do macOS e salve espaços de trabalho inteiros com guias de painel duplo (`cm_SaveFavoriteTabs` / `Cmd+Shift+D`).
5. **Painéis de arquivos duplos (`[5]`)**: tabelas de arquivos independentes alimentadas por ícones vetoriais Semantic Lucide e um cache singleton compartilhado. Apresenta navegação no histórico do trackpad com dois dedos, pesquisa rápida em Pinyin chinês com limites arbitrários, máscaras de arquivo personalizadas (`Cmd+F11` / `Cmd+F10`) e troca instantânea de foco com `Tab`. 
6. **Barra de ferramentas do meio e divisor arrastável (`[6]`)**: Uma faixa vertical de ação rápida colocada diretamente no divisor do painel. Fornece gatilhos de um clique para visualizar (`F3`), editar (`F4`), copiar (`F5`), mover (`F6`), nova pasta (`F7`), excluir (`F8`), limpar e trocar painéis (`cm_Exchange`). Arraste o divisor para a esquerda ou direita para redimensionar os painéis. 
7. **Barra de status e medidor de armazenamento na unidade (`[7]`)**: mostra contagens de arquivos em tempo real, estatísticas de itens selecionados, tamanhos de bytes agregados, autorização persistente de unidade na nuvem (OneDrive, Google Drive, iCloud) e um medidor de capacidade de armazenamento de volume ativo com cálculo de espaço livre.

---

## Vitrine de interface

Explore os recursos do ATBCmder por meio dos principais destaques dos recursos:

### Painéis duplos e visualização em árvore

![Tree View and Thumbnail Display](images/treeview+thumbview.png)  
*Layout de painel duplo com árvore de diretórios e visualização de miniaturas.*

### Barra de ferramentas de ação rápida central

![Middle Toolbar](images/middle_toolbar.png)  
*Faixa de ação rápida: Visualizar, Editar, Copiar, Mover, MkDir, Excluir, Limpar.*

### Comandos de linguagem natural

![Natural Language File Search](images/semantic_command.png)  
*Pesquisa instantânea com tecnologia macOS Spotlight e análise de consulta semântica.*

### Visualização de ramificação plana recursiva

![Flat View of Nested Directories](images/branch_view.png)  
*Visualização de ramificação (`Cmd+B`) exibindo conteúdo aninhado em uma única lista simples.*

### Rede e VFS remoto

![Network VFS](images/network_vfs.png)  
*Conecte-se a compartilhamentos de rede FTP, SFTP, WebDAV e SMB/Samba.*

### Arquivar VFS (sem necessidade de extração)

![Archive VFS](images/archive_vfs.png)  
*Navegue e edite dentro de arquivos ZIP, TAR, 7z como pastas padrão.* 

---

## Escolha o seu caminho

Quer você nunca tenha tocado em uma ferramenta de painel duplo antes ou tenha passado duas décadas usando o Total Commander, o ATBCmder oferece um caminho otimizado a seguir:

### 🟢 Faixa A: Novo em gerenciadores de arquivos de painel duplo?

*Bem-vindo a uma maneira mais rápida e limpa de gerenciar arquivos no macOS.* 

Se você vier do Finder ou de sistemas operacionais de desktop padrão, os gerenciadores de arquivos ortodoxos podem parecer estranhos à primeira vista. Depois de aprender os padrões principais, você nunca mais vai querer voltar a arrastar arquivos por janelas espalhadas: 

1. **Comece com os conceitos principais**: leia o [Capítulo 1: Fundamentos e configuração do macOS](getting_started.md) para entender os painéis Ativo versus Inativo, a barra de ferramentas intermediária e a concessão de permissões de disco do macOS. 
2. **Domine as operações diárias**: aprenda como copiar, mover, renomear e excluir sem tocar no mouse no [Capítulo 3: Operações diárias e fila de arquivos](file_operations.md). 
3. **Visualizar tudo instantaneamente**: descubra como visualizar imagens, ouvir arquivos de áudio, ler códigos e inspecionar PDFs com um único toque de tecla no [Capítulo 4: Lista universal e editores](viewers_and_editors.md). 
4. **Siga guias práticos**: Confira fluxos de trabalho cotidianos e perguntas frequentes no [Capítulo 10: Receitas práticas e solução de problemas](faq_howtos.md).

---

### ⚡ Faixa B: Migrando do Total Commander/Double Commander?

*Toda a potência e reflexos do teclado que você conhece, projetados nativamente para macOS.* 

ATBCmder foi criado para trazer a experiência autêntica do Commander para o macOS moderno sem executar o X11 desajeitado, wine wrappers ou portas legadas sem manutenção: 

1. **Domine os atalhos de matriz dupla**: Revise nosso guia comparando atalhos nativos do macOS com teclas de função clássicas no [Capítulo 9: Referência mestre de atalhos de teclado](keyboard_shortcuts.md).
2. **Aproveite ferramentas elétricas avançadas**: use a ferramenta de multi-renomeação em lote (`Ctrl+M`), comparação de arquivos lado a lado (`Meta+Shift+F12`), sincronização de pasta (`Shift+F12`) e pesquisa avançada no [Capítulo 5: Ferramentas elétricas e automação](power_tools.md). 
3. **Conecte-se a sistemas remotos e virtuais**: navegue e edite diretamente nos arquivos `.zip` e `.tar` com reempacotamento em tempo real ou gerencie servidores remotos via SFTP, SMB e WebDAV no [Capítulo 6: Rede e sistemas de arquivos virtuais](network_and_vfs.md). 
4. **Monitore o sistema e faça manutenção**: Use a cápsula de status em tempo real (`⌘⇧M`), o analisador de disco Treemap (`⌘⇧D`), o limpador de sistema seguro (`⌘⇧C`) e o desinstalador profundo de aplicativos (`⌘⇧U`) no [Capítulo 7: Ferramentas do sistema e manutenção](system_tools.md).
5. **Personalize e migre sua configuração**: Reatribua comandos, configure a atualização automática e exporte sua configuração XML no [Capítulo 8: Preferências e personalização](preferences_and_customization.md).

---

## Índice mestre

Explore o conjunto completo de documentação do ATBCmder:

### 🚀 [Capítulo 1: Fundamentos e configuração do macOS](getting_started.md)

Entenda a filosofia de painel duplo, explore a anatomia da interface, configure as permissões do macOS App Sandbox por meio do assistente de integração (`cm_GrantFilesystemAccess`), defina substituições de idioma do sistema em mais de 30 localidades e personalize temas claros/escuros.

### 🧭 [Capítulo 2: Guias de navegação e pastas](navigation_and_tabs.md) 
Mova-se facilmente pelas árvores de diretórios usando trilhas interativas, saltos de teclado (`Ctrl+\`, `Backspace`), navegação no histórico do trackpad com dois dedos, organização de várias guias com abertura de guias adjacentes e bloqueio de guias TC (`*`), conjuntos de espaços de trabalho favoritos de painel duplo (`cm_SaveFavoriteTabs`), marcadores de lista de favoritos de diretório (`Ctrl+D`), pesquisa rápida em pinyin chinês, máscaras de arquivo personalizadas (`Cmd+F10`/`Cmd+F11`) e modos de visualização flexíveis (breve, colunas completas, miniaturas, visualização em árvore e visualização de ramificação plana `Cmd+B`). 

### 📁 [Capítulo 3: Operações diárias de arquivos e fila](file_operations.md) 
Execute operações de arquivo rápidas e sólidas: copiar (`F5`), mover (`F6`), nova pasta (`F7`), excluir para a lixeira (`F8`), renomeação rápida in-line (`F2`) e cálculo ergonômico de espaço de diretório (`Alt+Shift+Return` /`⌥⇧⏎`). Seleções mestres de caracteres curinga e atributos, interoperabilidade de arrastar e soltar, resolução de conflitos de colisão, salvaguardas de preparação atômica contra perda de dados, permissões octais UNIX (`Alt+Enter`) e monitoramento de transferência assíncrona por meio da fila de operações em segundo plano (`cm_OperationsPanel`). 

### 👁️ [Capítulo 4: Lista universal e editores integrados](viewers_and_editors.md) 
Inspecione arquivos sem iniciar software pesado de terceiros. Use o Quick View (`Ctrl+Q` / `Cmd+Q`) para visualizações ao vivo do painel lateral e o Universal Lister (`F3`) para documentos do Word, planilhas, bancos de dados SQLite, blocos de notas Jupyter, EPUBs, código realçado por sintaxe, inspeção de bytes hexadecimais brutos (`2`), anotações de imagem e marca d'água (`F4`), leitor de documentos PDF e reprodutores de mídia de áudio/vídeo integrados com reprodução de áudio em segundo plano. Edite arquivos diretamente com o editor de texto integrado (`F4`) com uma barra de ferramentas de ação vetorial moderna e proteção para salvamento atômico.

### ⚡ [Capítulo 5: Ferramentas elétricas e automação](power_tools.md)

Automatize desafios complexos de gerenciamento de arquivos: multi-renomeação em lote (`Ctrl+M`) com tokens e substituição RegEx, comparação visual de arquivos lado a lado (`Meta+Shift+F12`), sincronização de diretório bidirecional (`Shift+F12`), pesquisa multifiltro avançada (`Alt+F7`) com "Feed to Listbox", Spotlight & Natural Comandos semânticos de linguagem (`/`), divisor e vinculador de arquivos, verificação de soma de verificação (MD5, SHA-256, CRC32), limpeza multipass segura (`cm_Wipe`) e terminal incorporado (`Ctrl+J`).

### 🌐 [Capítulo 6: Rede e sistemas de arquivos virtuais](network_and_vfs.md)

Trate servidores remotos e arquivos compactados como pastas locais comuns usando URIs `vfs://` unificados. Navegue dentro dos arquivos `.zip`, `.tar` e `.7z` sem descompactar, edite arquivos no local com reempacotamento automático ao vivo, crie arquivos criptografados (`Alt+F5`) e gerencie conexões persistentes através de FTP, SFTP (chaves SSH), WebDAV, compartilhamentos de rede SMB/Samba, Google Drive e armazenamento em nuvem do Dropbox.

### 🛠️ [Capítulo 7: Ferramentas do sistema e manutenção](system_tools.md)
Monitore o desempenho do sistema em tempo real na cápsula de status da barra de ferramentas ou no console de diagnóstico completo (`cm_SystemStatus`), analise o uso de armazenamento com treemaps interativos (`cm_DiskUsageAnalyzer`), limpe com segurança caches, logs e artefatos de desenvolvimento usando análise de risco em dois estágios (`cm_CleanSystem`) e execute desinstalação profunda de aplicativos, incluindo remoção de resíduos órfãos em `~/Library/` (`cm_UninstallApp`).

### ⚙️ [Capítulo 8: Preferências e personalização](preferences_and_customization.md)

Configure o ATBCmder para corresponder exatamente ao seu estilo de trabalho. Pesquise e vincule teclas de atalho primárias/secundárias com avisos de conflito em tempo real, personalize colunas de tabelas de arquivos e regras de ajuste automático, ajuste a sensibilidade de atualização automática do observador de arquivos, defina associações de extensão de arquivo personalizadas e exporte/importe perfis de configuração portáteis (`cm_ExportConfiguration`).

### ⌨️ [Capítulo 9: Referência mestre de atalhos de teclado](keyboard_shortcuts.md)

Guia abrangente de referência de atalhos de matriz dupla comparando atalhos nativos do macOS (modificadores `Cmd`) com teclas de função clássicas do Commander (`F1`-`F12`). Inclui instruções dedicadas para o comportamento do modificador `Fn` do teclado Apple e a configuração das "teclas de função padrão" do macOS.

### ❓ [Capítulo 10: Receitas práticas e solução de problemas](faq_howtos.md)

Orientações práticas e passo a passo para tarefas comuns do mundo real: sincronização de backups de diretório, renomeação em lote de bibliotecas de fotos de câmeras com carimbos de data e hora, montagem de unidades NAS de rede, atualização de arquivos de configuração em arquivos remotos e diagnóstico de erros de permissão de sandbox do macOS ou problemas de atualização automática.

### 📥 [Capítulo 11: Download e instalação](download.md)

Opções de instalação para macOS 12.0+ Monterey até Sequoia. A partir da v3.2.0, a edição da Mac App Store é destinada a Apple Silicon (`arm64`) no macOS 13.0+, enquanto instaladores DMG independentes separados `arm64` e `x86_64` (Intel) oferecem suporte ao macOS 12.0+.


### 📋 [Notas de versão](release_notes.md)

Registro cronológico completo de todas as versões do ATBCmder: novos recursos, otimizações de desempenho, suporte a plataformas e correções de bugs.

---

### 🔒 [Apêndice: Política de Privacidade e Segurança de Dados](privacy_policy.md)

Nosso compromisso fundamental com a privacidade do usuário: ATBCmder inclui zero rastreamento, zero registro telemétrico e zero análise de histórico. Todas as operações de arquivo, credenciais de rede e índices de pesquisa permanecem estritamente locais no seu Mac. 

--- 

<div align="center"> 
<p>Pronto para começar?</p> 
<p><strong><a href="getting_started.md">Prossiga para o Capítulo 1: Fundamentos e configuração do macOS &rarr;</a></strong></p> 
</div>
