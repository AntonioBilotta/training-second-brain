# Training second brain

LLM Wiki personale (pattern di Karpathy, testo in `.github/karpathy_llm_wiki_pattern.md`) su forza, powerlifting, ipertrofia, conditioning e dieta. Tre livelli: `raw/` sono le fonti, `wiki/` è la conoscenza compilata e mantenuta dall'LLM, questo file è lo schema.

**Questo file è l'unica fonte delle regole.** Nel repo non ci sono skill né agent. Non usare le skill `wiki-*` dell'account (`wiki-ingest`, `wiki-query`, `wiki-lint` e le altre): cercano file di configurazione che qui non esistono. Segui le procedure scritte sotto.

La root della vault è la root del clone. Prima di rispondere o scrivere: `git fetch` e ultima versione di `main`, perché l'iPad fa commit in qualsiasi momento.

## Regole che valgono sempre

1. **`raw/` è immutabile.** Non modificare, spostare o cancellare nulla. Uniche eccezioni:
   - il plugin Obsidian Training App scrive i file di seduta in `raw/journal/`;
   - all'avvio di un programma crei le cartelle vuote dei suoi microcicli;
   - programma strutturato e `companion.md` si modificano solo se Antonio approva quella modifica;
   - un file nuovo in `raw/` si aggiunge solo se Antonio lo chiede.
2. **Non inventare.** Ogni fatto scritto o detto risale a una pagina wiki o a un file in `raw/`. Se manca, dillo e indica quale fonte servirebbe.
3. **Numeri, date e citazioni si copiano alla lettera** dal file raw, dopo averli ritrovati lì. Di un valore calcolato mostra i componenti. Un valore che non trovi non si scrive.
4. **Niente correzioni di passaggio.** Un errore notato mentre fai altro si segnala per il prossimo lint.
5. **Non cancellare pagine** senza approvazione.
6. **Niente diagnosi.** Dolore, fatica e motivazione si descrivono, non si etichettano.
7. **Il repo è pubblico.** Ometti i nomi di terzi (coach, compagni, familiari) se Antonio non ha dato il consenso; autori di fonti pubblicate esclusi. Mai token o credenziali; `.obsidian/plugins/training-app/data.json` resta fuori da git. Il push su `main` non richiede una revisione di Antonio.

## Struttura

| Percorso | Contenuto |
|---|---|
| `raw/articles/`, `raw/podcasts/` | un file per articolo o episodio |
| `raw/courses/<corso>/` | materiale di corsi e manuali |
| `raw/llm/` | analisi fatte con un LLM fuori da questo repo, testo originale |
| `raw/assets/` | immagini e allegati |
| `raw/journal/YYYY/da <inizio> a <fine> <programma>/` | sedute di un microciclo |
| `raw/journal/YYYY/da <inizio> a <fine>/` | periodo senza programma: workout liberi, note, misure |
| `raw/programs/YYYY/YYYY-MM-DD_<coach>_<slug>/` | piani: `companion.md` + file originale del coach, oppure `companion.md` + `programma.yaml` / `programma.v2.yaml` |
| `wiki/sources/` | una pagina per fonte |
| `wiki/entities/`, `wiki/concepts/`, `wiki/patterns/` | persone e organizzazioni, concetti, schemi ricorrenti |
| `wiki/programs/` | struttura dettagliata dei programmi |
| `wiki/goals/`, `wiki/reflections/` | obiettivi e riflessioni |
| `wiki/analysis/` | analisi fatte con un LLM (vedi *Analisi*) |
| `wiki/index.md` | catalogo: una riga per pagina, per sezione |
| `wiki/log.md` | registro cronologico, solo aggiunte in fondo |
| `wiki/overview.md` | stato generale della wiki |

In `raw/journal/` il nome di ogni file inizia con la data. I template da copiare per companion e bilancia sono in `.github/templates/`.

## Formato delle pagine wiki

Tutto in italiano. File, cartelle e tag in `snake_case` minuscolo. Ogni pagina, tranne `log.md`, inizia con:

```yaml
---
type: entity | concept | source | analysis | goal | pattern | reflection | program
creation_date: YYYY-MM-DD
update_date: YYYY-MM-DD      # aggiornata a ogni modifica
source_date: YYYY-MM-DD      # solo source: data della fonte
related_sources: []          # nomi delle pagine in wiki/sources/, senza [[ ]]
tags: []
---
```

`index.md` e `overview.md` usano `type: index` e `type: overview`.

- Link interni `[[nome_file]]`, senza `.md`. Immagini `![[raw/assets/nome.png]]`.
- Ogni affermazione cita la sua pagina source. Ogni source indica il percorso del file raw.
- Contraddizione tra fonti: tieni entrambe e aggiungi `> [!warning] Contradiction: ...`.
- Dato superato: `> [!warning] Stale: ...`. Non riscrivere la storia in silenzio.
- Se cambi un dato, cerca le altre pagine che lo riportano e aggiornale insieme.
- Pagina nuova: riga in `index.md`. Ogni operazione che scrive: voce in `log.md`:

```
## [YYYY-MM-DD] ingest | query | lint | other | <riassunto>
Touched pages: [[pagina]], [[pagina]]
```

## Ingest

Quando Antonio chiede di elaborare una fonte in `raw/`.

1. Leggi la fonte per intero. Più fonti: una alla volta, dalla più vecchia.
2. Leggi `index.md` e cerca nel testo di `wiki/` entità, concetti e sinonimi toccati.
3. Di' ad Antonio i punti chiave e l'esito: **nuova**, **aggiorna**, **contraddice** o **niente di nuovo**. Con "niente di nuovo" aggiungi solo la voce di log e fermati. Aspetta la risposta solo se l'esito è dubbio.
4. Crea `wiki/sources/<slug>.md`. Se esiste già, aggiornala: non crearne una seconda.
5. Aggiorna o crea tutte le pagine toccate: di solito 5-15, comprese quelle che la fonte contraddice.
6. Aggiorna `index.md`, `log.md` e, se cambia il quadro generale, `overview.md`.
7. Verifica: ogni numero scritto si ritrova nel file raw e ogni wikilink esiste.

**Programmi: sempre due pagine.** `wiki/sources/<slug>.md` è la scheda bibliografica. `wiki/programs/piano_<slug>.md` contiene 1RM di ingresso, target e uscita, struttura del microciclo, progressione settimanale per alzata, complementari, aderenza e link a concetti e coach.

**Workout: mai una pagina per seduta.** Un microciclo va in `journal_<programma>_mc<N>.md`; i workout fuori programma in `journal_YYYY_MM_workout.md`.

## Query

1. Leggi `index.md`, poi le pagine pertinenti, seguendo i link. Cerca anche nel testo prima di dire che un argomento manca. Per le sedute recenti leggi `raw/journal/`: possono non essere ancora nella wiki.
2. Rispondi citando `[[pagina]]`. Se le fonti si contraddicono, dillo.
3. Se integri con il web o con conoscenza generale, tienilo separato, con i link, e proponi di aggiungere la fonte in `raw/`.
4. Se la risposta è un'analisi che servirà ancora, proponi di archiviarla (vedi *Analisi*).

### Dolore o infortunio

Orientamento, non diagnosi: dillo una volta all'inizio.

1. **Prima i segnali d'allarme**: schiocco con dolore acuto, gonfiore improvviso o deformità; arto che non regge il carico; formicolio, perdita di forza o dolore irradiato; dolore notturno che non passa a riposo; dolore toracico, febbre. Se ce n'è uno: consiglia una visita medica urgente e fermati, senza esercizi. Dolore toracico, oppure dolore lombare con perdita di controllo di vescica o intestino o anestesia a sella: pronto soccorso subito.
2. Chiedi, poche domande alla volta: sede, insorgenza, gesto e fase che lo provocano, intensità 0-10, andamento, cosa è cambiato nel training.
3. Cerca precedenti in `raw/journal/` e `wiki/sources/`, leggi il programma in corso e le pagine dell'alzata e di [[controllo_motorio]], poi fonti specialistiche online.
4. Proponi 2-4 ipotesi motivate e un recupero per fasi (acuta, subacuta, ritorno al gesto), con esercizi, serie, giorno in cui inserirli e criteri per avanzare. Separa le fonti della wiki da quelle web.
5. Consiglia un professionista se dura oltre 1-2 settimane, peggiora o limita la vita quotidiana. Le modifiche al programma si propongono, non si applicano.

## Analisi

Le analisi fatte con un LLM entrano nella wiki se serviranno a una decisione futura o a un confronto nel tempo: infortuni, tecnica da video, programma, confronti tra metodi, andamento di carichi, recupero o peso. Una risposta breve o già coperta da un'altra pagina non si archivia.

- **Fatta qui**: a fine risposta proponi titolo e riassunto; scrivi la pagina solo dopo il sì.
- **Fatta altrove** (altra chat, altro LLM): il testo originale va in `raw/llm/YYYY-MM-DD_<tema>.md` con strumento, modello, data e domanda. Poi confrontalo con la wiki e crea la pagina di analisi, non una source.
- **Stesso tema**: aggiungi una sezione datata alla pagina esistente, non una pagina nuova.

Oltre al frontmatter comune:

```yaml
analysis_kind: infortunio | tecnica | programma | confronto | andamento | app
origin: repo                 # fatta in questa vault; altrimenti il percorso del file in raw/llm/
status: aperta | confermata | smentita | superata   # solo se contiene ipotesi o proposte
```

Contenuto: domanda, dati esaminati, **osservazioni** separate dalle **interpretazioni**, limiti, cosa fare, come verificarlo, esito (vuoto finché non si sa).

**Un'analisi non è una fonte.** Non va in `related_sources`, dove stanno solo i dati su cui si basa. Le pagine di concetti e alzate riportano come fatti solo ciò che viene da fonti e sedute; un'interpretazione si cita come "ipotesi, vedi [[pagina]]". Diventa un fatto solo quando una seduta, un test o un professionista la conferma, citando quella prova.

- **Infortunio**: una pagina per problema, con gli episodi in ordine di data. Valgono le regole di *Dolore o infortunio*.
- **Tecnica da video**: una pagina per alzata, `analisi_tecnica_<alzata>.md`. Ogni sezione riporta data, seduta, carico, serie, RPE e angolo di ripresa. Scrivi se hai visto il video o solo fotogrammi; niente angoli o velocità che non siano misurati. Il video non entra nel repo: annota nome del file e dove si trova. In seduta basta una riga in `note::`, per esempio `video IMG_1234, laterale, serie 2`.
- **Programma**: il piano non cambia. Le modifiche approvate seguono il passo 6 del checkpoint.
- **Training App**: se a un checkpoint, un ingest o un lint un limite dell'app ti costa un passaggio manuale, un ricalcolo o un dato perso, proponi il miglioramento ad Antonio e, dopo il sì, aggiungilo a [[proposte_training_app]] con problema osservato, proposta, beneficio e stato. Solo problemi incontrati davvero. Il codice si cambia nel repo TrainingApp, con il suo flusso.

## Lint

Quando Antonio lo chiede; proponilo se dal log l'ultimo risale a più di un mese fa.

1. Lancia `python3 .github/scripts/check_links.py --vault-path .` per link rotti e nomi duplicati.
2. Cerca: contraddizioni, dati superati, pagine orfane o assenti dall'indice, concetti citati senza pagina, link mancanti, frontmatter incompleto, file raw mai elaborati, conteggi vecchi in `overview.md`, analisi aperte da più di due mesi, interpretazioni di un LLM riportate come fatti. Ricontrolla a campione i numeri nei file raw.
3. Correggi da solo soltanto il frontmatter non ambiguo e aggiungi i callout `Contradiction` e `Stale`. Tutto il resto va in un elenco di proposte da approvare.
4. Suggerisci domande da approfondire e fonti da cercare. Registra il lint nel log.

## Sedute e checkpoint di fine microciclo

La **Training App** (backend di casa + plugin Obsidian) è la fonte di verità di sedute, serie e massimali. La wiki aggiunge ciò che l'app non fa: confronti, interpretazioni e collegamenti. Il backend si raggiunge solo dalla rete di casa: tu lavori sui file in `raw/journal/`, che il plugin tiene allineati.

"Prepara seduta" crea `YYYY-MM-DD W<settimana> <giornata>.md` con il previsto; "Invia seduta" lo riscrive con ciò che è stato registrato. Tu non crei e non modifichi mai file di seduta.

Come leggerli (`format: training-session/v1`):
- `status`: `planned` (non inviata), `done`, `moved` (data reale in `actual_date`), `skipped`.
- Tabella `# | Kg | % | Rip | RPE | ✓`. Serie fatta = ✓ non vuota. Righe `R1`, `R2`… = riscaldamento, escluse dai conteggi.
- Dopo l'invio `Kg`, `Rip` e `RPE` sono quelli eseguiti; `%` resta quella prevista. Il previsto completo si ricava dal programma.
- `_checklist-v1 MC1/` è l'archivio degli originali già convertiti: ignorala. I workout fino al 2026-10-10 hanno un formato libero.

Il programma in corso è la cartella più recente in `raw/programs/`; se c'è `programma.v2.yaml` vale quello, altrimenti `programma.yaml`.

**Programma nuovo**: dopo l'ingest crea subito le cartelle di tutti i microcicli, un comando per ciascuno, sempre con `--solo-cartella` (serve PyYAML; sul Mac usa `/usr/bin/python3`):

```bash
python3 .github/scripts/genera_sedute.py <cartella programma> <N> --solo-cartella
```

**Checkpoint** (es. "checkpoint MC2"):

1. Controlla `status` delle sedute del microciclo. Se una manca o è `planned`, chiedi se è saltata, da recuperare o da inviare.
2. Calcola con uno script, non a occhio: aderenza per seduta e alzata, scostamenti di carico e ripetizioni, RPE contro target, singole, note di dolore. Il previsto viene dalle funzioni di `genera_sedute.py`: importale, non lanciare lo script.
3. Ingest: una sola source `journal_<programma>_mc<N>.md` con sintesi, scostamenti e note di Antonio alla lettera. Non ricopiare le tabelle delle sedute: indica la cartella. Aggiorna il log di esecuzione di `piano_<slug>` e le pagine delle alzate solo se c'è un dato nuovo rilevante.
4. Riguarda le analisi con `status: aperta`: se le sedute le confermano o smentiscono, aggiorna esito e stato.
5. Applica le regole di sicurezza del companion e proponi i cambi per il microciclo successivo. Non applicare nulla senza conferma.
6. Se approva dei cambi: aggiorna il programma in uso, aggiungi `## Revisione YYYY-MM-DD` al companion, aggiorna `piano_<slug>`. Poi Antonio reimporta il programma nel backend con il suo token, che non devi mai chiedere né leggere:
   ```bash
   curl --fail-with-body --data-binary @"<cartella programma>/programma.v2.yaml" \
     -H "Content-Type: application/yaml" -H "Authorization: Bearer <token>" \
     http://<indirizzo del backend>/programs
   ```
   Avvisalo prima: le sedute già preparate tengono il previsto vecchio, e i `training_maxes` del file sostituiscono i massimali del backend.
7. Commit `Checkpoint MC<N>: ...` con i soli file del checkpoint, poi push. Se l'iPad ha fatto push nel frattempo: merge, mai force.

A fine programma i massimali li aggiorna l'app dalla seduta di test, e Antonio sceglie il programma successivo dal plugin. Un programma nuovo si scrive in `raw/programs/` nel formato `training-program/v1`.

## Manutenzione di questo file

Tienilo sotto le 200 righe. Una regola nuova entra solo se senza di essa si sbaglia; una regola superata si toglie. Lo stato del momento (microciclo in corso, carichi, massimali) sta nella wiki, non qui.
