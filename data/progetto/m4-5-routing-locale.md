---
type: Pagina
provenance: [sources/2026-11-13-primer-md-fonte-di-verita-del-progetto-family-bot]
status: done
timestamp: 2026-11-22
title: M4.5 — Routing locale
---
# M4.5 — Routing locale

Milestone inserita dopo M4 per scegliere **quale workflow** avviare prima di un LLM, con un classificatore locale (Laya). Criteri in [[progetto/roadmap]]; il lavoro precedente è in [[progetto/m4-google-calendar]]. Rilascio `v0.5.0` (M5 diventa `v0.6.0`: la minor segue l'ordine delle milestone).

## Obiettivo

Ridurre le chiamate all'LLM a pagamento instradando le richieste note su percorsi locali, senza keyword o regex: decide un modello addestrato sul dominio della famiglia. In questa fase il routing è **shadow**: la previsione viene registrata, la risposta resta dell'LLM.

## Decisioni

| Tema | Scelta |
|---|---|
| Classificatore | Laya (421M, Apache-2.0), checkpoint `multilingual`, esposto via MCP dall'homelab |
| Trigger | **nessun trigger lessicale**: la variabilità del linguaggio lo rende fragile; eventuali scorciatoie esplicite saranno UX, non NLU |
| Tassonomia | cinque workflow stabili: `query`, `task_write`, `event_write`, `ingest`, `chat` |
| Shadow | classificazione in parallelo all'agente, timeout 1 s, nessuna eccezione sul percorso utente |
| Etichette | argento, dai tool chiamati dall'LLM; i turni senza tool non sono etichettati |
| Deploy | MCP adesso; REST `/v1/systemone` quando l'homelab lo pubblica, per il routing attivo |
| Fine-tuning | `laya-train` su JSONL, notebook ufficiale su Kaggle 2×T4 |

## Architettura

- Porta `IntentClassifier`; adapter `LayaClassifier` sopra un client MCP generico (`app/integrations/mcp.py`), riusabile per altri use case (per esempio un estrattore di documenti).
- `agent_runs` porta `route`, `route_confidence`, `route_model`, `llm_used`.
- Export del dataset con `python -m app.cli.routing_export`; valutazione con `python -m app.cli.routing_eval`.
- Verificato da Cloud Run con un job one-off (`v0.5.0`): chiamata MCP riuscita, 308 ms, previsione `task_write` per «che task ho oggi?». Il primo tentativo ha rivelato un newline finale nel secret: un header HTTP illegale. Corretto in `v0.5.1`, timeout portato a 1,5 s.
- Privacy: il testo esce verso l'homelab (UE, operatore), senza media; eccezione consapevole documentata in [[architettura/sicurezza]].

## Baseline zero-shot (2026-11-21)

Set congelato di 60 frasi, almeno 5 per workflow (`tests/fixtures/routing_seed.jsonl`):

| Metrica | Valore |
|---|---|
| Accuratezza | 41/60 = **68,3%** |
| Confidence media | 0,722 |
| Senza risposta | 0 |
| Latenza MCP | ~0,6 s per chiamata |

Errori concentrati su `task_write` (confuso con `chat`, `ingest`, `event_write`) e `ingest`. Zero-shot non basta e alcuni errori hanno confidence alta: per questo lo shadow non decide nulla.

Prime tre frasi reali (2026-11-21): `chat` 0,99 per un task, `task_write` 0,64 per una query, `ingest` 0,65 per un task — 0/3 corrette, `llm_used=true`. Il dato è raccolto con l'etichetta giusta dai tool: è materiale di training, non un guasto.

## Fasi

| Fase | Contenuto | Stato |
|---|---|---|
| M4.5a — `v0.5.0` | MCP, client, shadow, telemetria, set congelato, export | fatto e deployato il 2026-11-21 |
| M4.5b — `v0.5.1` | dataset ≥ 1.000 esempi, fine-tune, eval, canary delle sole `query` | da iniziare |
| M4.5c | routing dei media (documenti, immagini, vocali) insieme a M6–M8 | futuro |

## Gate prima del canary

- accuratezza ≥ **95%** sul set congelato e su un held-out scritto a mano;
- **zero** scritture instradate senza LLM;
- nessuna regressione sulle frasi reali di M2 e M4;
- fallback e rollback provati con Laya spento.

## Esito

- **Chiusa il 2026-11-22 per decisione dell'operatore**, non con il gate: la fase M4.5a è deployata (`v0.5.0`, shadow via MCP) e la baseline zero-shot è 68,3%, ma M4.5b (dataset ≥ 1.000 esempi, fine-tune, eval, canary) non è stata eseguita.
- Il **gate prima del canary non è stato misurato**: nessun canary è stato eseguito, quindi accuratezza ≥ 95%, zero scritture instradate senza LLM e prova di fallback/rollback restano un debito, non un criterio raggiunto.
- In produzione non cambia niente: Laya classifica ogni messaggio e la previsione resta registrata su `agent_runs`, mentre la risposta arriva ancora dall'LLM e le scritture passano dall'LLM con conferma.

## Handoff

- **M4.5 chiusa il 2026-11-22** con la fase shadow attiva; non blocca [[progetto/m5-dashboard]].
- Cosa ha lasciato al progetto: client MCP verso l'endpoint Laya, telemetria della previsione, set congelato e export del dataset.
- Cosa resta aperto e dove: fine-tuning, eval e canary della fase M4.5b, con il dataset da portare a ≥ 1.000 esempi; lo stato operativo del debito è in `{{repo:family-bot}}/AGENTS.md`.
- La fase M4.5b confluisce in [[progetto/m13-apprendimento-dall-uso]] (M13.3): l'anello fornisce export periodico, qualità del dataset e canary.

## Decisioni per M4.5b (2026-12-08)

Il lavoro su Laya resta dentro [[progetto/m13-apprendimento-dall-uso]] (M13.3), dopo i fatti appresi (M13.2). Obiettivi: **migliore formulazione delle domande** (nessun training) e **dataset per il fine-tuning**. L'ordine non è libero: le domande finiscono in ogni riga del dataset, quindi si congelano prima di addestrare.

1. **Domande come dato**: `routing_eval --questions file.json` e `QUESTIONS_VERSION`; la variante vincente si sceglie su **precisione di `query`** (una falsa `query` su una scrittura è il danno vero), accuratezza per workflow, matrice di confusione, 3 giri. Set: 60 frasi congelate + 100 dev / 50 held-out reali, etichettati a mano e fuori da git.
2. **Dataset a 5 classi**: oggi `workflow_from_steps` ne copre 3. `ingest` si etichetta da `input_kind` (`link`/`image`/`document`) con precedenza sui tool; `chat` = `answered` senza tool **più revisione** a campione; turni multi-intento scartati; run `corrected` esclusi (il tool scelto era sbagliato).
3. **Persistenza**: `routing_samples` in Firestore (testo, etichetta, `questions_version`, run di origine), oltre i 90 giorni di `agent_runs`.
4. **Kaggle solo sanitizzato**: nomi, luoghi, contatti e URL sostituiti con valori finti plausibili e deterministici; `--verify` come gate; revisione a campione; il grezzo resta in Firestore. Dettagli in [[architettura/sicurezza]].
5. **Canary**: il percorso attivo non esiste (`llm_used` è sempre `true`); M13.3 misura il gate offline e mette per iscritto il rinvio del canary delle sole `query`, che avrà un incremento suo.

## Collegamenti

Regole dell'agente in [[architettura/agente]]; dipendenza homelab e secret in [[infrastruttura/inventario]]; fonti in [[sources/2026-11-13-primer-md-fonte-di-verita-del-progetto-family-bot]].
