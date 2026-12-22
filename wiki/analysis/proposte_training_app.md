---
type: analysis
analysis_kind: app
origin: repo
status: aperta
creation_date: 2026-12-22
update_date: 2026-12-22
related_sources: []
tags: ["training_app", "proposte", "checkpoint"]
---

# Proposte per la Training App

Miglioramenti dell'app emersi lavorando sulla wiki. Sono proposte: nessuna è approvata finché lo stato non lo dice. Il lavoro sul codice si fa nel repo TrainingApp, con il suo flusso ask, plan, do.

Stati: `proposta`, `approvata`, `fatta`, `scartata` (con il motivo).

| # | Data | Problema osservato | Proposta | Beneficio | Stato |
|---|---|---|---|---|---|
| 1 | 2026-12-22 | Se si corregge una cella, il file della seduta perde il valore previsto; al checkpoint va ricalcolato con `genera_sedute.py`, che duplica le regole del backend | Comando del plugin che scrive nel vault il riepilogo del microciclo: previsto, eseguito, aderenza, 1RM stimati, record | Checkpoint senza ricalcoli | proposta |
| 2 | 2026-12-22 | Se manca la cartella del microciclo, il plugin scrive in `raw/journal/<anno>/` (successo con `2026-12-21 W7 A.md`) | Il plugin crea la cartella del microciclo | Nessuna cartella da preparare; con la 1 si può eliminare `genera_sedute.py` | proposta |
| 3 | 2026-12-22 | Se il programma cambia a metà ciclo, va reimportato a mano con `curl` e token | Reimport del programma dal plugin anche a metà ciclo | Nessun comando da terminale | proposta |
