---
provenance: [sources/2026-11-13-primer-md-fonte-di-verita-del-progetto-family-bot]
status: active
timestamp: 2026-11-18
title: Roadmap
type: Pagina
---
# Roadmap

Milestone del progetto e criteri con cui ciascuna si considera chiusa (§11). L'ordine è sequenziale: una milestone alla volta, senza anticipare le successive (§13). Fonte: [[sources/2026-11-13-primer-md-fonte-di-verita-del-progetto-family-bot]].

## Milestone

| # | Milestone | Criteri di accettazione |
|---|---|---|
| M0 | Fondamenta: repo, `uv`, lint/type-check, config, Dockerfile, compose con MongoDB, porte e fake, setup GCP manuale (progetto, API, budget alert), CI | `pytest` e lint passano; l'app parte in container; checklist Fase A verificata |
| M1 | Task core su MongoDB: modelli, repository con **contract test**, servizi, RRULE, audit | Test su ricorrenze mensili con finestra, completamento, snooze, concorrenza ottimistica |
| M2 | Deploy su Cloud Run + webhook Telegram + agente con tool dei task; Secret Manager; CD con Workload Identity Federation; `agent_runs` | "Ricordami di chiamare l'idraulico giovedì" crea un task previa conferma, in cloud |
| M3 | Promemoria event-driven: Cloud Tasks + worker + dedupe + Scheduler (digest) | Nessun doppio invio sotto retry; task rimandato → nessun invio al vecchio orario |
| M4 | Google Calendar: sync con `syncToken` in `calendar_events`, tool di lettura, creazione evento con conferma | Sync idempotente; gestione eventi cancellati e token scaduto |
| M4.5 | Routing locale: Laya in shadow, dataset etichettato, fine-tuning, canary delle letture | Accuratezza held-out ≥ 95%; **0** scritture instradate senza LLM; chiamate LLM ridotte — chiusa il 2026-11-22, gate in fase shadow |
| M4.6 | Eventi esistenti: `update_event`/`delete_event` con conferma, `If-Match`, cache e audit | Correzione senza duplicati; cancellazione idempotente — `v0.6.0` |
| M4.7 | Eventi ricorrenti: serie in calendario (`rrule`), cancellazione di una occorrenza o della serie con bottoni etichettati, più date in una sola conferma, sync best-effort | «Tutti i giovedì» crea una serie; niente righe fantasma; la scelta una/tutte è un bottone — **raggiunto il 2026-11-22** (`v0.7.3`) |
| M5 | Dashboard in sola lettura: `/api/v1` GET, login Google OIDC, viste minime | Utente non registrato → 403; log agente solo admin — **raggiunto il 2026-11-23** (`v0.8.0`) |
| M6 | Vocali con STT gestito | Un vocale in italiano diventa un task corretto — **raggiunto il 2026-11-24** (`v0.9.0`); dettagli in [[progetto/m6-vocali]] |
| M7 | Link e immagini: estrazione evento con conferma | Un link con data/luogo produce una proposta strutturata — **raggiunto il 2026-11-26** (`v0.11.1`) |
| M7.1 | Link: lettura della pagina, JSON-LD, contesto non fidato, bozza di evento con conferma | Link con data/luogo → proposta senza scritture; link malevoli innocui — **raggiunto il 2026-11-26** (`v0.10.0`): link e pagina ostile verificati dal telefono; i siti anti-bot rispondono 403 e la via è la foto; dettagli in [[progetto/m7-1-link]] |
| M7.2 | Immagini: OCR gestito (Cloud Vision, `TEXT_DETECTION`, endpoint `eu`), bozza di evento con conferma | Una foto di un volantino produce una proposta; l'immagine non viene conservata — **raggiunto il 2026-11-26** (`v0.11.1`): foto, OCR e duplicati verificati dal telefono; dettagli in [[progetto/m7-2-foto]] |
| M8 | Menu: documenti su GCS, estrazione menu del nido, piano settimanale, lista della spesa | Piano `draft` → `confirmed`; modifica a linguaggio naturale — **chiusa** (`v0.14.0`): M8.1–M8.3 fatte |
| M8.1 | Documenti su GCS temporanei, menù del nido da PDF e screenshot, estrazione strutturata, file cancellato dopo la lettura | PDF e screenshot diventano `nursery_menus`; su GCS non resta nulla; un volantino non propone il salvataggio — **raggiunto il 2026-11-28** (`v0.12.1`), prova dal telefono riuscita con i giorni 1 e 2 nella stessa settimana; dettagli in [[progetto/m8-1-documenti]] |
| M8.2 | Piano delle cene `draft`/`confirmed`, generazione da menù del nido e calendario, lista della spesa, preferenze di famiglia | «Preparami il menu» propone sette sere (anche avanzi/fuori), il tap conferma e un secondo tap non riscrive; una settimana confermata non si rigenera — **raggiunto il 2026-11-29** (`v0.13.0`, su `main`), prova dal telefono riuscita; dettagli in [[progetto/m8-2-menu]] |
| M8.3 | Modifica a linguaggio naturale di un piano confermato, rigenerazione, vista in dashboard, prova dal telefono | «Sposta il pesce a giovedì» scambia le due cene e la spesa si aggiorna; la SPA mostra piano (anche bozza), menù del nido e preferenze — **raggiunto il 2026-11-29** (`v0.14.0`), prova dal telefono riuscita; dettagli in [[progetto/m8-3-modifica]] |
| M9.1 | Osservabilità: tracciamento end-to-end con OpenTelemetry e Cloud Trace, trace id nei log, `traceparent` nei task | Un errore del worker è in una traccia che parte dalla richiesta; i log dei due servizi hanno lo stesso trace id — **raggiunto il 2026-11-29** (`v0.15.0`); dettagli in [[progetto/m9-osservabilita]] |
| M9.2 | Operatività: alert log-based, dashboard e uptime come JSON, canale email, runbook | Un errore del worker genera un alert email e ha una procedura — **raggiunto il 2026-11-30** (`v0.16.0`) |
| M10 | Memoria della conversazione: contesto breve dei turni precedenti, ricavato da `agent_runs` e passato come `message_history`; Cartographer resta memoria di ingegneria ([[progetto/m10-memoria]]) | Il bot può rispondere a una propria domanda al turno dopo; finestra breve e costo misurato — **raggiunto il 2026-12-01** (`v0.17.0`), prova dal telefono riuscita; costo attribuito in `agent_runs.memory_messages` |
| M11.1 | Backoffice del menù (ex M12.1): **API** che modifica un piano già programmato | Solo piani confermati: scambia, togli e metti dal web, spesa ricalcolata, `409` su versione, audit `WEB`; niente «rigenera» online — dettagli in [[progetto/m11-backoffice]] |
| M11.2 | Backoffice delle preferenze (ex M12.2): **API** che le modifica | Stesse route, ruoli, concorrenza e audit di M11.1, in un rilascio separato — dettagli in [[progetto/m11-backoffice]] |
| M11.3 | UI del backoffice: prototipo e SPA per menù e preferenze, con le skill di prototipazione fornite dall'operatore | I controlli compaiono solo con `editable`/`preferences_editable`; scambia, togli e metti funzionano dal browser, `409` su versione, nessun `innerHTML` — **implementata il 2026-12-05**, prova dal browser da fare; dettagli in [[progetto/m11-backoffice]] |
| M12 | Redesign della SPA e pannello di amministrazione: navigazione per sezioni e un'unica area per le configurazioni statiche (membri, preferenze, notifiche), invece dei controlli sparsi | Un admin gestisce membri (ruolo, Telegram ID, timezone, stato, notifiche) da un'unica area; le preferenze restano per tutti i membri attivi; `PATCH`/`POST` admin-only con `expected_version`, audit `WEB` e `409`; niente segreti nella SPA — dettagli in [[progetto/m12-redesign-spa-admin]] |
| M13 | Apprendimento dall'uso (ex M12): esiti derivati, set golden ed `agent_eval`, report settimanale, fatti appresi, candidati di prompt ed esempi | ≥90% dei run etichettati e 50 casi golden; ogni modifica al prompt passa il gate; ≥3 modifiche promosse senza regressioni; il router al gate o rinvio esplicito — **in corso**: M13.1 (`v0.20.0`, misura) **chiusa il 2026-12-10**; M13.2 (`v0.21.0`→`v0.21.1`, fatti) **in produzione dal 2026-12-12/13**, verifica in corso; M13.3 `v0.22.0` — dettagli in [[progetto/m13-apprendimento-dall-uso]] |
| M14 | Cose da fare condivise e calendario (I7): task con assegnatario opzionale, spunta per persona, presa in carico e riapertura; promemoria fan-out per le voci condivise; promozione esplicita di eventi/serie con riconciliazione dal sync; sezione SPA dedicata | Un evento promosso notifica i destinatari giusti, la spunta registra `completed_by` e ferma i promemoria accodati agli altri — **in produzione** (`v0.22.0`, 2026-12-15, revisione `family-bot-api-00072-zen`) |
| M15.1 | Turno asincrono: il webhook accoda l'evento e il worker esegue il turno o il tap; inbox per utente, lease, freschezza 120 s, risposta preparata prima dell'invio, retry fuori dalla richiesta | Un turno lento non produce un 504; due eventi dello stesso utente restano in ordine; un retry non duplica run — **in produzione** (2026-12-27, `v0.23.0`, revisione `family-bot-api-00080-loh`) |
| M15.2 | Chores e carico (ex M15): **prima progetta**, poi implementa | Carico calcolato da funzione deterministica; l'LLM propone e motiva — `v0.24.0` |
| M16 | **SonarCloud in CI**: analisi nel job `python` di `ci.yml` (Automatic Analysis disattivata in SonarCloud), `sonar-project.properties`, action pinnata a SHA, copertura Python via `pytest-cov` e secret `SONAR_TOKEN`; analisi non bloccante | Una PR riceve il check SonarCloud con la copertura; il gate non blocca ancora — `v0.25.0` |
| M17 | **Pulizia Sonar, pipeline e container**: `uses:` pinnate a SHA, `permissions` a livello job, `--ignore-scripts` su `npm ci`, flag di `uv`/`npx` e `Dockerfile`, triage `secrets:S6694` (falso positivo sul Mongo locale del CI) — 40 issue | Zero issue aperte della classe (`githubactions`, `docker`, `secrets`) — `v0.26.0` |
| M18 | **Pulizia Sonar, sicurezza del codice**: path traversal `pythonsecurity:S8707` nei CLI (`agent_eval`, `routing_eval`, `routing_export`) e default HTTP `python:S5332` in `container.py` — 5 issue | Zero issue aperte della classe; `new_security_rating` 1 — `v0.27.0` |
| M19 | **Pulizia Sonar, bug e manutenibilità**: dereferenziamento `None` in `sync_calendar.py`, scrittura file sincrona in async, assert tautologico in `test_reminder.py`, regex con backtracking in `dashboard/src/config.ts` — 4 issue | Tutte le 49 issue chiuse; `new_reliability_rating` 1, manutenibilità A, gate verde (copertura nuovo codice 76% contro soglia 80%: va alzata o la soglia concordata) — `v0.28.0` |
| M20 | **SonarCloud gate bloccante**: `sonar.qualitygate.wait=true`, regola in primer/AGENTS/KB, verifica con un rilievo introdotto apposta | Una PR con un rilievo nuovo fallisce la CI; `main` verde — **fatta e verificata il 2027-01-02**, rilasciata in `v0.29.0` (revisione API `family-bot-api-00082-ced`, worker `family-bot-worker-00047-c5q`) |
| M13.3 | *(Rinviata in fondo)* Candidati e promozione: dataset di routing, fine-tuning, canary delle letture e debito del router | Il router al gate o rinvio esplicito; versione da fissare al rilascio |

Per l'use case 4 (gestione della casa) vale la regola generale: il bot **propone**, ogni membro **conferma** (§11).

## Stato corrente

- **M0 — fondamenta** è completata.
- **M1 — Task core** è completata (`done`): obiettivo, decisioni, criteri ed esito in [[progetto/m1-task-core]].
- **M2 — Deploy, Telegram e agente** è completata (`done`): criterio raggiunto dal telefono, rilascio `v0.2.0` con canary. Piano, decisioni ed esito in [[progetto/m2-deploy-telegram-agente]].
- **M3 — Promemoria event-driven** è completata (`done`): rilascio `v0.3.0` con coda Cloud Tasks, worker privato, due job Scheduler e bottoni sul promemoria. Esito e ostacoli in [[progetto/m3-promemoria-event-driven]].
- **M4 — Google Calendar** è `done` (2026-11-19): sync in cache, cancellati e token scaduto gestiti, creazione con conferma verificata dal telefono. Esito in [[progetto/m4-google-calendar]].
- **M4.5 — Routing locale** è `done` (2026-11-22, chiusa dall'operatore): shadow via MCP in `v0.5.0`, baseline zero-shot 68,3%; il gate di accuratezza e il fine-tuning restano nella fase shadow. Esito in [[progetto/m4-5-routing-locale]].
- **M4.6 — Eventi esistenti** è `done` (2026-11-21), `v0.6.0`: correzione senza duplicati e cancellazione idempotente. Esito in [[progetto/m4-6-eventi-esistenti]].
- **M4.7 — Eventi ricorrenti** è `done` (2026-11-22), `v0.7.3`: serie in calendario, più date con una sola conferma, verifica dal telefono superata. Esito in [[progetto/m4-7-eventi-ricorrenti]].
- **M5 — Dashboard in sola lettura** è `done` (2026-11-23), `v0.8.0`: API `/api/v1` con token Firebase e SPA su Firebase Hosting (`family-bot-dev.simonecastellani.com`), deploy indipendenti. Login verificato dal telefono; estraneo → 403 e log solo admin coperti dai test. Dettagli in [[progetto/m5-dashboard]].
- **M6 — Vocali con STT gestito** è `done` (2026-11-24), `v0.9.0`: la trascrizione diventa il testo del turno, l'audio non viene conservato e la prova dal telefono è passata. Esito in [[progetto/m6-vocali]].
- **M7.1 — Link** è `done` (2026-11-26), `v0.10.0` (revisione `family-bot-api-00040-goq`): la pagina viene letta una volta e scartata, il contenuto è non fidato e la proposta resta da confermare. La prova dal telefono ha confermato link e pagina ostile; i siti dietro protezione anti-bot (Ticketmaster) rispondono 403 a Cloud Run e per quegli eventi la via è la foto. Dettagli in [[progetto/m7-1-link]].
- **M7.2 — Foto con OCR** è `done` (2026-11-26), `v0.11.1` (revisione `family-bot-api-00044-yim`): la photo più grande (o l'immagine inviata come file) viene letta da Cloud Vision sull'endpoint `eu`, l'immagine è scartata e il testo è contesto non fidato. La prova dal telefono ha rilevato un evento duplicato, ora intercettato da `FindCalendarDuplicateService`, e la riprova è passata. Dettagli in [[progetto/m7-2-foto]].
- **M8.1 — Documenti e menù del nido** è chiusa (`done`, 2026-11-28), `v0.12.1` (API `family-bot-api-00048-gaj`, worker `family-bot-worker-00029-jlx`): PDF e screenshot diventano un menù per settimana, il file viene cancellato dopo l'estrazione. La prova dal telefono è passata (giorni 1 e 2 nella stessa settimana) dopo aver corretto l'audience OIDC dei task e il rifiuto delle schermate di un solo giorno. Dettagli in [[progetto/m8-1-documenti]].
- **M8.2 — Piano delle cene e preferenze** è chiusa (`done`, 2026-11-29), `v0.13.0` su `main` e in produzione: bozza delle sette sere, spesa derivata, preferenze di famiglia e conferma; la prova dal telefono è passata (piano 30/11 confermato e preferenza sugli gnocchi). Dettagli in [[progetto/m8-2-menu]].
- **M8.3 — Modifica del menù e vista dashboard** è chiusa (`done`, 2026-11-29), `v0.14.0`: modifica in chat (scambia, avanzi/fuori, rigenera), spesa ricalcolata e vista menu in sola lettura (anche la bozza); la prova dal telefono è passata. Dettagli in [[progetto/m8-3-modifica]].
- **M8 è chiusa** (`done`, 2026-11-29, `v0.14.0`): M8.1, M8.2 e M8.3 in produzione.
- **M9 — Osservabilità e operatività** è chiusa (`done`, 2026-11-30, `v0.16.0`): tracce OTel verso Cloud Trace, alert log-based, uptime e runbook. Dettagli in [[progetto/m9-osservabilita]].
- **M10 — Memoria breve della conversazione** è chiusa (`done`, 2026-12-01, `v0.17.0`): gli ultimi 30 minuti della stessa chat passano al modello come `message_history`; prova dal telefono riuscita. Dettagli in [[progetto/m10-memoria]].
- Il passaggio da una milestone alla successiva si misura con i **criteri di accettazione** della tabella, non con il numero di attività svolte.
- **M11 — Backoffice del menù e delle preferenze** è chiusa (`done`, 2026-12-06, `v0.18.0`): M11.1/M11.2 **API** live nella revisione `family-bot-api-00060-zuh` (2026-12-05), **M11.3** UI in produzione (vista/modifica a lista, trascinamento delle sere, form preferenze), prova dal browser riuscita. Dettagli in [[progetto/m11-backoffice]].
- **M12 — Redesign della SPA e pannello di amministrazione** è `done` (2026-12-07, `v0.19.0`): navigazione per sezioni e configurazioni statiche in un'unica area; membri e notifiche admin-only, preferenze per tutti. Dettagli in [[progetto/m12-redesign-spa-admin]].
- **M13 — Apprendimento dall'uso** (ex M12) è **in corso**: M13.1 (misura, `v0.20.0`) è **chiusa** (2026-12-10, revisione `family-bot-api-00064-hez`): etichette derivate, set golden, `agent_eval`, report settimanale e prova dal telefono riuscita (confermata, rifiutata, corretta). M13.2 (fatti, `v0.21.0`→`v0.21.1`) è **in produzione dal 2026-12-12/13** (revisione `family-bot-api-00068-poq`), con la verifica in corso; M13.3 (promozione e router) è rinviata in fondo. Dettagli in [[progetto/m13-apprendimento-dall-uso]].
- **M14 — Cose da fare condivise e calendario** è **in produzione** (`v0.22.0`, 2026-12-15, revisione `family-bot-api-00072-zen`).
- **M15.1 — Turno asincrono** è **in produzione** dal 2026-12-27 (`v0.23.0`, revisione `family-bot-api-00080-loh`, worker `family-bot-worker-00046-9jg`); prova dal telefono da fare. **M15.2 — Chores e carico** è la prossima (`v0.24.0`).
- **M16–M20 — Qualità con SonarCloud** sono pianificate (`v0.25.0`–`v0.29.0`): analisi SonarCloud in CI al posto dell'Automatic Analysis, pulizia delle 49 issue esistenti per classe (pipeline e container, sicurezza del codice, bug e manutenibilità) e quality gate bloccante solo alla fine.
- Le domande che possono bloccare o rimandare una milestone sono raccolte in [[progetto/questioni-aperte]].
- Le istruzioni con cui l'agente lavora e la definizione di done sono in [[sviluppo/convenzioni-agenti]].
- Le regole architetturali non negoziabili sono in [[architettura/regole]].

## Idee non pianificate

Le idee di prodotto non ancora pianificate non entrano nella tabella: stanno in
[[progetto/idee-evolutive]] e nell'elenco canonico
`{{repo:family-bot}}/docs/idee-evolutive.md`. Non hanno numeri di milestone né
versioni; si promuovono qui solo quando diventano lavoro.

## Dove vivono le cose

Regola di proprietà (2026-11-29): ogni fatto ha un solo proprietario.

| Fatto | Dove | Quando si aggiorna |
|---|---|---|
| Decisioni, invarianti, criteri di accettazione | `{{repo:family-bot}}/primer.md` | quando la decisione è presa |
| Comandi, vincoli operativi, poche righe di stato | `{{repo:family-bot}}/AGENTS.md` | quando cambia il modo di lavorare |
| Storia, dettaglio di design, evidenze, runbook | questa KB | durante la milestone |
| Stato corrente | questa pagina | a ogni cambio di stato |

- In caso di conflitto **il primer vince sulla KB**; la KB vince sulla memoria dell'agente.
- Una pagina KB **cita** il primer, non lo riscrive: una regola nuova va nel primer nello stesso giro (o alla chiusura).
- **Uno stato senza commit o tag è una bozza**: una riga chiusa cita tag o revisione; una riga «nel codice» senza un commit su `main` non è uno stato.
- A ogni chiusura di milestone la pagina elenca quali decisioni sono migrate nel primer e in AGENTS, o dichiara che non ce ne sono. La storia non si duplica in `AGENTS.md`.
