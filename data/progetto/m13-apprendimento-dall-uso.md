---
title: "M13 — Apprendimento dall'uso"
type: Pagina
provenance: [sources/2026-11-13-primer-md-fonte-di-verita-del-progetto-family-bot]
status: in-progress
timestamp: 2026-12-05
---
# M13 — Apprendimento dall'uso

Milestone registrata il 2026-11-28, **dopo M9, M10, M11 e M12 (redesign della SPA e pannello admin)**: quando ci sono monitoraggio, memoria breve e configurazione centralizzata, l'anello di apprendimento può appoggiarsi a loro. Non si apre prima: una milestone alla volta ([[progetto/roadmap]]). Chores e carico restano **M14**.

**Stato: in corso.** M13.1 (misura) è implementata in `v0.20.0`: etichette derivate su `agent_runs`, correzioni collegate, set golden (40 + 10 held-out) con `agent_eval`, report settimanale in `learning_reports` e etichetta nel log agente. Restano M13.2 (fatti) e M13.3 (anello e router).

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

### M13.2 — Fatti appresi — `v0.21.0`

- Collection `learned_facts` (nome provvisorio, si fissa qui): `_id`, `scope` (`member`/`family`), `key`, `value`, `text`, `provenance` (run id + data), `support_count`, `status` (`proposed`/`active`/`retired`), `last_confirmed_at`, `version`. **Non** è `family_preferences`, che è il cibo di M8.2.
- Estrazione **solo da scritture confermate**, mai da link/foto/testo non fidato: una serie con `rrule` confermata è un fatto; lo stesso orario ripetuto su più eventi confermati è un candidato con `support_count`.
- Approvazione dell'admin **con bottoni in Telegram** (stessa logica conferma-prima-di-scrivere, TTL 7 giorni): `/api/v1` resta in sola lettura.
- Iniezione nel system prompt: blocco delimitato «Fatti verificati», max 12 fatti / 600 caratteri, solo `active`, trattati come dati e non come istruzioni.
- Dashboard: vista **admin-only** in sola lettura, con provenienza e stato.

**Criteri**: precisione ≥90% su 30 proposte verificate a mano; **0** fatti originati da contenuto non fidato; approvazione possibile solo all'admin; dopo 2 settimane, correzioni su richieste ricorrenti e token per turno in calo rispetto alla baseline M13.1.

### M13.3 — Candidati e promozione — `v0.22.0`

- Procedura `docs/learning-loop.md` + runbook: dal report ai candidati (prompt, esempi few-shot, test mancante), in una **PR** con il diff e il numero dell'eval prima/dopo. La generazione dei candidati è un lavoro d'agente guidato dall'operatore; il merge resta umano.
- Banca esempi few-shot versionata, scelta per workflow, con test di non contaminazione rispetto al golden.
- Router (chiude il debito di [[progetto/m4-5-routing-locale]]): export automatico periodico, report di qualità del dataset, fine-tune a ≥1.000 esempi, canary delle sole `query` al gate 95%. Resta la leva che riduce il debito del provider.

**Criteri**: almeno 3 modifiche passate dal gate e rilasciate; nessuna regressione sul golden per 3 rilasci consecutivi; il gate del router o misurato o dichiarato esplicitamente rinviato.

## Decisioni da prendere prima di M13.1

1. **PII nel golden set**: la proposta è riscrivere i casi (nomi e date fittizi) e tenere i run grezzi in Firestore; i contenuti reali non vanno in git.
2. **Canale di approvazione dei fatti appresi**: Telegram con bottoni (coerente con il §9 e con il divieto di scrittura web). L'alternativa — route admin di scrittura — cambia il §10.
3. **Scope**: un campo con `member` e `family` (consigliato), non due collection.
4. **Retention**: `agent_runs` resta a 90 giorni; i fatti non hanno retention ma passano a `retired` quando contraddetti.

## Fuori scope

Niente apprendimento online, auto-merge, modifica autonoma del prompt in produzione, editing dalla dashboard (resta M5 in sola lettura), multi-famiglia, use case 4. Nessuna nuova risorsa GCP: solo Firestore, il job notturno esistente e GitHub Actions per l'eval.

## Collegamenti

- Modello dati: [[architettura/modello-dati]].
- Domande che restano aperte: [[progetto/questioni-aperte]].
- Fonte del progetto: [[sources/2026-11-13-primer-md-fonte-di-verita-del-progetto-family-bot]].
