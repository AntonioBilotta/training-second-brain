# Templates

File di partenza per popolare `raw/`. Non sono contenuti della wiki: si **copiano** nella destinazione e si compilano lì. Le regole sono in `CLAUDE.md`.

| Template | Copia in | Uso |
|---|---|---|
| `raw_program_companion.md` | `raw/programs/YYYY/<program>/companion.md` | Programma nuovo, del coach o scritto da te (`coach: self`). |
| `raw_check_bilancia.md` | `raw/journal/YYYY/<cartella del periodo>/YYYY-MM-DD_check_bilancia.md` | Quando misuri la composizione corporea. |

Per un programma scritto da te aggiungi al companion il programma strutturato nel formato `training-program/v1`, sul modello di `raw/programs/2026/2026-11-09_self_vena_aif/programma.v2.yaml`.

Le sedute non hanno un template: le scrive il plugin Training App con "Prepara seduta".

Da iPad: apri il template in Obsidian, `Copy all`, crea il file nella destinazione e sostituisci i segnaposto `<...>`.

Se cambi un campo del frontmatter di un template, aggiorna anche `CLAUDE.md` se lo cita.
