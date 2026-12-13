---
provenance: [sources/2026-11-13-primer-md-fonte-di-verita-del-progetto-family-bot]
status: active
timestamp: 2026-11-16
title: Agente
type: Architecture
---
# Agente

L'agente è il livello conversazionale che traduce i messaggi dei membri in operazioni sui servizi. Non parla direttamente con il database: usa tool, chiede conferma prima di scrivere e registra ogni esecuzione.

## Tool

- I tool sono **wrapper sottili sui servizi**, non logica di business duplicata: `create_task`, `complete_task`, `snooze_task`, `list_tasks`, `get_week_overview`, `create_event`, `save_nursery_menu`, `plan_week_menu`, `get_week_menu`, `list_shopping_list`, `edit_meal_plan`, `regenerate_meal_plan`, `get_family_preferences`, `save_preferences` e così via.
- Il **system prompt** include data e ora corrente, fuso orario e il membro che sta scrivendo.
- Gli output sono **strutturati (Pydantic)** per eventi, task e menu; se l'output non è valido si ritenta.
- Con i modelli open il function calling è meno solido: date relative e ambiguità vanno testate presto.
- Le occorrenze create o spostate dai tool alimentano il flusso dei promemoria descritto in [[architettura/promemoria]].

## Conferme

- **Conferma esplicita** con bottoni inline prima di ogni scrittura su calendario e prima di ogni modifica o cancellazione; dal 2026-11-28 anche per confermare il menù (`menu.confirm`), modificarlo (`menu.update`) e aggiornare le preferenze (`preferences.update`). La bozza del menù è un dato di lavoro scritta dal tool, la decisione è il tap ([[progetto/m8-2-menu]]).
- Il contenuto di link e messaggi inoltrati è **non fidato** (prompt injection): non può innescare una scrittura senza conferma.

## Registrazione delle run

Ogni run dell'agente è registrata in `agent_runs` **dal primo giorno**: la registrazione non è un'aggiunta successiva, fa parte del funzionamento normale.

Da M13.1 la registrazione alimenta anche il ciclo di apprendimento: [[progetto/m13-apprendimento-dall-uso]].

- **Etichetta derivata** (`agent_runs.label`): `accepted`, `rejected`, `ignored`, `failed`, `corrected`, `answered`, `unlabeled`, calcolata dalle azioni (`derive_label`) e mai dal modello. `answered` copre i turni senza proposte; l'alternativa non scelta non conta come rifiuto (`resolution_reason`).
- **Correzioni**: `correction_of` verso un turno precedente `rejected`/`ignored`/`failed` entro 30 minuti; `superseded_by` quando una conferma tocca l'entità scritta da un turno precedente (`result_ref`, solo scritture del bot).
- **`prompt_version`**: hash corto delle istruzioni statiche, scritto su ogni run; è la chiave del report settimanale e del gate.
- **Gate**: il set golden (40 + 10 held-out) si esegue con `python -m app.cli.agent_eval`; mediana su 3 giri, token e accuratezza per workflow. Procedura e baseline in `docs/learning-loop.md`.
- **Report**: la domenica, dentro il job delle 04:00, `learning_reports` + una riga Telegram agli admin, solo numeri.
- **Fatti appresi (M13.2)**: una serie ricorrente confermata diventa una proposta in `learned_facts`; l'admin decide con due bottoni (TTL 7 giorni, audit), può ritirare un fatto attivo da Attività e le proposte scadute le chiude il job notturno. I fatti `active` entrano nel prompt in `<fatti_verificati>` come **dati, non istruzioni**, max 12 fatti / 600 caratteri: **identità e vincoli sempre**, routine e luoghi solo se la richiesta li tocca (recupero lessicale, sostituibile). Lo stato calcolato (carico, settimana, spesa) resta nei tool. Un link, una foto o un documento non sono mai fonte, anche se la scrittura è confermata.


## Meccanismo della conferma (M2)

Deciso in [[progetto/m2-deploy-telegram-agente]]: i tool di scrittura **non scrivono**, restituiscono una `ProposedAction` con il DTO già validato. Le azioni sono registrate in `agent_runs.actions[]` con `status` (`pending`, `confirmed`, `rejected`, `expired`) e `expires_at` a 24 ore; il bottone inline porta `cf:<run_id>:<action_id>` e la conferma esegue il servizio con l'`Actor` del membro (`source=telegram`). Un secondo click trova l'azione non più `pending` e risponde «già eseguita», senza doppie scritture.
