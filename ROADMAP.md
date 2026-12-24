<!-- SPDX-License-Identifier: GPL-2.0-or-later -->
# ROADMAP.md — Goodix 27c6:5125

State machine del progetto. Le regole permanenti, gli invarianti del sensore
e i Human Gate appartengono ad `AGENTS.md`; questo file possiede solo fasi,
gate e criteri di uscita. I dettagli esecutivi e le evidenze storiche sono
on-demand in `docs/` e nell'archivio privato `development/`.

## Gate conclusi

| Gate | Esito | Evidenza |
| --- | --- | --- |
| CH0–CH4 (qualificazione software ChicagoHS) | PASS | [VALIDATION.md](docs/VALIDATION.md), archivio privato CH |
| RELEASE_3_0_0 | pubblicato 2026-10-21 | tag `v3.0.0`, release GitHub |
| RELEASE_3_0_1 | pubblicato 2026-11-05 | tag `v3.0.1`, [VALIDATION_3.0.1.md](docs/VALIDATION_3.0.1.md) |
| RELEASE_3_0_2 | pubblicato 2026-12-12 | tag `v3.0.2`, asset verificati contro il build record firmato |
| MID_TLS_CANCEL_INVESTIGATION | chiuso 2026-12-24 | report privato `development/mid-tls-cancel/REPORT_mid_tls_cancel.md`, piano approvato dal maintainer |

## Fase corrente

```
PHASE=MID_TLS_FIX_IMPORT
PURPOSE=Eliminare l'abbandono mid-TLS sui percorsi di cancellazione/close/deadline
  (wedge MCU osservato su APP12508 reale) senza alterare pairing, Windows Hello
  o stato persistente.
PRIMARY_ARTIFACT=commit P1–P5 su development (import d128bf4 con attribuzione,
  estensione bounded della login deadline, guardrail difensivi, igiene) e
  suite host aggiornate.
EXIT_GATE=import con attribuzione preservata; suite host SIGFM normale e
  ASan/UBSan verdi con i tre test mid-TLS (cancel-deferral a 5 scenari,
  login-deadline extension, guard/resume fail-closed a 7 scenari); i tre
  test verdi anche sotto Chicago (run mirati); suite Chicago native+adapter
  verde; ledger sha256 valido; nessun leak nuovo rispetto alla baseline
  nota; fail-closed su timeout/errori; documentazione tecnica e cache
  allineate.
NEXT=MID_TLS_HARDWARE_VALIDATION (Human Gate separato).
```

## Fasi successive

```
PHASE=MID_TLS_HARDWARE_VALIDATION
PURPOSE=Verificare sul lettore reale che la cancellazione mid-TLS non wedge
  più il MCU e che il reopen same-Claim resti pulito.
PRIMARY_ARTIFACT=verbale privato della sessione supervisionata.
EXIT_GATE=sessione umana autorizzata (max 3 tentativi fisici, stop al primo
  MATCH, recovery Windows OEM disponibile, criteri PASS/FAIL/STOP e rollback
  secondo AGENTS.md); esiti registrati senza promuovere prove offline a live.
NEXT=RELEASE_DECISION.
```

```
PHASE=RELEASE_DECISION
PURPOSE=Decidere pubblicazione del fix (release e/o issue pubblica) e
  chiusura del ciclo mid-TLS.
PRIMARY_ARTIFACT=decisione del maintainer; eventuale release firmata.
EXIT_GATE=autorizzazione esplicita del maintainer a pubblicare; nessuna
  pubblicazione automatica.
NEXT=HARDEN (manutenzione ordinaria e nuovi difetti come nuove fasi).
```

Il rollback a SIGFM resta disponibile solo tramite i tag storici (per
esempio `v2.2.1`); nessun fallback Milan/SIGFM su `main`. ChicagoHS è il
motore canonico: nessuna seconda edizione in parallelo.
