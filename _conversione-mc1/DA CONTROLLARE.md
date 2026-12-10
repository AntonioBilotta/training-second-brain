# Conversione MC1 – stato

Aggiornato il 2026-12-10, dopo le correzioni. I 12 file sono in `raw/journal/2026/da 2026-11-09 a 2026-11-27 self_vena_aif/`, gli originali in `raw/journal/2026/_checklist-v1 MC1/`. Il reader del plugin legge i 12 file senza errori.

I commenti `DA CONTROLLARE` rimasti nei file spariscono quando "Invia seduta" riscrive il file.

## Corretto

- [x] **W1 D** Squat high bar, serie 2: 90 kg
- [x] **W2 A** Stacco rumeno, serie 1-2: 70 kg
- [x] **W2 C** Squat — intensità, singola da 150: RPE 7,5
- [x] **W2 D** `actual_date`: 2026-11-21
- [x] **W3 C** Military press, serie 3: 60 kg
- [x] **W3 C** Face pull, serie 1-3: 25 kg

## Rimasto com'era (da cambiare solo se è sbagliato, prima dell'invio)

Una seduta inviata è chiusa in Workouts e non cambia più.

- [ ] **W2 B** Pulley basso: serie 3 a 69, le altre a 68
- [ ] **W3 A** Curl EZ, serie 3: 30 kg ma senza spunta, non viene inviata
- [ ] **W1 D** e **W2 D** Y-T-W: 0 kg, giusto se a corpo libero
- [ ] **W1 A** Stacco rumeno, serie 2: RPE 4 (da `rpe::`), la serie 1 ha l'obiettivo 6
- [ ] Military press, serie 1, in **W1 C**, **W2 C**, **W3 C**: "a cedimento tecnico" = RPE 10
- [ ] Ripetizioni a intervallo, si registra il minimo (`8-10` = 8, `12-15` = 12):
  - **W1 A** Panca inclinata, Curl EZ
  - **W1 B** Trazioni, Pulley, Bulgarian, Tricipiti
  - **W1 C** Face pull
  - **W1 D** Seal row
  - **W2 A** Panca inclinata, Curl EZ
  - **W2 B** Tricipiti
  - **W3 C** Face pull

## Invio

"Invia seduta" su ogni file, dal più vecchio. Il backend è già acceso.

- [ ] W1 A – 23 serie
- [ ] W1 B – 20 serie, avviso sul riscaldamento "a salire" (normale)
- [ ] W1 C – 26 serie
- [ ] W1 D – 25 serie
- [ ] W2 A – 22 serie
- [ ] W2 B – 22 serie, stesso avviso
- [ ] W2 C – 25 serie
- [ ] W2 D – 24 serie
- [ ] W3 A – 20 serie
- [ ] W3 B – 22 serie, stesso avviso
- [ ] W3 C – 28 serie
- [ ] W3 D – saltata, nessuna serie

Alla fine: verifica in Workouts e Progress, commit nel vault, poi cancella `_conversione-mc1/`.
