---
provenance: [sources/2026-11-13-primer-md-fonte-di-verita-del-progetto-family-bot]
status: active
timestamp: 2026-11-29
title: M9 — Osservabilità e operatività
type: Pagina
---
# M9 — Osservabilità e operatività

## Obiettivo

Un errore del worker — come il 401 dell'audience che ha bloccato il primo documento di M8.1 — deve essere visibile in **una traccia** che parte dalla richiesta, e generare un **alert** con una procedura. M9 arriva prima di memoria e backoffice perché tutto ciò che segue deve nascere con tracce e alert già pronti ([[progetto/roadmap]]).

## M9.1 — Tracciamento end-to-end (`v0.15.0`)

- OpenTelemetry SDK + `opentelemetry-exporter-gcp-trace`; strumentazione FastAPI e httpx; risorsa con servizio, versione e ambiente; sampling 100% (volume familiare).
- Log JSON con `logging.googleapis.com/trace` e `spanId`: Cloud Logging correla le righe alla traccia.
- **Cloud Tasks**: il task porta il `traceparent` negli header; il worker continua la stessa traccia. Fallback: trace id nel payload con parent remoto.
- `agent_runs.trace_id` (nullable) per aprire la traccia dal log agente.
- IAM `roles/cloudtrace.agent` ai due service account; Cloud Trace è già abilitata.
- Verifica: una richiesta di documento in staging produce una sola traccia con webhook, task e worker; i log dei due servizi hanno lo stesso trace id.

## M9.2 — Alert, dashboard, uptime, runbook (`v0.16.0`)

- `docs/runbook.md`: bot muto, worker 401/403, documenti fermi in coda, promemoria non arrivati, errori Google API/quota, rollback API e SPA, come si legge una traccia.
- Dashboard e policy **JSON versionate** in `deploy/monitoring/`, applicate con `gcloud` e registrate in inventario; canale **email**.
- Alert preferibilmente **log-based**: 5xx API, **401/403 sugli endpoint interni** (avrebbe preso l'incidente di M8.1), errori worker, tentativi Cloud Tasks; uptime `/livez` e `/readyz` (metriche Uptime esenti); budget già esistente.
- **Rumore e segnale (2026-12-13)**: la policy `API 5xx` esclude `/readyz` e `/livez`, che restano coperti dagli uptime: un check isolato che fallisce (istanza in spegnimento, connessione Firestore resettata) non è un guasto. Un `504` su `/telegram/webhook` invece è il taglio dei 60 s di Cloud Run su un turno lento: il runbook lo distingue dal 5xx applicativo, e il turno ha un budget (`AGENT_TURN_TIMEOUT_SECONDS`, 50 s) con il planner a 35 s e `max_retries=0`.
- Prova controllata: un documento con oggetto mancante accodato dal client locale deve produrre traccia + email; poi si ripulisce.
- SLO di partenza: disponibilità 99,5%, successo worker 99%, promemoria entro 5 minuti.

## Free tier (verificato il 2026-11-29)

| Voce | Free tier | Nostro uso |
|---|---|---|
| Cloud Trace span custom | 2,5M span/mese per billing account; $0,20/M dopo | migliaia/mese |
| Trace auto Cloud Run | non a pagamento | — |
| Cloud Monitoring metriche GCP | gratuite fino a 1 punto/min | Cloud Run/Tasks |
| Metriche custom/OTLP | 150 MiB/mese per account | nessuna |
| Uptime check | 1M esecuzioni/mese/progetto; $0,30/1.000 dopo | ~130k/mese |
| Cloud Logging | 50 GiB/mese/progetto, 30 giorni | pochi MB |
| Email | gratuita | 1 canale |
| Alerting | gratis ora; dal 1/9/2027 $0,35/mese per metric reference | log-based + uptime |

Decisione: alert log-based e uptime per restare a costo zero anche dopo settembre 2027; niente SMS, niente metriche custom.

## Decisioni

- M9 in **due sotto-milestone**: tracciamento prima, alert/runbook dopo.
- **Backup rimandato**: Firestore Enterprise supporta backup pianificati e ripristino su un nuovo database (TTL esclusi), ma resta una domanda aperta.
- **Niente Terraform in M9**: JSON + `gcloud`, documentato.
- Il backoffice è **M11.1/M11.2**, prima dell'apprendimento M12; chores è **M13**, in fondo.

## Fuori

- Backup/restore, Terraform, M11 backoffice, M12 apprendimento, M13 chores.

## Stato

- **M9.1 `done`** (2026-11-29, `v0.15.0`): tracce OTel verso Cloud Trace, log correlati, `traceparent` nei task, `agent_runs.trace_id` e link «Traccia»; prova dal telefono riuscita.
- **M9.2 `done`** (2026-11-30, `v0.16.0`): canale email, uptime `/livez` e `/readyz`, sei policy log-based, dashboard `Family Bot` e `docs/runbook.md`; l'email della prova controllata (403 su `/internal/documents`) è arrivata. La prima versione delle policy uptime era invertita (`COMPARISON_LT 1` su `REDUCE_COUNT_FALSE`) e ha aperto due incidenti con i check verdi, poi chiusi; ora usa `COMPARISON_GT 0`.

## Riferimenti

- Roadmap: [[progetto/roadmap]].
- Domande aperte: [[progetto/questioni-aperte]].
- Risorse GCP: [[infrastruttura/inventario]].
