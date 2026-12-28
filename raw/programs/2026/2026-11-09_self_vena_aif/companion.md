---
program_slug: self_vena_aif_2026
start_date: 2026-11-09
duration_weeks: 12
weekly_pattern:
  monday: A
  tuesday: B
  wednesday: null                            # cardio zona 2
  thursday: C
  friday: D
  saturday: null                             # cardio zona 2
  sunday: null
coach: self
tags:
  - program
  - companion
  - submassimale
  - matt_vena
---

# Programma Vena + AIF 2026 — self-programming

Programma scritto da me (con Claude), ricalcato sulla **Matt Vena Intermediate
Powerlifting Program v3.0** (Boostcamp, 12 settimane × 4 giorni) e adattato al
rientro dopo circa 20 giorni di stop (viaggio di nozze) e ai miei pattern personali. Primo ciclo
dopo il periodo di autoregolazione libera di agosto-ottobre 2026.

> [!warning] Programma "native", non validato da coach
> Non esiste un binario originale: questo `companion.md` è l'intero piano. Del
> programma di Vena è pubblica **solo la settimana 1**. La progressione delle
> settimane 2-12 è ricostruita dalla descrizione ("3-week microcycles, adding a
> rep each week, then resetting reps and adding 3% weight"). Le scelte che non
> vengono da Vena sono marcate *[adattamento]*.

## Quando

- Inizio: **2026-11-09** (lunedì) · Fine: **~2027-01-31**
- 12 settimane, 4 sedute (lun / mar / gio / ven) + cardio mer / sab
- Checkpoint a fine di ogni microciclo: W3 (~11-29), W6 (~12-20), W9 (~2027-01-10), W12

## Da dove viene cosa

| Elemento | Fonte |
|---|---|
| Struttura 4 giorni: per ogni alzata un giorno di volume e uno di intensità; varianti fermo / tempo / Larsen / presa stretta | Vena — programma Boostcamp v3.0 |
| Microcicli di 3 settimane: +1 rip a settimana a % costante, poi reset rip e +3 % | Vena — programma Boostcamp |
| Giorno di intensità: singola a RPE 6-8 + 3 × 2 a % fissa + variante con fermo | Vena — programma Boostcamp |
| Complementari: prima serie a cedimento (@10), le altre @8 | Vena — programma + podcast |
| Cardio zona 2 come programma separato | Vena — podcast |
| Partenza più bassa (−5 %) e +1 ripetizione rispetto a Vena | *[adattamento]* rientro, stile AIF |
| Panca 4 · squat 3 · stacco 2 esposizioni | Pattern P11/P15 + workout ago-ott 2026 |
| Squat guida il lunedì; stacco pesante non il giorno prima dello squat pesante | AIF Complemento 1, Soluzione 1 |
| Stacco: base conservativa + variante con fermo che passa dalla partenza al bloccaggio finale a metà ciclo | Lezione P11 → P15 |
| Ordine nella seduta: prima tutti i fondamentali e le loro varianti, poi i complementari | AIF — schema base (Master 2020, costruzione microciclo); scelta dell'utente, contro l'ordine di Vena |
| Schiena nei giorni di stacco (poi c'è riposo prima del successivo giorno di gambe), spinte negli altri | Vena (schiena al day 2) + scelta dell'utente |
| Esercizi per la spalla dentro i complementari, mai a cedimento | Piano di recupero del 2026-09-13 + scelta dell'utente |

## Revisione 2026-11-08 (prima dell'inizio del ciclo)

Modifiche decise dall'utente prima della prima seduta:

- Aggiunta la sezione *Esecuzione delle varianti* (tempi di discesa, fermi, prese).
- Tempo bench: discesa 3-4"; dopo la singola 2 × 2 **al 90 % della singola** (come Vena), non più a RPE.
- Stacco con fermo a **1 cm** da terra per 1" (W1-6), poi fermo al ginocchio 1" (W7-11).
- Ordine AIF: fondamentali sempre prima dei complementari.
- Complementari rifatti: meno esercizi, tricipiti 1 volta a settimana, trazioni e row nei giorni di stacco, spinte negli altri, esercizi per la spalla inclusi (face pull, Y-T-W), military press (o lento manubri) il giovedì.
- Larsen press: esecuzione confermata (piedi sollevati, gambe tese, tocco senza fermo).
- Riordino deciso dall'utente in base alla propria esperienza: **stacco rumeno al lunedì** (tenuto a RPE 6 fa quasi da pre-sessione per lo stacco del martedì), **bulgarian split squat al martedì** (gli lascia DOMS difficili da smaltire il giorno dopo: il mercoledì è senza pesi), tricipiti al martedì, face pull al giovedì. Diverge da Vena, che mette il rumeno al day 2.

## Revisione 2026-11-29 (checkpoint microciclo 1)

Decisa dall'utente al checkpoint del MC1:

- Carichi del MC2 come da piano (basi invariate: squat 170, panca 115, stacco 180); il freno di sicurezza non è mai scattato.
- Larsen press e Y-T-W invariati.
- **Riscaldamento a salti uguali in kg**: dal carico di partenza (bilanciere per squat e panca, 60 kg per lo stacco) al primo carico allenante in salti uguali arrotondati a 2,5 kg; 4 serie (5, 3, 2, 1 rip) se il carico è ≥ 100 kg, 3 serie (5, 3, 2) sotto. Prima: 45 / 65 / 80 % del primo carico.

## Revisione 2026-12-16 (stance dello stacco)

Chiarimento dell'utente, nessun carico cambiato:

- Lo stacco del programma è eseguito in **sumo** dal MC1 (stacco principale sumo da agosto 2026; il regular è solo una variante occasionale, annotata come "Regular" nella seduta).
- La base di **180 kg** deriva dal massimale **regular** (190 validato nel P15) ed è applicata così com'è anche al sumo: non esiste un massimale sumo testato. Base mantenuta fino a fine programma; il test facoltativo della W12 darà il primo massimale sumo.
- Riferimento: singola sumo a 165 kg @6,5-7 nel MC2.
- Etichette dello stacco in `programma.v2.yaml` rinominate con "sumo", così lo stance compare nei file di seduta.

## Revisione 2026-12-28 (riscaldamento a salti fissi)

Decisa dall'utente, nessun carico allenante cambiato. Sostituisce il riscaldamento a salti uguali della revisione 2026-11-29:

- **Riscaldamento con partenza e salto fissi**, solo le righe sotto il primo carico allenante: squat da 70 kg a salti di 20 (6, 5, 3 rip), panca da 60 kg a salti di 10 (7, 5, 4, 2 rip), stacco da 70 kg a salti di 20 (5, 5, 3 rip).
- Senza un carico calcolato (tempo bench, test della W12): la prima riga, poi a salire.
- Motivo: è quello che l'utente fa già. Da W4 A a W7 A, 62 delle 71 serie di riscaldamento spuntate hanno questi kg.
- Schemi `squat`, `bench` e `deadlift` in `programma.v2.yaml` al posto di `barbell` e `floor`.

## Massimali di calcolo

| Alzata | Base | Riferimenti |
|---|---|---|
| Squat | **170 kg** | 175 validato P15; MAV 1 a 150 × 1 il 2026-10-03; −5 per lo stop *[adattamento]* |
| Panca | **115 kg** | base conservativa del template; MAV 1 a 120 × 1 il 2026-10-08 |
| Stacco (base da regular, eseguito sumo) | **180 kg** | 190 validato P15; −5 per lo stop sulla base storica 185 *[adattamento]* |

## Struttura settimanale (giorni Vena → miei giorni)

| Giorno | Vena | Squat | Panca | Stacco |
|---|---|---|---|---|
| **A — LUN** | Day 1 | **Volume** + tempo squat | Larsen press | Stacco rumeno (primer per il martedì) |
| **B — MAR** | Day 2 | — | Tempo bench (singola + doppie) | **Volume** |
| **C — GIO** | Day 3 | **Intensità** + fermo in buca | **Intensità** + fermo lungo | — |
| **D — VEN** | Day 4 | *High bar leggero (opzionale)* | **Volume** + presa stretta | **Intensità** + variante con fermo |

Esposizioni: panca 4 · squat 2 (+1 opzionale) · stacco 2. Lo squat high bar del venerdì
riprende la terza esposizione dello squat che ha funzionato su di me: 2 × 6 @RPE 5, circa 90 kg.

## Esecuzione delle varianti

| Esercizio | Esecuzione | Fonte |
|---|---|---|
| Squat, panca, stacco (gara) | Esecuzione di gara | — |
| Tempo squat | Discesa **4"** a velocità costante (non accelerare verso la buca), pausa **0,5"** in buca, salita normale | Vena (salita: *[adattamento]*) |
| Squat fermo in buca | Fermo **1"** in buca (sotto carico conta circa 2 tempi per secondo) | Vena |
| Squat high bar | Bilanciere alto, esecuzione normale | — |
| Larsen press | Piedi sollevati da terra, gambe tese, nessuna spinta delle gambe, glutei sulla panca; tocco al petto senza fermo | utente (confermata); Vena: meno spinta delle gambe, ROM un po' più ampio |
| Tempo bench | Discesa **3-4"**, salita normale; singola @6, poi 2 × 2 al 90 % della singola | Vena + utente (discesa) |
| Panca fermo lungo | Fermo **2"** al petto (circa 4 tempi) | Vena |
| Panca presa stretta | Presa **2-3 dita più stretta** della presa di gara | Vena |
| Stacco fermo (W1-6) | Fermo a **1 cm** da terra per **1"**, poi completa | utente |
| Stacco fermo (W7-11) | Fermo **al ginocchio** per **1"**, poi completa | utente / P15 |
| Stacco rumeno | Cerniera "pura" (ginocchia leggermente flesse e ferme), discesa controllata; **mai sopra RPE 6** (primer per lo stacco del giorno dopo) | Vena (discesa: *[adattamento]*); tetto RPE: utente |
| Bulgarian split squat | Piede posteriore su panca, manubri in mano | — |

## Progressione — microcicli di 3 settimane

| Microciclo | Settimane | Volume: % e ripetizioni | Intensità: % delle doppie | Varianti con fermo |
|---|---|---|---|---|
| MC1 (rientro) | W1-3 | 68 % · 3 × 5 → 6 → 7 | 75 % | 71 % |
| MC2 | W4-6 | 71 % · 3 × 5 → 6 → 7 | 78 % | 74 % |
| MC3 | W7-9 | 74 % · 3 × 5 → 6 → 7 | 81 % | 77 % |
| MC4 | W10-11 | 77 % · 3 × 5 → 6 | 84 % | 80 % |
| Taper | W12 | vedi sotto | | |

- Riferimento Vena (W1): volume **3 × 4 al 73 %**, doppie **3 × 2 al 78 %**, varianti con fermo **74 %**. Il mio MC1 parte 5 punti sotto con una ripetizione in più; dal MC2 le doppie sono allineate a Vena *[adattamento]*.
- **Singola del giorno di intensità**: prima delle doppie, una singola a RPE crescente nel microciclo, **@6 nella prima settimana, @7 nella seconda, @8 nella terza** (interpretazione della descrizione di Vena). In W1 resta @6.
- **Freno di sicurezza** *[adattamento]*: se le doppie superano RPE 7, togli il 5 % per quella seduta. Se succede due settimane di fila sulla stessa alzata, abbassa la base di 5 kg.

## Carichi (kg)

### Squat (base 170)

| | MC1 | MC2 | MC3 | MC4 |
|---|---|---|---|---|
| A — volume 3 × 5/6/7 | 115 | 120 | 125 | 130 |
| A — tempo squat 3 × 2 (Vena 70 %) | 110 | 115 | 120 | 125 |
| C — singola @RPE + 3 × 2 | 127,5 | 132,5 | 137,5 | 142,5 |
| C — fermo in buca 3 × 2 | 120 | 125 | 130 | 135 |

### Panca (base 115)

| | MC1 | MC2 | MC3 | MC4 |
|---|---|---|---|---|
| A — Larsen press 3 × 6/7/8 (Vena 66 %) | 70 | 75 | 77,5 | 80 |
| B — tempo bench: singola @6 + 2 × 2 al 90 % della singola | a RPE | a RPE | a RPE | a RPE |
| C — singola @RPE + 3 × 2 | 85 | 90 | 92,5 | 97,5 |
| C — fermo lungo 3 × 2 | 80 | 85 | 87,5 | 92,5 |
| D — volume 3 × 5/6/7 | 77,5 | 82,5 | 85 | 87,5 |
| D — presa stretta 3 × 5/6/7 (Vena 71 % × 4) | 75 | 80 | 82,5 | 85 |

### Stacco (base 180)

| | MC1 | MC2 | MC3 | MC4 |
|---|---|---|---|---|
| B — volume 3 × 5/6/7 | 122,5 | 127,5 | 132,5 | 137,5 |
| A — stacco rumeno 2 × 6 @RPE 6 (tetto) | a RPE | a RPE | a RPE | a RPE |
| D — singola @RPE + 3 × 2 | 135 | 140 | 145 | 150 |
| D — fermo 2 × 2: **fermo 1 cm** (W1-6) → **fermo al ginocchio** (W7-11) | 127,5 | 132,5 | 137,5 | 142,5 |

## W12 — taper e test (Vena)

Una seduta moderata per mantenere la tecnica, una leggera, poi un **test** con salti
a RPE 6 → 8 → 10, usando come guida le singole del ciclo. Il test è facoltativo:
in alternativa si fa la seduta moderata, si ricalcolano le basi dalle singole @8 e si riparte con un nuovo ciclo.

## Complementari (dopo tutti i fondamentali)

Regole: trazioni e row nei giorni di stacco (B, D), spinte negli altri (A, C), con i tricipiti al martedì dopo il tempo bench; tricipiti una volta
a settimana (la panca li lavora già 4 volte); niente isolamento per squat e stacco (Vena),
tranne il bulgarian split squat del martedì, aggiunto per scelta dell'utente. Spinta verticale
(military press o lento manubri) il giovedì, per scelta dell'utente.

| Giorno | Esercizio | Schema |
|---|---|---|
| A — LUN | Panca inclinata manubri | 1 a cedimento + 2 @8, 8-10 rip (Vena) |
| A — LUN | Curl EZ | 1 a cedimento + 2 @8, 8-10 rip |
| B — MAR | Trazioni (o lat machine) | 1 a cedimento + 2 @8, 8-10 rip |
| B — MAR | Pulley basso | 1 a cedimento + 2 @8, 8-10 rip (Vena) |
| B — MAR | Bulgarian split squat | 3 × 8-10 per gamba @8 (niente cedimento) *[adattamento]* |
| B — MAR | Tricipiti al cavo | 1 a cedimento + 2 @8, 8-10 rip (Vena) |
| C — GIO | Military press (o lento manubri) | 1 a cedimento tecnico + 2 @8, 6-10 rip |
| C — GIO | Face pull 🩹 | 3 × 12-15 @7-8 |
| D — VEN | Seal row (o rematore chest supported 30°) | 1 a cedimento + 2 @8, 8-10 rip |
| D — VEN | Y-T-W 🩹 | 3 × 10 per forma, a corpo libero o 1-2 kg |

- In W1 la serie "a cedimento" si ferma a @8-9 per il rientro *[adattamento]*.
- 🩹 = esercizi del piano di recupero della spalla destra (2026-09-13): **mai a cedimento**. Altro lavoro per la spalla si decide di volta in volta.

## Cardio zona 2 — programma separato

- MER + SAB, 30-45 min (bici, camminata in salita, ellittica) *[adattamento]*: W1-3 2 × 30', W4-6 2 × 40', da W7 2-3 × 45'.
- Intensità *[conoscenza generale, non dalla wiki]*: riesci a parlare a frasi intere; ~60-70 % della FC max.

> [!note] Buco nella wiki
> Né il podcast né il programma Boostcamp definiscono la zona 2: serve una fonte specifica in `raw/`.

## Nutrizione

Vena (podcast) usa una nutrizione ciclica: deficit a inizio blocco → surplus → deficit a fine
blocco. Non applicata in questo ciclo: da decidere.

## Verdetto a posteriori

- **Squat**: _da compilare_
- **Panca**: _da compilare_
- **Stacco**: _da compilare_

## Fonti

- Matt Vena Intermediate Powerlifting Program v3.0 — https://www.boostcamp.app/coaches/matt-vena/matt-vena-intermediate-powerlifting-program (pubblica solo la settimana 1)
- Podcast/video su Vena — `raw/podcasts/AIF/Programma matt vena.md`

## File in questa cartella

- `companion.md` — piano completo (programma native, nessun binario).
