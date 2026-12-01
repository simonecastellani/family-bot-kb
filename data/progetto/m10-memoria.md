---
provenance: [sources/2026-11-13-primer-md-fonte-di-verita-del-progetto-family-bot]
status: done
timestamp: 2026-12-01
title: M10 — Memoria della conversazione
type: Pagina
---
# M10 — Memoria della conversazione

## Obiettivo

Il bot deve poter fare una **domanda breve** e capire la risposta al turno dopo, senza diventare uno storico permanente: finestra corta, costo misurato, nessuna storia durevole dei dati famigliari. Criterio in [[progetto/roadmap]].

## Decisioni

- **La memoria è una proiezione di `agent_runs`**, non una collection nuova: input della famiglia, risposta (`outcome`), stato delle proposte e token sono già lì. Si aggiunge solo la query `list_recent_for_chat` e l'indice `agent_runs(chat_id, created_at desc)` (lo stesso che serve a M11 per `correction_of`).
- **Iniezione nativa**: i turni diventano `ModelRequest`/`ModelResponse` passati a `Agent.run(message_history=...)` di PydanticAI. Il port `AgentEngine` resta neutro: porta `ConversationTurnDTO`, il mapping vive solo nell'adapter.
- **Finestra e tetti**: 30 minuti, 8 messaggi (domanda + risposta), 1500 caratteri. Configurabili con `AGENT_MEMORY_*`; `AGENT_MEMORY_ENABLED=false` spegne tutto.
- **Domanda di chiarimento**: una sola, breve, ammessa quando c'è memoria. Se la finestra è vuota resta la regola di riscrivere la richiesta completa; con una proposta già aperta non si fanno domande (la risposta è il tap).
- **La memoria non è una fonte di dati**: per scadenze, eventi e menù il modello rilegge con i tool. Le note tra parentesi quadre sull'esito di una proposta sono annotazioni del sistema, non parole del bot.
- **Cartographer non è la memoria della conversazione**: è una KB git, condivisa e non per chat; i testi famigliari finirebbero in commit. La KB resta memoria di ingegneria. I fatti durevoli sono [[progetto/m11-apprendimento-dall-uso]].
- **Nessun nuovo dato esce**: si rimanda al modello testo già inviato in un turno precedente della stessa chat; niente media né contenuto non fidato (`input_text` non li contiene).

## Implementazione

- `GetConversationMemoryService` (`services/queries/get_conversation_memory.py`): finestra, tetti, esclusione del run corrente, isolamento per chat, nomi dei membri, annotazione dell'esito delle proposte.
- `AgentTurnService` legge la memoria dopo `start_run` (escluso il run corrente) e la passa in `AgentRequest.history`; se la query fallisce il turno prosegue senza memoria.
- `PydanticAIAgentEngine` costruisce la history e la passa al primo giro; il retry correttivo riusa `result.all_messages()`, che include già la history.
- `agent_runs.memory_messages` registra quanti messaggi sono entrati nel turno: è l'attribuzione del costo, visibile nel log agente della dashboard insieme ai token di input.
- Migrazione indice `2026-11-30-m10-agent-memory`.

## Verifica

- Unit: finestra, tetti, chat diversa, run fallito, run corrente escluso, annotazione, nomi, troncamento.
- Integrazione: un secondo turno riceve la domanda del primo; il retry correttivo conserva la history.
- Contract: query per chat e indice su MongoDB reale.
- **Prova dal telefono riuscita il 2026-12-01**: il bot mantiene il filo degli ultimi messaggi. Il costo è attribuito per run in `agent_runs.memory_messages` e visibile nel log agente insieme ai token di input.

## Aperto

- Dopo qualche settimana d'uso, leggere dal log agente la distribuzione di `memory_messages` e dei token e decidere se 30 minuti / 8 messaggi sono la finestra giusta.
- Se la qualità delle domande di chiarimento è bassa, stringere il prompt prima di allargare la finestra.
