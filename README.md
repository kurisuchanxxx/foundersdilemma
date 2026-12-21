# Founder's Dilemma

**A free startup business game for university classrooms.** Teams found a startup, search for product-market fit, raise capital and face the founder's dilemmas, round after round. Runs in the browser, no install, no server. [English summary below](#english).

[![Play now in the browser](https://img.shields.io/badge/%E2%96%B6%20Play%20now-in%20the%20browser-1f6feb?style=for-the-badge)](https://kurisuchanxxx.github.io/foundersdilemma/play/)
[![Course kit for instructors](https://img.shields.io/badge/Course%20kit-for%20instructors-2ea043?style=for-the-badge)](docs/corso/README.md)
[![Website](https://img.shields.io/badge/Website-overview-555?style=for-the-badge)](https://kurisuchanxxx.github.io/foundersdilemma/)

![Founder's Dilemma in 25 seconds: a new game, the dashboard, decisions, market, funding and the end-of-round recap](docs/img/demo.gif)

> **Teaching entrepreneurship?** The game comes with a full course kit in English and Italian (six sessions, slides with teacher notes, instructor guide, student manual, rubrics). Free for non-commercial teaching. Using it in class, or want a demo session? [Open an issue](https://github.com/kurisuchanxxx/foundersdilemma/issues) or [get in touch](https://ctrlstudio.it).

---

**Business game di startup venturing per l'aula universitaria.** I team fondano una startup, cercano il product-market fit, assumono, raccolgono capitali e affrontano i dilemmi del fondatore (ricco o re?), da soli contro i bot oppure in classe, round dopo round.

Gira su **macOS** (Apple silicon e Intel), **Windows** e, come file unico, in **qualsiasi browser**. Interfaccia in inglese (predefinita) e in italiano; la scelta si cambia dalla schermata iniziale e resta salvata. Il link `play/?lang=it` apre direttamente in italiano.

**Gioca subito online: [kurisuchanxxx.github.io/foundersdilemma/play](https://kurisuchanxxx.github.io/foundersdilemma/play/)** (nessuna installazione, funziona anche da smartphone).

Pagina di presentazione, da condividere con docenti e interessati: [kurisuchanxxx.github.io/foundersdilemma](https://kurisuchanxxx.github.io/foundersdilemma/).

![Cruscotto](docs/img/dashboard.png)

## Indice

- [Cosa si impara](#cosa-si-impara)
- [Installazione](#installazione)
- [Modalità di gioco](#modalità-di-gioco)
- [Materiali per il corso](#materiali-per-il-corso)
- [Sviluppo](#sviluppo)
- [Architettura](#architettura)
- [Pubblicare una nuova versione](#pubblicare-una-nuova-versione)
- [Licenza](#licenza)
- [English](#english)

## Cosa si impara

Ogni meccanica del gioco corrisponde a un concetto del corso, con la relativa scheda nella sezione **Impara** dell'app:

| Area | Nel gioco | Riferimenti |
|---|---|---|
| Lean startup e customer discovery | MVP, interviste, smoke test, pivot | Ries, Blank |
| Product-market fit | Punteggio PMF e test di Sean Ellis (40% molto delusi) | Ellis, Andreessen |
| Diffusione dell'innovazione | Segmenti di Rogers, chasm alla maggioranza anticipatrice, testa di ponte (nicchia, mercato ampio, premium) | Rogers, Moore |
| Unit economics e prezzo | CAC, LTV, churn, payback, margine lordo, elasticità; abbonamento, freemium o a consumo | Ramanujam e Tacke |
| Finanza della startup | Bandi, prestiti, crowdfunding, SAFE, round prezzati, option pool, waterfall; investitori con posti e capitale limitati, contesi tra i team | Feld e Mendelson |
| Team e fondatori | Archetipi, divisione delle quote, vesting e cliff, aste per i talenti | Wasserman |
| Il dilemma del fondatore | 27 dilemmi ispirati a casi reali, controllo del CdA, classifica Ricco o Re | Wasserman |
| Strategia e concorrenza | Concorrenti esterni che reagiscono, partnership e acquisizioni tra team | Porter, Brandenburger e Nalebuff |
| Etica | Eventi di mercato, reputazione, scelte con conseguenze differite | |

## Installazione

Le versioni pronte si scaricano dalla pagina **Releases** del repository:

| Sistema | File | Note al primo avvio |
|---|---|---|
| macOS 11 o successivo | `Founder’s Dilemma_x.y.z_universal.dmg` | L'app non è firmata da un Apple Developer ID: apri il file, trascina l'app in Applicazioni, poi clic destro sull'app > **Apri** > **Apri**. Su macOS 15 o successivo: Impostazioni di Sistema > Privacy e sicurezza > **Apri comunque**. |
| Windows 10/11 | `..._x64-setup.exe` (consigliato) oppure `.msi` | SmartScreen può mostrare un avviso: **Ulteriori informazioni** > **Esegui comunque**. Il programma d'installazione usa WebView2, già presente su Windows 11. |
| Linux | `.AppImage` o `.deb` | |
| Qualsiasi browser | `FoundersDilemma-web.html` | Un unico file che si apre con un doppio clic, anche offline. Comodo da caricare su Moodle o su una cartella condivisa. |

I salvataggi restano sul computer (database locale dell'app o del browser) e si possono esportare come file `.fdgame.json` dalla schermata **Impostazioni e salvataggio**.

Per firmare le app (niente avvisi al primo avvio) servono un certificato Apple Developer e uno per Windows: si configurano come secret del repository seguendo la [guida di Tauri](https://v2.tauri.app/distribute/sign/macos/).

## Modalità di gioco

| Modalità | Per chi | Come funziona |
|---|---|---|
| **Solo contro bot** | Studio individuale, compiti a casa | Un team contro concorrenti AI con tre stili (lean, steady, blitz). |
| **Hot-seat** | Aula con un solo computer o un proiettore | I team si alternano sullo stesso computer. Una schermata di privacy nasconde i dati finché il team non li apre; con il PIN del docente solo il docente apre la console e avanza i round. |
| **Classe (file)** | Ogni team con il proprio portatile | Nessun server: il docente condivide il file di partita, ogni team rimanda un piccolo file di decisioni, il docente li importa, avanza il round e condivide il nuovo file. |

La console docente offre timer del round, vista proiettore, eventi a sorpresa e spunti di discussione; da *Impostazioni e salvataggio* e dai *Risultati finali* si esportano i CSV (storico, classifica, decisioni) per la valutazione. Con lo stesso **seed** e gli stessi settori due classi partono dallo stesso mercato e vedono gli stessi eventi macroeconomici; con le stesse decisioni la partita si ripete identica.

## Coinvolgimento degli studenti

Uno strato di gioco che non tocca la classifica economica ma tiene alta l'attenzione tra un round e l'altro:

| Elemento | Cosa fa |
|---|---|
| **Team da 1 a 4 fondatori** | Ogni studente impersona un fondatore con nome, archetipo e avatar: cartoon componibile (sfondo, pelle, capelli, occhi, bocca, accessori) oppure una foto caricata, trascinata o incollata, ritagliata e tenuta piccola. Il terzo e il quarto fondatore aggiungono capacità ridotta, così i team numerosi non sono avvantaggiati. |
| **Logo e brand** | Icone, una galleria di 24 marchi pronti nel colore del brand, uno studio per comporre il proprio logo con pezzi, colori, posizione, rotazione e opacità, oppure il caricamento di un'immagine. |
| **Sfide del round** | Tre sfide per round (facile, media, difficile) con XP bonus, serie di round consecutivi premiate e livelli da *Sognatore da garage* a *Leggenda delle startup*. |
| **Sfide di squadra** | Ogni round una gara tra tutti i team (sprint dell'MRR, corsa ai clienti, duello della retention, coppa del morale...) con podio, coppa e XP per i primi tre. |
| **Rete dei fondatori** | Fino a due azioni per round verso gli altri team: shout-out, mentorship, sfottò e tentativi di soffiare talenti. Le relazioni tra team ricordano quello che è successo e tutto finisce nelle news. |
| **Recap animato** | A fine round: XP guadagnati, salita di livello con coriandoli, sfide spuntate e podio della sfida di squadra. |

### Schermate

| Decisioni del round con proiezione | Console del docente (modalità Classe) |
|---|---|
| ![Decisioni](docs/img/decisioni.png) | ![Console docente](docs/img/console-docente.png) |
| **Debriefing finale: Ricco o Re?** | **Simulatore del waterfall (complessità Avanzata)** |
| ![Risultati](docs/img/risultati.png) | ![Waterfall](docs/img/waterfall.png) |

## Materiali per il corso

La cartella [`docs/corso`](docs/corso/README.md) contiene il pacchetto da presentare all'università:

1. [Proposta di modulo](docs/corso/01-proposta-modulo.md) ([English](docs/corso/01-module-proposal-en.md)): obiettivi formativi (descrittori di Dublino), CFU, struttura e valutazione.
2. [Piano delle sessioni](docs/corso/02-piano-sessioni.md) ([English](docs/corso/02-session-plan-en.md)): sei incontri, con teoria, round di gioco e debriefing.
3. [Guida per il docente](docs/corso/03-guida-docente.md) ([English](docs/corso/03-instructor-guide-en.md)): preparazione, conduzione e problemi frequenti.
4. [Manuale dello studente](docs/corso/04-manuale-studente.md) ([English](docs/corso/04-student-manual-en.md)).
5. [Valutazione e rubriche](docs/corso/05-valutazione-e-rubriche.md) ([English](docs/corso/05-assessment-and-rubrics-en.md)), con i modelli di decision memo e report finale.
6. [Il modello di simulazione](docs/corso/06-modello-di-simulazione.md): formule, parametri e collegamento con la teoria (solo in italiano).
7. [Slide](docs/slide/README.md): la presentazione del gioco e le lezioni dei sei incontri con le note per il docente, in italiano e in inglese.

Tutto il pacchetto, tranne il modello di simulazione, è disponibile anche in inglese: il modulo si può proporre e tenere in un corso in lingua inglese.

## Sviluppo

Requisiti: [Node.js](https://nodejs.org) 22 o successivo. Per l'app desktop anche [Rust](https://rustup.rs) stabile e i [prerequisiti di Tauri](https://v2.tauri.app/start/prerequisites/) (su macOS gli Xcode Command Line Tools, su Windows i Build Tools di Visual Studio con il carico di lavoro C++).

```bash
npm ci                    # dipendenze
npm run dev               # versione web su http://localhost:1420
npm run desktop:dev       # app desktop in sviluppo (Tauri)
npm run desktop:build     # installer per il sistema in uso (src-tauri/target/release/bundle)
npm run build:single      # dist-single/index.html, il gioco in un solo file
npm test                  # test del motore (Vitest)
npm run e2e               # test end-to-end nel browser (con npm run dev avviato)
npm run balance           # simulazione Monte Carlo per il bilanciamento
```

## Architettura

```
src/core/       motore di simulazione deterministico in TypeScript, senza dipendenze dall'interfaccia
  data/         settori, archetipi dei fondatori, investitori, candidati, eventi, dilemmi, obiettivi
  engine/       round mensili, prodotto e PMF, mercato, team e assunzioni, finanza e cap table, valutazione, bot
src/ui/         interfaccia React (viste, componenti, grafici, glossario, testi IT/EN)
src/platform/   salvataggi (IndexedDB) e file (dialoghi nativi su desktop, download nel browser)
src-tauri/      guscio desktop Tauri v2 (Rust): finestra, dialoghi di apertura e salvataggio
tests/          test unitari del motore ed end-to-end (Playwright)
scripts/        bilanciamento Monte Carlo e tracce di partite
landing/        pagina di presentazione statica (HTML, CSS e screenshot), radice del sito su GitHub Pages
legacy/         il blueprint originale in Swift/SwiftUI (VentureSim) e i video del mockup
```

Il motore è una funzione pura dello stato e delle decisioni: ogni estrazione casuale usa un generatore con seed derivato da (seed della partita, round, scopo, azienda), quindi le partite si possono riprodurre, confrontare tra classi e verificare.

## Pubblicare una nuova versione

1. Aggiorna la versione in `package.json`, `src-tauri/Cargo.toml` e `src-tauri/tauri.conf.json`.
2. Crea e pubblica un tag: `git tag v2.0.0 && git push origin v2.0.0`.
3. Il workflow **Desktop apps** compila macOS (universale), Windows e Linux e crea una release in bozza con gli installer e il file web. Controlla la bozza e pubblicala.

Il workflow **CI** controlla tipi, test unitari, build e test end-to-end a ogni push. Il workflow **Web version on GitHub Pages** pubblica il sito sul branch `gh-pages` a ogni push su `main` (oppure a mano da Actions): la pagina di presentazione (`landing/`) alla radice e la versione browser del gioco in `/play/`.

## Licenza

- **Codice** (gioco, motore, app desktop): [PolyForm Noncommercial 1.0.0](LICENSE.md). Si può usare, studiare e modificare per scopi non commerciali; l'uso commerciale richiede il permesso dell'autore.
- **Materiali del corso** (`docs/`): [Creative Commons BY-NC-SA 4.0](docs/LICENSE.txt). Si possono condividere e adattare citando la fonte, senza scopi commerciali e con la stessa licenza.

Per usi commerciali (ad esempio corsi a pagamento tenuti da altri) contattare l'autore tramite GitHub.

## English

**Founder's Dilemma** is a startup venturing business simulation for university courses. Teams found a startup, search for product-market fit, hire, raise money and face the founder's dilemmas (Rich vs King), solo against bots, hot-seat on one computer, or as a class exchanging files with the instructor (no server needed). It runs on macOS, Windows, Linux and in any browser as a single HTML file, in English and Italian.

- **Download**: see the repository Releases (unsigned builds: on macOS right click > Open; on Windows SmartScreen > More info > Run anyway).
- **Engagement layer**: teams of one to four founders with cartoon or photo avatars, a logo gallery and studio, three XP challenges per round, a showdown between teams every round, a founder network (shout-outs, mentorship, taunts, poaching) and an animated round recap. XP never changes the economic ranking.
- **Develop**: `npm ci`, `npm run dev` (web) or `npm run desktop:dev` (Tauri, needs Rust), `npm test`, `npm run e2e`.
- **Teach**: the course package is in [`docs/corso`](docs/corso/README.md#in-english), in English and Italian: [module proposal](docs/corso/01-module-proposal-en.md), [session plan](docs/corso/02-session-plan-en.md), [instructor guide](docs/corso/03-instructor-guide-en.md), [student manual](docs/corso/04-student-manual-en.md) and [assessment and rubrics](docs/corso/05-assessment-and-rubrics-en.md). The [slides](docs/slide/README.md#teaching-pack-in-english-six-3-hour-sessions) for the six sessions, with teacher notes, are in both languages too. The simulation model is documented in Italian only for now.

The deterministic TypeScript engine (`src/core`) is a rewrite and expansion of the original Swift/SwiftUI blueprint kept in `legacy/`.

License: code under PolyForm Noncommercial 1.0.0 (`LICENSE.md`), course materials under CC BY-NC-SA 4.0 (`docs/LICENSE.txt`). Commercial use requires the author's permission.
