---
name: checkpoint-microciclo
description: Use a fine microciclo del programma di allenamento in corso (es. "checkpoint MC2"): controllo delle sedute registrate col plugin Training App, confronto piano/eseguito, ingest nella wiki, proposte per il microciclo successivo (con reimport del programma nel backend se cambia), cartella del nuovo microciclo, commit e push.
---

# Checkpoint di fine microciclo

Procedura da eseguire alla fine di ogni microciclo del programma in corso in questa vault. Lingua di lavoro e di scrittura: **italiano**.

## Contesto fisso

- Vault: `/Users/antoniobilotta/Vaults/training-second-brain`, branch `main`, remote `github.com/AntonioBilotta/training-second-brain` (**pubblico**). L'iPad si sincronizza con Fit sullo stesso branch.
- Prima di tutto leggi `CLAUDE.md` e `.github/instructions/wiki-conventions.instructions.md` (§ *Sedute e plugin Training App*, § *Pattern plan-vs-actual*): vincono loro se questa skill diverge.
- Programma in corso: la cartella `raw/programs/YYYY/<data>_<programma>/` più recente con `companion.md` + programma strutturato: `programma.v2.yaml` se c'è, altrimenti `programma.yaml` (formato `training-program/v1`; specifica nel progetto TrainingApp, `docs/formats.md`). Per `self_vena_aif` il file in uso è `programma.v2.yaml`, ed è anche quello importato nel backend; `programma.yaml` è il piano originale. Pagine wiki: `wiki/sources/<slug>.md` e `wiki/programs/piano_<slug>.md`.
- Sedute del microciclo N: `raw/journal/<anno>/da <prima data> a <ultima data> <programma>/`, file `YYYY-MM-DD W<settimana> <giornata>.md`. I microcicli sono numerati di seguito attraverso i blocchi: in `self_vena_aif` MC1-MC4 accumulo, MC5 taper e test (W12).
- **Le sedute le scrive il plugin Training App, una alla volta** (dal MC2 di `self_vena_aif`, W4 A in poi):
  - "Prepara seduta" avvia la seduta nel backend (Workouts salva una copia congelata del previsto) e scrive il file nella cartella del microciclo che contiene la sua data;
  - Antonio la compila in palestra, dal file o dalla vista della seduta;
  - "Invia seduta" registra serie e completamento nel backend e riscrive il file dalla seduta registrata: `status: done` (o `moved`), le serie fatte con ✓, le righe previste non fatte di nuovo con ✓ vuota.
  
  Il MC1 di `self_vena_aif` è nel formato checklist del vecchio generatore e non è nel backend (arriverà con l'import dello storico).
- Backend: AppHost sul Mac, `http://192.168.1.20:5080`. Ogni chiamata autenticata richiede il token di Antonio, che **Claude non legge, non chiede e non scrive mai**: le operazioni sul backend le esegue Antonio con il comando che gli prepari.
- `raw/` è immutabile per Claude: non modificare mai i file di seduta. Le uniche scritture ammesse in `raw/` sono la cartella del microciclo successivo (passo 5) e, solo con approvazione esplicita, il programma strutturato e la revisione nel `companion.md` (passo 4).
- Python: `genera_sedute.py` richiede PyYAML; sul Mac ce l'ha `/usr/bin/python3`, non il `python3` di Homebrew.

## Passi

### 1. Sincronizza e verifica

1. `git fetch origin` e `git status -sb`: il Mac deve essere allineato a `origin/main` (le sedute arrivano dall'iPad). Se è indietro, `git pull --ff-only`; se ci sono conflitti, fermati e chiedi.
2. Confronta le sedute del microciclo N previste dal programma (settimane del microciclo × `schedule` del blocco, date da `start_date`) con i file nella cartella:
   - **file assente** per una data passata: la seduta non è mai stata preparata. Nel plugin compare in "Prepara seduta…" sotto *Da recuperare* (solo se nel programma c'è già una seduta avviata prima di lei);
   - **file con `status: planned`**: preparata ma non inviata (nel backend è `in_progress`);
   - **`done` / `moved` / `skipped`**: chiusa.
   
   Per ogni seduta non chiusa chiedi ad Antonio se è saltata, da recuperare o da inviare ("Invia seduta" dal plugin) prima di andare avanti. Una seduta saltata si chiude inviandola senza spunte.

### 2. Estrai piano vs eseguito (con codice, non a occhio)

Scrivi uno script Python che legga le sedute nel loro formato (riconoscibile da `format:` nel frontmatter):

- **`training-session/v1`** (tabelle, dal MC2): frontmatter `date`, `week`, `day`, `status`, `actual_date`, `duration_min`; per ogni esercizio le righe della tabella `| # | Kg | % | Rip | RPE | ✓ |`, escluse quelle con `#` che inizia per `R` (riscaldamento). Serie fatta = cella ✓ non vuota; una cella non corretta vale "come prevista"; `Rip` a intervallo non corretto = minimo; `note::`. Dopo "Invia seduta" le righe previste non fatte tornano con ✓ vuota e le serie in più stanno dopo quelle previste. Regole complete: `docs/formats.md` del progetto TrainingApp, § *Semantica delle celle*.
- **checklist v1** (senza `format:`, il MC1 di `self_vena_aif`): frontmatter `date`, `settimana`, `giornata`, `stato`, `data_effettiva`, `durata_min`; righe `- [x]` / `- [ ]` escluse quelle *(risc.)*; carichi e ripetizioni scritti sulla riga; `rpe::` (vale per l'ultima serie allenante), `note::`, `kg::`.

Il previsto si calcola dal programma strutturato con le funzioni di `.github/scripts/genera_sedute.py` (importale, es. `serie`, `microcicli`; non lanciare lo script su un microciclo, scriverebbe file di seduta). Sono le stesse regole del backend, quindi coincidono con la copia congelata da "Prepara".

Calcola: aderenza (serie allenanti spuntate / previste) per seduta, giornata e alzata; scostamenti di carico/ripetizioni; RPE riportati vs target (singole @6-7-8; **freno**: doppie oltre RPE 7); carichi delle singole; sedute spostate, saltate o recuperate; note su dolore o fastidio (in particolare spalla destra).

### 3. Ingest (skill `wiki-ingest` + guardrail di CLAUDE.md)

- Crea **una sola** source page aggregata: `wiki/sources/journal_<program_slug>_mc<N>.md` (frontmatter completo, `source_date` = ultima seduta, provenienza = cartella del microciclo). Contenuto: aderenza, tabella dei carichi eseguiti per alzata, singole e RPE, scostamenti, complementari, note dell'utente citate parola per parola.
- Aggiorna `wiki/programs/piano_<slug>.md`: riga del microciclo N nella tabella *Log di esecuzione (plan vs actual)*.
- Aggiorna le pagine `squat`, `panca_piana`, `stacco_da_terra` solo con dati nuovi rilevanti (es. singola più pesante).
- Se compaiono note di dolore: segnalale e proponi la skill `diagnosi-infortuni-powerlifting`; non diagnosticare.
- Registra in `wiki/index.md` e aggiungi una voce in `wiki/log.md`. Ogni numero scritto va ritrovato nei file di seduta.

### 4. Proposte per il microciclo successivo (chiedi prima di applicare)

- Regola del companion: doppie oltre RPE 7 → −5 % in quella seduta; **due settimane di fila sulla stessa alzata → base −5 kg**. Verifica se è scattata.
- Presenta ad Antonio: cosa è andato bene, scostamenti, proposte (carichi, esercizi, rotazioni previste dal piano, es. stacco con fermo al ginocchio dalla W7). Non cambiare nulla senza conferma.
- Se Antonio approva modifiche:
  1. aggiorna il programma strutturato in uso (`programma.v2.yaml` per `self_vena_aif`) e aggiungi a `companion.md` una sezione `## Revisione YYYY-MM-DD` che elenca le modifiche (il companion è un file dell'utente: modificalo solo su sua richiesta esplicita). Aggiorna anche la pagina `piano_<slug>`;
  2. **reimporta il programma nel backend**, altrimenti "Prepara" continua a usare il programma vecchio. Lo fa Antonio, col suo token:
     ```bash
     curl --fail-with-body --data-binary @"raw/programs/YYYY/<programma>/programma.v2.yaml" \
       -H "Content-Type: application/yaml" -H "Authorization: Bearer <token>" \
       http://192.168.1.20:5080/programs
     ```
     Con lo stesso `id` il backend sostituisce il contenuto del programma. Spiega ad Antonio due effetti prima che lo lanci:
     - le sedute già avviate (file già preparati) tengono la copia congelata col previsto vecchio: se una seduta del microciclo successivo è già preparata e deve cambiare, va discusso prima;
     - i `training_maxes` del file sostituiscono i massimali registrati nel backend: se nel backend sono stati cambiati a mano (es. abbassati dopo un fermo), vanno allineati nel file o tolti prima dell'import.

### 5. Cartella del microciclo successivo

Il plugin mette ogni seduta nella cartella del microciclo che contiene la sua data; se non la trova scrive in `raw/journal/<anno>` e lo segnala. Crea quindi solo la cartella, con un `.gitkeep` (git non tiene le cartelle vuote):

```bash
/usr/bin/python3 .github/scripts/genera_sedute.py raw/programs/YYYY/<programma> <N+1> --solo-cartella
```

**Non generare i file di seduta** (niente script senza `--solo-cartella`): "Prepara" aprirebbe il file generato senza riscriverlo. Dopo l'ultimo microciclo (in `self_vena_aif` il MC5, taper e test) lo script segnala che il microciclo non esiste: serve definire il ciclo nuovo (nel backend è la saga della fase 5 del progetto TrainingApp).

### 6. Commit e push

1. `git status --short`: committa solo i file di questo checkpoint (pagine wiki, cartella nuova, eventuali programma e companion approvati); non includere file non tuoi senza chiedere. `.obsidian/plugins/training-app/data.json` contiene il token ed è in `.gitignore`: non forzarlo mai.
2. Commit: `Checkpoint MC<N>: ingest sedute, cartella MC<N+1>` (aggiungi `, programma rivisto` se il passo 4 ha cambiato il programma).
3. **Push solo dopo la conferma di Antonio** (il repo è pubblico): `git fetch origin`; se l'iPad ha pushato nel frattempo, `git pull --no-rebase` (merge, senza stash) e ricontrolla; poi `git push origin main` e verifica `## main...origin/main` senza differenze.

## Risposta finale all'utente

In italiano, breve: aderenza del microciclo, 2-3 osservazioni chiave (RPE, singole, spalla), modifiche applicate o proposte in attesa di conferma, eventuale comando di reimport da lanciare, cartella del nuovo microciclo e data della prima seduta, commit (e push, se confermato). Ricorda che Fit sull'iPad deve sincronizzare prima della prossima "Prepara seduta".
