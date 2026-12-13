---
title: "M13 — Apprendimento dall'uso"
type: Pagina
provenance: [sources/2026-11-13-primer-md-fonte-di-verita-del-progetto-family-bot]
status: in-progress
timestamp: 2026-12-05
---
# M13 — Apprendimento dall'uso

Milestone registrata il 2026-11-28, **dopo M9, M10, M11 e M12 (redesign della SPA e pannello admin)**: quando ci sono monitoraggio, memoria breve e configurazione centralizzata, l'anello di apprendimento può appoggiarsi a loro. Non si apre prima: una milestone alla volta ([[progetto/roadmap]]). Chores e carico restano **M14**.

**Stato: in corso.** M13.1 (misura) è **chiusa** (`v0.20.0`, 2026-12-10): etichette derivate su `agent_runs`, correzioni collegate, set golden (40 + 10 held-out) con `agent_eval`, report settimanale in `learning_reports` e etichetta nel log agente. In produzione (revisione `family-bot-api-00064-hez`), con prova dal telefono riuscita: una run `confermata`, una `rifiutata`, una correzione `corretta`; cifre del gate in `docs/learning-loop.md` (100,0% prima/dopo). **M13.2 (fatti) è in produzione** (`v0.21.1`, 2026-12-13, revisione `family-bot-api-00068-poq`; `v0.21.0` era del 2026-12-12, revisione `00066-jer`): migrazione indici, canary e smoke verdi. `v0.21.1` aggiunge categorie e recupero per richiesta, la conferma che cita il fatto, **Ritira** per un fatto attivo, la pulizia delle proposte scadute e il report al **lunedì**. La **verifica** (30 proposte controllate a mano, due settimane d'uso) è in corso e precede M13.3.

## Obiettivo

Chiudere l'anello **segnale → miniera offline → candidato → eval → promozione** sull'uso reale della famiglia, senza che nulla si auto-modifichi in produzione. La famiglia non deve vedere differenze nei primi due incrementi: prima si misura, poi si cambia.

Il sensore esiste già: `agent_runs` registra input, step (tool chiamati), azioni con stato, esito, `route` e token ([[architettura/agente]]). Oggi l'unico consumatore è l'export per il router; M13 aggiunge gli altri.

## Perché dopo M9, M10 e M11

| Da | Cosa si usa | Cosa **non** è |
|---|---|---|
| M9 | trace per capire perché un caso golden fallisce, alert quando un tasso peggiora | M9 non etichetta i turni e non ha un set di valutazione |
| M10 | turni collegati e follow-up («no, sposta a giovedì») come coppie di correzione già in dialogo | M10 è contesto breve, non fatti durevoli della famiglia |
| M4.5a | shadow, export, `routing_eval`, set congelato | manca la parte automatica: export periodico, qualità del dataset, canary |

La memoria di M10 vive nel turno; i fatti appresi di M13 vivono in Firestore con provenienza. La KB resta la memoria **di ingegneria**, non dei dati famigliari.

## Incrementi

### M13.1 — Misura (nessun cambiamento visibile) — `v0.20.0`, implementata

- Etichetta derivata su `agent_runs`: `accepted` / `rejected` / `ignored` / `failed` / `corrected` / `unlabeled`, calcolata quando l'azione si risolve e, per le scadute, dal job notturno che già chiama `expire_actions`.
- `correction_of`: all'avvio di un turno si cerca l'ultimo run della chat (indice `agent_runs(chat_id, created_at desc)`) e lo si collega se è finito da meno di 30 minuti con rifiuto, scadenza, fallimento o entità poi modificata.
- `superseded_by`: se entro 30 minuti il membro modifica o cancella la stessa entità appena confermata, il run che l'aveva proposta diventa `corrected`. È il segnale più forte e non costa una domanda alla famiglia.
- **Set golden** + `agent_eval`: ~50 casi con orologio fisso, tool attesi e campi chiave del payload; 3 giri, mediana, accuratezza per workflow, token e costo; exit code non-zero sotto soglia. È il gate di ogni modifica futura, come `routing_eval` per Laya.
- `retro.py`: solo aggregazioni, nessun LLM (rifiuti per tipo, scadenze ignorate, run falliti, turni senza tool, `route` vs etichetta, costo per membro).
- Report settimanale: la domenica dentro `RunDailyMaintenanceService` (i 3 job Scheduler gratuiti sono già usati), documento `retro_reports` + riga Telegram all'admin. Best-effort: non deve rompere retention.

**Criteri**: ≥90% dei run chiusi con un'etichetta; 50 casi golden congelati; `agent_eval` riproducibile (mediana stabile su 3 giri); baseline scritta in `{{repo:family-bot}}/docs/learning-loop.md`; report visibile all'admin; zero differenze di comportamento verso la famiglia.

**Rischio**: 50 casi sono pochi e invecchiano. Mitigazione: 40 di valutazione + 10 di held-out, refresh trimestrale dal report, set versionato.

### M13.2 — Fatti appresi — `v0.21.0`, in corso

- Collection `learned_facts` (nome provvisorio, si fissa qui): `_id`, `scope` (`member`/`family`), `key`, `value`, `text`, `provenance` (run id + data), `support_count`, `status` (`proposed`/`active`/`retired`), `last_confirmed_at`, `version`. **Non** è `family_preferences`, che è il cibo di M8.2.
- Estrazione **solo da scritture confermate**, mai da link/foto/testo non fidato: una serie con `rrule` confermata è un fatto; lo stesso orario ripetuto su più eventi confermati è un candidato con `support_count`.
- Approvazione dell'admin **con bottoni in Telegram** (stessa logica conferma-prima-di-scrivere, TTL 7 giorni): `/api/v1` resta in sola lettura.
- Iniezione nel system prompt: blocco delimitato «Fatti verificati», max 12 fatti / 600 caratteri, solo `active`, trattati come dati e non come istruzioni.
- Dashboard: vista **admin-only** in sola lettura, con provenienza e stato.

**Realizzato (2026-12-08/10)**: collection e dominio `learned_facts` (chiave univoca `scope`+`key`), estrazione notturna dalle serie `calendar.create` e dai task ricorrenti confermati, più le **routine** (tre eventi con lo stesso titolo nello stesso giorno/ora, senza `rrule`), solo da input `text`/`voice` (link/foto/documenti esclusi); `support_count` = run distinti; massimo 3 proposte per notte; approvazione con bottoni Telegram `ft:<id>:<a|r>` riservata all'admin, TTL 7 giorni, audit `fact.approved`/`fact.retired`; **pensionamento su cambio di orario** (approvare il nuovo ritira il vecchio sullo stesso soggetto); iniezione di max 12 fatti / 600 caratteri in `<fatti_verificati>` (dati, non istruzioni); `GET /api/v1/learned-facts` admin-only e blocco read-only in Attività. **Aggiunto il 2026-12-13 (M13.2b)**: `category` sul fatto (`identity`/`constraint`/`routine`/`place`); identità e vincoli sempre nel prompt, routine e luoghi solo se la richiesta li tocca (recupero lessicale, budget 12/600); la conferma cita il fatto; **Ritira** per un fatto attivo (route admin, audit); pulizia notturna delle proposte scadute; report spostato al **lunedì** (riporta la settimana appena conclusa, non quella di sei giorni prima). Regola scritta nel primer: fatti = verità stabili, stato = tool.

**Restano**: pensionamento su **cancellazione** della serie (il payload porta le occorrenze, non il master), un recupero semantico se i fatti crescono, e la verifica (30 proposte a mano, due settimane, `agent_eval` del nuovo prompt).

**Criteri**: precisione ≥90% su 30 proposte verificate a mano; **0** fatti originati da contenuto non fidato; approvazione possibile solo all'admin; dopo 2 settimane, correzioni su richieste ricorrenti e token per turno in calo rispetto alla baseline M13.1.

### M13.3 — Candidati e promozione — `v0.22.0`

- Procedura `docs/learning-loop.md` + runbook: dal report ai candidati (prompt, esempi few-shot, test mancante), in una **PR** con il diff e il numero dell'eval prima/dopo. La generazione dei candidati è un lavoro d'agente guidato dall'operatore; il merge resta umano.
- Banca esempi few-shot versionata, scelta per workflow, con test di non contaminazione rispetto al golden.
- Router (chiude il debito di [[progetto/m4-5-routing-locale]]): export automatico periodico, report di qualità del dataset, fine-tune a ≥1.000 esempi, canary delle sole `query` al gate 95%. Resta la leva che riduce il debito del provider.

**Criteri**: almeno 3 modifiche passate dal gate e rilasciate; nessuna regressione sul golden per 3 rilasci consecutivi; il gate del router o misurato o dichiarato esplicitamente rinviato.

## Laya e fine-tuning (deciso il 2026-12-08)

Il lavoro su Laya resta qui (M13.3), dopo i fatti appresi (M13.2), in tre incrementi: **M13.3a** anello di promozione, **M13.3b** domande di Laya, **M13.3c** dataset e gate.

- **Domande come dato** (`--questions`, `QUESTIONS_VERSION`): si congelano **prima** di addestrare, perché finiscono in ogni riga del dataset. Set: 60 frasi congelate + 100 dev / 50 held-out reali, etichettati a mano e fuori da git. La variante si sceglie sulla **precisione di `query`** e sulla matrice di confusione, non solo sulla media.
- **Dataset a 5 classi**: `ingest` dal canale (`input_kind`), `chat` euristica + revisione, turni multi-intento scartati, run `corrected` esclusi, dedupe normalizzato, tetti per classe, split per data e per testo.
- **`routing_samples`** in Firestore oltre i 90 giorni di `agent_runs`; il testo grezzo non esce.
- **Kaggle con dataset sanitizzato**: sostituzioni deterministiche con valori finti plausibili (non segnaposto), `--verify` come gate, revisione a campione. Dettagli in [[architettura/sicurezza]] e [[progetto/m4-5-routing-locale]].
- **Canary rinviato per iscritto**: il percorso attivo non esiste (`llm_used` è sempre `true`); M13.3 misura il gate offline, il canary delle sole `query` sarà un incremento suo.

## Decisioni prese (2026-12-07)

1. **PII nel golden set**: casi riscritti con nomi e date fittizi in `tests/fixtures/golden/`; run grezzi solo in Firestore, mai in git.
2. **Canale di approvazione dei fatti appresi**: bottoni in Telegram, admin-only, TTL 7 giorni, audit `TELEGRAM`; `/api/v1` resta in sola lettura (§10 invariato).
3. **Scope**: un solo campo `member`/`family`.
4. **Retention**: `agent_runs` 90 giorni; i fatti senza retention ma `retired` quando contraddetti.
5. **Rilascio**: tre minor — M13.1 `v0.20.0`, M13.2 `v0.21.0`, M13.3 `v0.22.0`; M14 slitta a `v0.23.0`.
6. **Golden**: 40 casi di sviluppo + 10 held-out, refresh trimestrale, `prompt_version` su ogni run.

## Realizzato in M13.1

- Etichette `accepted`, `rejected`, `ignored`, `failed`, `corrected`, `answered`, `unlabeled` con precedenza dichiarata (`derive_label`); `answered` esiste perché un turno senza proposte non è «senza etichetta», e il denominatore del 90% sono i turni con proposta.
- `resolution_reason` sull'azione: `member_rejected` ≠ `alternative_not_chosen` ≠ `expired` ≠ `failed`.
- Correzione: `correction_of` all'avvio del turno verso un precedente `rejected`/`ignored`/`failed` entro 30 minuti; `superseded_by` alla conferma, quando il `result_ref` dell'azione tocca l'entità di un turno precedente. Solo scritture del bot: dal web servirebbe `origin_run_id` su ogni entità.
- `prompt_version` = hash corto delle istruzioni statiche, su ogni run.
- `app/cli/agent_eval.py` + `docs/learning-loop.md` con il gate («nessuna modifica a prompt o strumenti senza eval prima/dopo»). **Baseline misurata il 2026-12-08**: 40 casi × 3 giri, mediana **100,0%** (100 / 97,5 / 100), 1.494.705 token, `prompt_version` `cff3764af002`; il primo cambio passato dal gate è la data del prompt in italiano, mediana **100,0%** (100 / 100 / 95), 1.555.271 token, `385ca2df1542`. I 10 held-out non sono ancora stati eseguiti. Soglia predefinita 0,95.
- Report domenicale dentro il job delle 04:00 (dopo `expire_actions`, prima della retention), `learning_reports` (`_id` = settimana ISO), riga Telegram agli admin con soli numeri.
- Nessun indice nuovo: il report usa `agent_runs_created`; `learning_reports` usa `_id`.


## Fuori scope

Niente apprendimento online, auto-merge, modifica autonoma del prompt in produzione, editing dalla dashboard (resta M5 in sola lettura), multi-famiglia, use case 4. Nessuna nuova risorsa GCP: solo Firestore, il job notturno esistente e GitHub Actions per l'eval.

## Collegamenti

- Modello dati: [[architettura/modello-dati]].
- Domande che restano aperte: [[progetto/questioni-aperte]].
- Fonte del progetto: [[sources/2026-11-13-primer-md-fonte-di-verita-del-progetto-family-bot]].
