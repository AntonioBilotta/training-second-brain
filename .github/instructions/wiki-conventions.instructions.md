---
description: "Conventions for files in the LLM Wiki (`wiki/`) and sources in `raw/`. Covers YAML frontmatter, snake_case naming, Obsidian syntax (wikilinks, callouts), cross-reference discipline, and the `raw/` immutability rule. Auto-loaded when working on any file under wiki/** or raw/**."
applyTo: "wiki/**,raw/**"
---

# LLM Wiki — Conventions

These conventions apply to every file inside `wiki/` (LLM-maintained markdown) and `raw/` (immutable sources). They are auto-loaded by VS Code Copilot when working on matching files.

## Fundamental rule

**Never modify anything under `raw/`.** It is the user's immutable source of truth. Read from `raw/`; write only to `wiki/`.

> [!important] Eccezioni: il plugin Training App e la cartella del microciclo
> I file di seduta in `raw/journal/` li scrive il plugin Obsidian **Training App**: "Prepara seduta" crea il file di una seduta, "Invia seduta" lo riscrive dalla seduta registrata nel backend. Al checkpoint di fine microciclo `.github/scripts/genera_sedute.py --solo-cartella` crea la cartella vuota del microciclo successivo. Claude non modifica mai un file di seduta. Vedi *Sedute e plugin Training App* sotto.

## Wiki page format

Every page under `wiki/` (except `index.md` and `log.md`) must start with YAML frontmatter:

```yaml
---
type: entity | concept | source | analysis | goal | pattern | reflection
creation_date: YYYY-MM-DD   # date the page was created in the wiki
update_date: YYYY-MM-DD     # bumped on every edit
source_date: YYYY-MM-DD     # source pages only, optional: original publication date (used by lint stale-detection)
related_sources: []         # list of bare page names under wiki/sources/ (no `[[...]]` wrapping)
tags: []
---
```

`index.md` uses `type: index`; `log.md` has no frontmatter (append-only chronological log); `overview.md` uses `type: overview`.

> [!note] Date fields (`creation_date`, `update_date`, `source_date`) are written as ISO strings but a YAML parser (e.g. PyYAML `safe_load`) returns them as `datetime.date` objects, not strings. This is round-trip stable (ISO re-serializes identically). Consumers that compare dates should use date comparison, not string equality.

## Naming

- Use `snake_case` for all file names. Examples: `entity_name.md`, `key_concept.md`, `authentication_flow.md`.
- Use lowercase for tags and folder names.

## Obsidian conventions

- Internal links: `[[file_name]]` (no `.md` extension).
- Callouts: `> [!note]`, `> [!warning]`, `> [!important]`, `> [!tip]`.
- Contradictions between sources: `> [!warning] Contradiction: <detail>` on the affected page.
- Stale claims flagged by lint: `> [!warning] Stale: <detail>`.
- Images: place in `raw/assets/`, reference as `![[raw/assets/image_name.png]]`.
- Code blocks: use a language tag when possible (e.g. ` ```yaml `, ` ```bash `). Do not embed secrets, credentials, or API keys.

## Cross-reference discipline

- Always cite the source when writing a factual statement on a wiki page (link to the corresponding `wiki/sources/<name>` page).
- When updating a piece of data, check whether other pages report the same and update them together.
- When creating a page, add an entry to the appropriate section of `wiki/index.md` and append a line to `wiki/log.md`.

## Domain conventions

This wiki may contain personal or sensitive information. Treat all pages as personal-scope. When flagging emotional patterns, prefer descriptive language over diagnostic labels. Do not commit to a public git remote without review.

### `raw/` subfolders

- `journal/` — voci diario datate, raggruppate per **periodo** dentro l'anno:
  - **Periodo di un programma**: `raw/journal/YYYY/da <YYYY-MM-DD> a <YYYY-MM-DD> <programma>/` — una cartella per **microciclo**, creata dal generatore delle sedute. `<programma>` è il nome della cartella del programma senza la data (es. `da 2026-11-09 a 2026-11-27 self_vena_aif/`). Dentro: un file per seduta, `YYYY-MM-DD W<settimana> <giornata>.md`.
  - **Periodo senza programma**: `raw/journal/YYYY/da <YYYY-MM-DD> a <YYYY-MM-DD>/` — workout liberi, note (infortuni, massimali), misure (bilancia), con allegati binari nella stessa cartella (es. `da 2026-08-04 a 2026-10-10/`, workout LiftOff storici).
  - Ogni file ha la **data come prefisso del nome** (`YYYY-MM-DD <titolo>.md` o `YYYY-MM-DD_<slug>.md`), così resta riconoscibile anche fuori dalla sua cartella.
- `programs/` — **piani di allenamento**, raggruppati per anno di inizio: `raw/programs/YYYY/YYYY-MM-DD_coach_slug_programma/`. Due pattern supportati:
  - **Legacy import** — programma ricevuto da un coach in formato monolitico (ODS/PDF/foglio). Struttura: `companion.md` (metadati + verdetto a posteriori + retest inline + `weekly_pattern`) + il binario originale (`.ods`, `.pdf`, ecc.) con il nome originale del file.
  - **Native** — programma scritto dall'utente (es. `raw/programs/2026/2026-11-09_self_vena_aif/`). Struttura: `companion.md` (piano in prosa e tabelle, stessi campi frontmatter del legacy, `coach: self`) + `programma.yaml` (il programma in forma strutturata, formato `training-program/v1`, letto dal generatore delle sedute). Il programma `self_vena_aif` ha anche `programma.v2.yaml`: la conversione nel formato nuovo, usata dal MC2; `programma.yaml` resta il piano originale. Nessun binario. Il companion dichiara se il programma non è validato da un coach.
- `articles/` — articoli divulgativi o scientifici singoli (un file per articolo).
- `podcasts/` — appunti/trascrizioni di episodi podcast (un file per episodio).
- `courses/` — materiale strutturato di corsi, manuali o programmi multi-scheda. Un sottofolder per corso, con nome `snake_case` (es. `raw/courses/programmazione_forza_<autore>/`). Ogni sottofolder può contenere più file (PDF, note, slide) e opzionalmente un `README.md` con metadati del corso (autore, data, argomenti, licenza).
- `assets/` — immagini e allegati binari referenziati dalle pagine wiki (utili per materiale non legato a una giornata specifica).

### Templates

I seed per popolare `raw/` senza dover ricordare a memoria frontmatter e sezioni vivono in `.github/templates/` (meta, non contenuto wiki). Vanno **copiati** nella destinazione e poi editati.

| Template | Copia in | Uso |
|---|---|---|
| `raw_program_companion.md` | `raw/programs/YYYY/<program>/companion.md` | Programma legacy import (fonte esterna). |
| `raw_check_bilancia.md` | `raw/journal/YYYY/<cartella del periodo>/YYYY-MM-DD_check_bilancia.md` | Quando misuri la composizione corporea. |

I workout non hanno template da copiare: li scrive il **plugin Training App** (sezione sotto) a partire dal programma importato nel backend. Per un workout fuori programma si crea a mano un file singolo in `raw/journal/` con lo stesso formato.

La modifica di un template va discussa nel plan e riflessa in questa istruzione + nelle pagine wiki già ingerite che ne dipendono.

### Sedute e plugin Training App

Dal MC2 di `self_vena_aif` (W4 A, 2026-11-30) le sedute le scrive il plugin Obsidian **Training App** (progetto TrainingApp, `clients/obsidian-plugin`), che parla col backend sul Mac (`http://192.168.1.20:5080`) con il token di Antonio salvato nelle impostazioni del plugin (`.obsidian/plugins/training-app/data.json`, escluso da git).

- **"Prepara seduta"** (o "Prepara prossima seduta", o la finestra "Prepara seduta…" con prossima e recuperi) avvia la seduta nel backend, che ne salva una copia congelata del previsto, e scrive il file `training-session/v1` nella cartella del microciclo che contiene la sua data. Se il file c'è già lo apre senza toccarlo.
- Antonio compila il file da iPad, a mano o con la vista della seduta del plugin.
- **"Invia seduta"** registra serie e completamento nel backend e riscrive il file dalla seduta registrata (`status: done` o `moved`; le righe previste non fatte tornano con ✓ vuota, le serie in più dopo).
- Il programma usato dal backend è quello importato (`POST /programs`, per `self_vena_aif` il `programma.v2.yaml`): se al checkpoint il programma cambia, va **reimportato**, e le sedute già preparate tengono il previsto vecchio.
- Il checkpoint di fine microciclo (skill `checkpoint-microciclo`) crea solo la **cartella** del microciclo successivo, con un `.gitkeep`; nessun file di seduta in anticipo, perché "Prepara" non riscriverebbe un file esistente.

### Generatore delle sedute

Serve ormai solo per la cartella del microciclo (`--solo-cartella`) e come riferimento delle regole di calcolo del previsto, le stesse del backend. Script: `.github/scripts/genera_sedute.py`. Si lancia sul Mac (o da Claude), mai su iPad. Richiede PyYAML. Specifica dei formati: progetto TrainingApp, `docs/formats.md` (programma `training-program/v1`, seduta `training-session/v1`).

```bash
python3 .github/scripts/genera_sedute.py raw/programs/YYYY/<program> <microciclo> [--rigenera]
```

- Legge `programma.v2.yaml` se c'è, altrimenti `programma.yaml`; il file deve dichiarare `format: training-program/v1` e viene validato prima di generare.
- Crea i file di **un microciclo alla volta** nella cartella `raw/journal/YYYY/da <prima seduta> a <ultima seduta> <programma>/` (`YYYY-MM-DD W<settimana> <giornata>.md`). Il microciclo è il numero progressivo attraverso i blocchi del programma: in `self_vena_aif` MC1-MC4 sono l'accumulo, MC5 il taper e test (W12).
- Non sovrascrive mai un file esistente. `--rigenera` riscrive solo i file intatti (`status: planned`, nessuna ✓): serve quando, a un checkpoint, cambiano i carichi del microciclo successivo.
- Al checkpoint di fine microciclo N si lancia con `--solo-cartella` sul microciclo N+1: crea la cartella con un `.gitkeep` e nessuna seduta. Senza l'opzione genera i file di seduta: non si usa più, perché le sedute le scrive il plugin.
- Richiede PyYAML: sul Mac lo ha `/usr/bin/python3`.
- `genera_sedute_v1.py` è il vecchio generatore (formato a checklist, `programma.yaml` originale): non si usa più, resta per riferimento.

**Formato del file di seduta** (`training-session/v1`, dal MC2 di `self_vena_aif`)

- Frontmatter: `type: workout`, `format: training-session/v1`, `program`, `date` (pianificata), `week`, `microcycle`, `day`, `kind: max_test` (solo sedute di test), `optional: true` (solo sedute facoltative), `status` (`planned` | `done` | `moved` | `skipped`), `actual_date` (ISO), `duration_min` (intero).
- Corpo: una sezione `##` per esercizio con una tabella `| # | Kg | % | Rip | RPE | ✓ |` già compilata con il previsto (`R1`, `R2`… = riscaldamento; `%` = % del massimale, informativa), poi `note::`; in fondo `## Note seduta`.
- Il MC1 di `self_vena_aif` è nel formato precedente (checklist v1: `- [x] 115 × 5`, *(risc.)*, `rpe::` per esercizio, chiavi `settimana`/`giornata`/`stato`); l'ingest deve leggere entrambi.

**Cosa fa l'utente (da iPad)**

- Scrive `x` nella colonna ✓ quando fa la serie.
- Se cambia carico, ripetizioni o RPE **corregge la cella**; una cella non toccata vale "eseguita come prevista". Nelle serie a RPE compila `Kg`; un intervallo di ripetizioni non corretto (`8-10`) vale il minimo.
- Compila `note::`, `status`, `actual_date`, `duration_min`. Se sposta la seduta: `status: moved` + `actual_date`. **Non rinomina né sposta il file.**

**Sincronizzazione git (Mac ↔ iPad)**

- Le sedute le scrive il plugin sull'iPad (o sul Mac, se si prepara da lì) → Fit sincronizza con `main`.
- Il Mac, al checkpoint, scrive solo in `wiki/`, crea la cartella del microciclo successivo e, se approvato, rivede il programma → commit + push → sync di Fit sull'iPad prima della prossima "Prepara". Un file di seduta si modifica solo dal plugin o da chi si allena; così non ci sono conflitti di merge.

### Pattern plan-vs-actual (programmi di allenamento)

Il flusso di allenamento è separato in due layer che rimangono sincronizzati tramite frontmatter:

- **Plan** → `raw/programs/<program>/{companion.md, <binario originale> | programma.yaml | programma.v2.yaml}` — prescrizioni target, immutabili una volta iniziato il ciclo. Il `companion.md` porta anche un campo `weekly_pattern` che mappa i giorni della settimana alle giornate del piano (es. `monday: A, tuesday: B, thursday: C, friday: D`), necessario per derivare la giornata di un workout dal suo `date`.
- **Actual** → `raw/journal/YYYY/da <inizio> a <fine> <programma>/YYYY-MM-DD W<settimana> <giornata>.md` — file scritto dal plugin Training App (MC1: dal generatore) e compilato dall'utente: serie segnate, celle corrette, RPE, note.

Nei file scritti dal plugin o dal generatore `program`, `week`, `microcycle` e `day` (nel MC1: `settimana`, `microciclo`, `giornata`) sono **già scritti** nel frontmatter: non vanno derivati. Una seduta spostata resta legata alla sua giornata; la data reale è in `actual_date` (MC1: `data_effettiva`).

Per i workout scritti a mano o storici (LiftOff) vale ancora la derivazione all'ingest: `program:` obbligatorio; `settimana` = `(date - program.start_date) / 7 + 1`; `giornata` dal `weekday(date)` letto dal `weekly_pattern`, salvo override esplicito `giornata:`.

Questa separazione permette a `@wiki-reader` di rispondere a query che incrociano piano ed esecuzione (es. *aderenza al target*, *scostamenti sistematici*, *milestone raggiunti/mancati*).

Ingest tipico:

- All'arrivo di un programma monolitico da coach esterno: `/wiki-ingest raw/programs/YYYY/<program>/companion.md` → source page + program detail (vedi regola doppia-pagina sotto).
- Programma native: `/wiki-ingest raw/programs/YYYY/<program>/companion.md` → stesse due pagine.
- A ogni checkpoint di fine microciclo: ingest delle sedute del microciclo **aggregate in una sola source page** `wiki/sources/journal_<program>_mc<N>.md`, aggiornamento della tabella plan-vs-actual nella program detail, poi cartella del microciclo successivo (skill `checkpoint-microciclo`).
- Workout fuori programma: ingest aggregato per mese (`wiki/sources/journal_YYYY_MM_workout.md`), come per i workout storici ago-ott 2026.

### Regola doppia-pagina per programmi

Ogni sorgente sotto `raw/programs/**` produce **due pagine wiki**:

1. **`wiki/sources/<slug>.md`** — scheda bibliografica (metadati, key points, provenance, cross-link). Prodotta automaticamente da `wiki-write-source-page` nel workflow di ingest standard.
2. **`wiki/programs/piano_<slug_ridotto>.md`** — struttura dettagliata del piano: progressione settimanale (tabelle %/schemi/carichi calcolati sui 1RM di ingresso), compliance calcolata dall'eventuale log di esecuzione, ausiliari, cross-link ai concetti e all'entità coach.

Naming: la source usa il nome pieno del programma (es. `programma_11_francesco_valente_2024`), il piano usa il prefisso `piano_` con lo slug ridotto per evitare collisioni di wikilink (es. `piano_programma_11_valente_2024`). Precedente analogo pattern nel vault: [[barbell_squat_routine]] (pattern) vs [[aif_2019_barbell_squat_routine]] (source).

Senza la program detail il programma è solo un riferimento bibliografico e non risulta queryable come struttura (schemi, compliance, confronti con altri programmi). Il `@wiki-maintainer` deve produrre entrambe le pagine in ogni ingest di un programma.

## No ad-hoc changes

Modify `wiki/` **only** through the defined roles:

- `@wiki-maintainer` for INGEST (adding sources, updating derived pages).
- `@wiki-reader` for QUERY (may archive substantive answers in `wiki/analysis/`).
- `@wiki-auditor` for LINT (may repair frontmatter; may not edit page content).

Every change must be tracked in `wiki/log.md`. Do not fix small errors in passing — flag them for the next lint pass.

## Language

Write all wiki content in italian.
