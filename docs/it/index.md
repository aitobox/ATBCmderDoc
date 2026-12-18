# Benvenuto in ATBCmder

[![macOS](https://img.shields.io/badge/platform-macOS%2012%2B-blue.svg)](download.md) 
[![Architecture](https://img.shields.io/badge/arch-ARM64%20%7C%20x86__64-blue.svg)](download.md) 
[![Release](https://img.shields.io/badge/release-latest-green.svg)](release_notes.md) 
[![Privacy](https://img.shields.io/badge/telemetry-zero%20tracking-brightgreen.svg)](privacy_policy.md) 

<div align="center">
  <img src="images/treeview+thumbview.png" alt="Dimostrazione dell'interfaccia del file manager a doppio pannello ATBCmder" style="width: 100%; height: auto;">
</div>

Benvenuto nel portale di documentazione ufficiale di **ATBCmder**: il veloce file manager a doppio pannello, con tastiera, progettato specificamente per macOS. ATBCmder unisce la tradizione di velocità e comando dei file manager ortodossi (Total Commander, Double Commander, Norton Commander) con il moderno design macOS, l'integrazione nativa del sistema e strumenti avanzati. 

---

## La filosofia del doppio pannello

I tradizionali file manager desktop a finestra singola come macOS Finder costringono gli utenti a un ciclo infinito di apertura di finestre sovrapposte, perdita di traccia delle cartelle di origine e di destinazione e rischio di cadute accidentali in sottocartelle sbagliate. 

```
Esplorazione tradizionale (Finder):
┌────────────────────────┐      ┌────────────────────────┐
│ Cartella A (Dov'ero?)  │ ──?  │ Cartella B (Quale?)    │  → Finestre sovrapposte, perdita
└────────────────────────┘      └────────────────────────┘    di fuoco e rilasci errati

Il metodo ATBCmder (Doppio pannello ortodosso):
┌───────────────────────────────┬───────────────────────────────┐
│    PANNELLO ATTIVO (Sorgente) │   PANNELLO INATTIVO (Destin.) │
│  File in attesa di azione     │  Destinazione chiara e certa  │
│  [ Copia / Sposta / Diff/Sync ═════════════════════════════► ]│
└───────────────────────────────┴───────────────────────────────┘
```
 

ATBCmder risolve questo problema attraverso il **paradigma del doppio pannello sorgente-destinazione**: 

- **Orientamento visivo immediato e costante**: due visualizzazioni di directory indipendenti sono sempre visibili una accanto all'altra. 
- **Operazioni direzionali prevedibili**: quando attivi Copia (`F5`) o Sposta (`F6`), ATBCmder trasferisce automaticamente gli elementi dal **Pannello attivo** (dove si trova il cursore) al **Pannello inattivo** (la vista opposta). Nessun trascinamento, nessuna ipotesi, nessuna ricerca di finestre di destinazione nascoste. 
- **Velocità tastiera**: tieni le mani sulla tastiera. Scorri le directory, seleziona i file con caratteri jolly, ispeziona gli archivi ed esegui trasformazioni batch in millisecondi. 
- **Zero Finder Window Clutter**: una finestra gestisce tutto: volumi locali, server di rete (FTP, SFTP, SMB, WebDAV), contenuti di archivio (`.zip`, `.7z`, `.tar`) e code di trasferimento in background. 

---

## Tour e punti di riferimento dell'interfaccia visiva

ATBCmder organizza la potenza in un layout pulito e intuitivo progettato per darti una consapevolezza situazionale istantanea di entrambe le directory. 

```
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│ [1] Barra dei menu: File   Seleziona   Comandi   Mostra   Configurazione   Aiuto         │
├──────────────────────────────────────────────────────────────────────────────────────────┤
│ [2] Barra strumenti: [🔍 Cerca]  [⚡ Coda]  [⚙️ Impostazioni]  [📁 Barra unità]          │
├─────────────────────────────────────────────┬────────────────────────────────────────────┤
│ [3] Percorso: 🏠 > Users > brain > work     │ [3] Percorso: 💾 > Volumes > Backup        │
├─────────────────────────────────────────────┼────────────────────────────────────────────┤
│ [4] Schede: [Progetto Alfa ✕] [Docs] [+]    │ [4] Schede: [Archivio 2026 ✕] [+]          │
├──────────────────────────────────────┬──────┼────────────────────────────────────────────┤
│ [5] Pannello sinistro (Attivo / Orig)│ [6]  │ [5] Pannello destro (Inattivo / Destin.)   │
│ 📁 .. [Cartella superiore]           │  M   │ 📁 .. [Cartella superiore]                 │
│ 📁 assets                            │  E   │ 📁 archive_2025                            │
│ 📁 src                               │  D   │ 📁 release_builds                          │
│ 📄 Cargo.toml             1.2 KB     │  I   │ 📄 CHANGELOG.md                 14.8 KB    │
│ 📄 main.rs                8.4 KB     │  A   │ 📄 README.md                     4.1 KB    │
│ 📄 config.json            2.1 KB     │      │ 📦 backup_bundle.zip           128.4 MB    │
│                                      │      │                                            │
├──────────────────────────────────────┴──────┴────────────────────────────────────────────┤
│ [7] Barra di stato: 6 elementi | 2 selezionati   │ Disco: 142.6 GB liberi / 494.3 GB      │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

### Riferimento al punto di riferimento dell'interfaccia utente

1. **Barra dei menu e integrazione nativa di macOS (`[1]`)**: supporto completo del menu dell'applicazione macOS, scorciatoie standard (`⌘,`, `⌘Q`, `⌘W`) e accesso completo al menu per ogni comando interno di Commander (`cm_*`). 
2. **Barra degli strumenti principale e funzioni di avvio rapido (`[2]`)**: accesso immediato con un clic a Ricerca (`Alt+F7`), Coda di trasferimento in background (`cm_OperationsPanel`), Preferenze (`Cmd+,`) e selettori di unità. 
3. **Barra del percorso breadcrumb interattiva (`[3]`)**: fare clic su qualsiasi segmento di directory nel percorso per passare direttamente alla gerarchia, fare clic sulla freccia per sfogliare le cartelle di pari livello o fare clic sul pulsante a matita **Inserisci percorso completo e vai** (`btn_edit_path` / `Cmd+Shift+G` / `cm_EditPath`) per incollare e passare direttamente a qualsiasi cartella o file.
4. **Schede cartella e aree di lavoro (`[4]`)**: apre schede adiacenti (`Cmd+T`), chiude schede (`Cmd+W`), attiva/disattiva il blocco delle schede con `Cmd+K` (`cm_ToggleLockTab` con `*` badge) insieme ai collegamenti visibili del menu contestuale di macOS e salvare intere aree di lavoro con scheda a doppio pannello (`cm_SaveFavoriteTabs` / `Cmd+Shift+D`).
5. **Dual File Panels (`[5]`)**: tabelle di file indipendenti basate su icone vettoriali Semantic Lucide e una cache singleton condivisa. Dispone di navigazione nella cronologia del trackpad con due dita, ricerca rapida Pinyin cinese con confini arbitrari, maschere di file personalizzate (`Cmd+F11` / `Cmd+F10`) e cambio istantaneo della messa a fuoco con `Tab`. 
6. **Barra degli strumenti centrale e divisore trascinabile (`[6]`)**: una striscia verticale ad azione rapida posizionata direttamente sul divisore del pannello. Fornisce trigger con un clic per Visualizza (`F3`), Modifica (`F4`), Copia (`F5`), Sposta (`F6`), Nuova cartella (`F7`), Elimina (`F8`), Cancella e scambia i pannelli (`cm_Exchange`). Trascina il divisore a sinistra o a destra per ridimensionare i pannelli. 
7. **Barra di stato e misuratore di spazio di archiviazione dell'unità (`[7]`)**: mostra il conteggio dei file in tempo reale, le statistiche degli elementi selezionati, le dimensioni dei byte aggregati, l'autorizzazione dell'unità cloud persistente (OneDrive, Google Drive, iCloud) e un indicatore della capacità di archiviazione del volume attivo con calcolo dello spazio libero.

---

## Vetrina delle interfacce

Esplora le capacità di ATBCmder attraverso le caratteristiche principali:

### Doppi pannelli e visualizzazione ad albero

![Tree View and Thumbnail Display](images/treeview+thumbview.png)  
*Layout a doppio pannello con struttura delle directory e anteprima in miniatura.*

### Barra degli strumenti di azione rapida centrale

![Middle Toolbar](images/middle_toolbar.png)  
*Striscia di azione rapida: Visualizza, Modifica, Copia, Sposta, MkDir, Elimina, Cancella.*

### Comandi in linguaggio naturale

![Natural Language File Search](images/semantic_command.png)  
*Ricerca istantanea basata su macOS Spotlight e analisi delle query semantiche.*

### Vista ad albero piatto (Flat Branch View) ricorsiva

![Flat View of Nested Directories](images/branch_view.png)  
*Vista ramo (`Cmd+B`) che mostra i contenuti nidificati in un unico elenco semplice.*

### VFS di rete e remoto

![Network VFS](images/network_vfs.png)  
*Connettiti a condivisioni di rete FTP, SFTP, WebDAV e SMB/Samba.*

### Archivio VFS (nessuna estrazione necessaria)

![Archive VFS](images/archive_vfs.png)  
*Sfoglia e modifica gli archivi ZIP, TAR, 7z come cartelle standard.* 

---

## Scegli il tuo percorso

Che tu non abbia mai toccato uno strumento a doppio pannello prima o che tu abbia trascorso due decenni utilizzando Total Commander, ATBCmder fornisce un percorso ottimizzato per il futuro:

### 🟢 Traccia A: Nuovo ai file manager a doppio pannello?

*Benvenuti in un modo più rapido e pulito di gestire i file su macOS.* 

Se provieni da Finder o da sistemi operativi desktop standard, i file manager ortodossi potrebbero inizialmente sembrare poco familiari. Una volta appresi gli schemi principali, non vorrai più tornare a trascinare file su finestre sparse: 

1. **Inizia con i concetti fondamentali**: leggi il [Capitolo 1: Nozioni fondamentali e configurazione di macOS](getting_started.md) per comprendere i pannelli attivi e inattivi, la barra degli strumenti centrale e la concessione delle autorizzazioni del disco di macOS. 
2. **Operazioni quotidiane principali**: scopri come copiare, spostare, rinominare ed eliminare senza toccare il mouse nel [Capitolo 3: Operazioni giornaliere sui file e coda](file_operations.md). 
3. **Anteprima di tutto all'istante**: scopri come visualizzare in anteprima le immagini, ascoltare file audio, leggere il codice e controllare i PDF premendo un solo tasto nel [Capitolo 4: Universal Lister & Editors](viewers_and_editors.md). 
4. **Segui le guide pratiche**: Consulta i flussi di lavoro quotidiani e le domande frequenti nel [Capitolo 10: Ricette pratiche e risoluzione dei problemi](faq_howtos.md).

---

### ⚡ Traccia B: Migrazione da Total Commander/Double Commander?

*Tutta la potenza e i riflessi della tastiera che conosci, progettati nativamente per macOS.* 

ATBCmder è stato creato per portare l'autentica esperienza di Commander sui moderni macOS senza eseguire goffi X11, wine wrapper o porte legacy non mantenute: 

1. **Padroneggia le scorciatoie a doppia matrice**: Consulta la nostra guida comparativa completa nel [Capitolo 9: Guida rapida alle scorciatoie da tastiera](keyboard_shortcuts.md).
2. **Sfrutta strumenti avanzati**: utilizzare lo strumento di ridenominazione multipla batch (`Ctrl+M`), Diff. file affiancati (`Meta+Shift+F12`), Sincronizzazione cartelle (`Shift+F12`) e Ricerca avanzata nel [Capitolo 5: Strumenti elettrici e automazione](power_tools.md). 
3. **Connettiti a sistemi remoti e virtuali**: sfoglia e modifica direttamente all'interno degli archivi `.zip` e `.tar` con repacking in tempo reale o gestisci server remoti tramite SFTP, SMB e WebDAV nel [Capitolo 6: File system virtuali e rete](network_and_vfs.md). 
4. **Monitora il sistema e gestisci l'archiviazione**: Usa la capsula di stato in tempo reale (`⌘⇧M`), l'analizzatore di disco Treemap (`⌘⇧D`), il pulitore di sistema sicuro (`⌘⇧C`) e il disinstallatore approfondito di applicazioni (`⌘⇧U`) nel [Capitolo 7: Strumenti di sistema e manutenzione](system_tools.md).
5. **Personalizza ed esporta la configurazione**: Riassegna i comandi, configura l'aggiornamento automatico ed esporta la configurazione XML nel [Capitolo 8: Preferenze e personalizzazione](preferences_and_customization.md).

---

## Sommario principale

Esplora la suite completa di documentazione ATBCmder:

### 🚀 [Capitolo 1: Nozioni fondamentali e configurazione di macOS](getting_started.md)

Comprendi la filosofia del doppio pannello, esplora l'anatomia dell'interfaccia, configura le autorizzazioni della sandbox dell'app macOS tramite l'assistente di onboarding (`cm_GrantFilesystemAccess`), imposta le sostituzioni della lingua di sistema in oltre 30 impostazioni locali e personalizza i temi Chiaro/Scuro.

### 🧭 [Capitolo 2: Navigazione e schede delle cartelle](navigation_and_tabs.md) 
Muoviti facilmente tra gli alberi delle directory utilizzando breadcrumb interattivi, spostamenti tramite tastiera (`Ctrl+\`, `Backspace`), navigazione nella cronologia con due dita sul trackpad, organizzazione a più schede con apertura di schede adiacenti e blocco delle schede TC (`*`), set di aree di lavoro preferite a doppio pannello (`cm_SaveFavoriteTabs`), Hotlist di directory segnalibri (`Ctrl+D`), ricerca rapida Pinyin cinese, maschere di file personalizzate (`Cmd+F10`/`Cmd+F11`) e modalità di visualizzazione flessibili (breve, colonne intere, miniature, visualizzazione ad albero e visualizzazione a ramo piatto `Cmd+B`). 

### 📁 [Capitolo 3: Operazioni giornaliere sui file e coda](file_operations.md) 
Esegui operazioni sui file veloci e affidabili: Copia (`F5`), Sposta (`F6`), Nuova cartella (`F7`), Elimina nel cestino (`F8`), ridenominazione rapida in linea (`F2`) e calcolo ergonomico dello spazio delle directory (`Alt+Shift+Return` / `⌥⇧⏎`). Selezioni principali di caratteri jolly e attributi, interoperabilità drag-and-drop, risoluzione dei conflitti di collisione, protezioni di staging atomico contro la perdita di dati, autorizzazioni ottali UNIX (`Alt+Enter`) e monitoraggio del trasferimento asincrono tramite la coda delle operazioni in background (`cm_OperationsPanel`). 

### 👁️ [Capitolo 4: Lister universale ed editor integrati](viewers_and_editors.md) 
Ispeziona i file senza avviare pesanti software di terze parti. Utilizza Quick View (`Ctrl+Q` / `Cmd+Q`) per anteprime in tempo reale sul pannello laterale e Universal Lister (`F3`) per documenti Word, fogli di calcolo, database SQLite, notebook Jupyter, EPUB, codice con evidenziazione della sintassi, ispezione dei byte esadecimali non elaborati (`2`), annotazioni di immagini e filigrana (`F4`), lettore di documenti PDF e lettori multimediali audio/video integrati con riproduzione audio in background. Modifica i file direttamente con l'editor di testo integrato (`F4`) dotato di una moderna barra degli strumenti per le azioni vettoriali e protezione del salvataggio atomico.

### ⚡ [Capitolo 5: Utensili elettrici e automazione](power_tools.md)

Automatizza le complesse sfide di gestione dei file: ridenominazione multipla batch (`Ctrl+M`) con token e sostituzione RegEx, differenza visiva dei file affiancati (`Meta+Shift+F12`), sincronizzazione bidirezionale delle directory (`Shift+F12`), ricerca multifiltro avanzata (`Alt+F7`) con "Feed to Listbox", comandi semantici Spotlight e linguaggio naturale (`/`), divisore e linker file, verifica checksum (MD5, SHA-256, CRC32), cancellazione sicura multi-pass (`cm_Wipe`) e terminale incorporato (`Ctrl+J`).

### 🌐 [Capitolo 6: File system virtuali e rete](network_and_vfs.md)

Tratta i server remoti e gli archivi compressi come normali cartelle locali utilizzando URI `vfs://` unificati. Naviga all'interno degli archivi `.zip`, `.tar` e `.7z` senza decomprimerli, modifica i file sul posto con il repacking automatico in tempo reale, crea archivi crittografati (`Alt+F5`) e gestisci connessioni persistenti su FTP, SFTP (chiavi SSH), WebDAV, SMB/Samba condivisioni di rete, Google Drive e archiviazione cloud Dropbox.

### 🛠️ [Capitolo 7: Strumenti di sistema e manutenzione](system_tools.md)
Monitora le prestazioni del sistema in tempo reale dalla capsula di stato della barra degli strumenti o dalla console di diagnostica completa (`cm_SystemStatus`), analizza lo spazio di archiviazione con treemap interattive (`cm_DiskUsageAnalyzer`), elimina in sicurezza cache, log e artefatti di sviluppo tramite analisi del rischio a due fasi (`cm_CleanSystem`) ed esegui la disinstallazione approfondita delle applicazioni inclusa la rimozione dei residui orphelins in `~/Library/` (`cm_UninstallApp`).

### ⚙️ [Capitolo 8: Preferenze e personalizzazione](preferences_and_customization.md)

Configura ATBCmder per adattarlo esattamente al tuo stile di lavoro. Cerca e associa tasti di scelta rapida primari/secondari con avvisi di conflitto in tempo reale, personalizza le colonne della tabella dei file e le regole di adattamento automatico, regola la sensibilità dell'aggiornamento automatico del watcher dei file, definisce associazioni di estensioni di file personalizzate ed esporta/importa profili di configurazione portatili (`cm_ExportConfiguration`).

### ⌨️ [Capitolo 9: Guida rapida alle scorciatoie da tastiera](keyboard_shortcuts.md)

Guida completa di riferimento alle scorciatoie a doppia matrice che confronta le scorciatoie native di macOS (modificatori `Cmd`) con i classici tasti funzione di Commander (`F1`-`F12`). Include istruzioni dedicate per il comportamento del modificatore `Fn` della tastiera Apple e la configurazione dei "tasti funzione standard" di macOS.

### ❓ [Capitolo 10: Ricette pratiche e risoluzione dei problemi](faq_howtos.md)

Procedure dettagliate dettagliate per attività comuni nel mondo reale: sincronizzazione dei backup di directory, ridenominazione in batch delle librerie di foto della fotocamera con timestamp, montaggio di unità NAS di rete, aggiornamento dei file di configurazione all'interno di archivi remoti e diagnosi di errori di autorizzazione sandbox di macOS o problemi di aggiornamento automatico.

### 📥 [Capitolo 11: Download e installazione](download.md)

Opzioni di installazione per macOS 12.0+ Monterey fino a Sequoia. A partire dalla v3.2.0, l'edizione Mac App Store è destinata ad Apple Silicon (`arm64`) su macOS 13.0+, mentre i programmi di installazione DMG standalone separati `arm64` e `x86_64` (Intel) supportano macOS 12.0+. 


### 📋 [Note sulla versione](release_notes.md)

Registro cronologico completo di tutte le versioni di ATBCmder: nuove funzionalità, ottimizzazioni delle prestazioni, supporto delle piattaforme e correzioni di bug.

---

### 🔒 [Appendice: Informativa sulla privacy e sicurezza dei dati](privacy_policy.md)

Il nostro impegno fondamentale per la privacy degli utenti: ATBCmder include zero tracking, zero logging telemetrico e zero analisi di background. Tutte le operazioni sui file, le credenziali di rete e gli indici di ricerca rimangono strettamente locali sul tuo Mac. 

--- 

<div align="center"> 
<p>Pronto per iniziare?</p> 
<p><strong><a href="getting_started.md">Procedi al capitolo 1: Nozioni fondamentali e configurazione di macOS &rarr;</a></strong></p> 
</div>
