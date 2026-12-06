---
status: done
timestamp: 2026-12-07
title: M12 — Redesign della SPA e pannello di amministrazione
type: Pagina
provenance: [sources/2026-11-13-primer-md-fonte-di-verita-del-progetto-family-bot]
---
# M12 — Redesign della SPA e pannello di amministrazione

**Stato: chiusa** (`done`, 2026-12-07, `v0.19.0`, revisione API `family-bot-api-00062-jun`). **M12.1** (API membri), **M12.3** (SPA a sezioni) e **M12.4a/b/c** (Spesa: vista, dati, bot) sono in produzione; prova dal browser e dal telefono riuscite, SPA su Firebase Hosting. Registrata il 2026-12-05 dopo M11.3. L'apprendimento scala a **M13**, i chores a **M14** ([[progetto/roadmap]]).

## Obiettivo

Ridisegnare la SPA con una **navigazione per sezioni** e un'unica area **Configurazione** per le configurazioni statiche che prima erano sparse o gestite solo da CLI. Il pannello non è un posto per tutto: dentro ci stanno solo i dati che vivono nel DB, con le regole di autorizzazione già esistenti.

## Decisioni

- **Navigazione a sezioni**: Panoramica, Scadenze, Menù, Configurazione, Attività (solo admin). Scelta dal frammento dell'URL (`#/...`), niente router: un `hashchange` cambia sezione e carica solo i dati che servono.
- **Configurazione**:
  - **Preferenze di famiglia**: visibili e modificabili da tutti i membri attivi, come M11.2; API `PATCH /api/v1/preferences` già esistente. Si spostano dalla vista menu a Configurazione.
  - **Membri**: solo `admin`. Campi modificabili: ruolo, Telegram user id, timezone, stato, preferenze di notifica (`reminders`, `daily_digest`). Aggiunta con email e, se serve, Telegram id e ruolo. Disabilitazione invece di cancellazione. L'email è l'identità: non si modifica.
  - **Notifiche**: i due toggle stanno nella scheda Membri, solo admin. Un membro non modifica le proprie notifiche in M12.
- **Log**: il **log agente** vive nella sezione **Attività**, solo admin; i **promemoria inviati** restano nella sezione **Scadenze**, visibili a tutti.
- **Scritture**: `POST /api/v1/admin/members` (aggiunta), `PATCH /api/v1/admin/members/{id}` (modifica), `PATCH /api/v1/preferences` (tutti i membri attivi). `expected_version`, audit `Source.WEB`, `409` su versione, `403` per i non-admin, CORS esteso a `POST`.
- **Ultimo admin attivo**: non si può disabilitare o declassare; guardia server-side (422) e blocco nella UI. Niente transazione: il caso di due declassamenti simultanei è remoto e resta documentato.
- **Notifiche efficaci**: il worker rilegge il membro e salta se disabilitato, con `reminders` spento o con chat cambiata. Un toggle vale anche per i promemoria già accodati.
- **Solo DB**: niente nuova collezione `settings`. Env, segreti, project ID, calendario condiviso, orari Scheduler e Cloud Tasks restano configurazione di deploy.
- **Nessun segreto** in `VITE_*`; auth con ID token Firebase; autorizzazione server-side.

## Contratto API (implementato in M12.1)

| Metodo | Path | Accesso | Corpo | Risposta |
|---|---|---|---|---|
| GET | `/api/v1/members` | membro attivo | — | `list[MemberDTO]` (per i nomi) |
| GET | `/api/v1/admin/members` | admin | — | `list[MemberDTO]` completo per il pannello |
| POST | `/api/v1/admin/members` | admin | email, telegram id?, role?, timezone?, reminders?, daily_digest? | `MemberDTO` (201) |
| PATCH | `/api/v1/admin/members/{id}` | admin | `expected_version` + campi | `MemberDTO` |
| PATCH | `/api/v1/preferences` | membro attivo | `expected_version`, allergies, avoid, notes | `FamilyPreferencesDTO` |

Il `GET /admin/members` separato evita di far dipendere il pannello dalla route di lettura condivisa; la route pubblica `/members` resta per i nomi delle scadenze. Il `PATCH` accetta solo i campi presenti: `telegram_user_id: null` scollega, un `null` sugli altri campi è 422; l'email non è nel body.

## Implementazione

- `app/services/commands/create_member.py`, `update_member.py`: creazione e modifica con audit `member.created`/`member.updated`; guardia dell'ultimo admin; concurrency ottimistica.
- `app/interfaces/api/routes/dashboard.py`: le tre route admin; `app/interfaces/api/errors.py`: `Duplicate` → 409 leggibile, `MemberRuleError` → 422; CORS `POST`.
- `app/repositories/mongo/members.py` e `memory/members.py`: email e Telegram unici, `Duplicate` al posto del `DuplicateKeyError` grezzo; contract test aggiornati.
- `app/services/commands/send_reminder.py`: ricontrollo del membro prima dell'invio.
- SPA: `sections.ts` (hash e visibilità per ruolo), `settings.ts` (preferenze e membri), `menu.ts` senza preferenze, `views.ts` a sezioni, `main.ts` con cache per sezione e degradazione se `/admin/members` risponde 404/405. Test vitest aggiornati.

## Prototipo (M12.2)

Ramo **`prototype/m12-nav`** (commit `28a53fb`), fuori da `main`: `dashboard/prototype.html` più `src/prototype.ts`, con dati finti e le stesse forme delle API, nessuna chiamata di rete. Tre varianti della dashboard, commutabili da `?variant=A|B|C` e `?role=admin|member`:

- **A**: barra in alto, la SPA attuale;
- **B**: rail laterale, Configurazione a schede (Preferenze / Membri);
- **C**: board a colonne con la Configurazione in un pannello.

La barra in basso esiste solo nella pagina di prototipo. Si apre con `cd dashboard && npm run dev` e `http://localhost:5173/prototype.html?variant=A` (in questa macchina il server è su `http://127.0.0.1:5180/prototype.html?variant=A`). Domanda del prototipo: quale struttura regge meglio su telefono e desktop, e dove deve stare la Configurazione?

**Verdetto:** vince **A** (barra in alto); B (rail) e C (board) restano sul ramo e non entrano in `main`. La **Spesa** diventa una sezione top-level, non una scheda del Menù.

## M12.4 — Spesa

Nuova sezione **Spesa** in alto, dopo Menù, per tutti i membri attivi. La spesa ha **due sorgenti**:

- **dal menù**: resta una **proiezione** degli ingredienti del piano **confermato**; nessuna copia, nessuna riconciliazione. Una bozza non popola la lista.
- **di casa**: aggiunte esplicite (`shopping_items`: nome, chiave normalizzata, `source: manual|telegram`, autore, soft delete) e **spunte** (`shopping_checks` per settimana e chiave, idempotenti). Mai scritte dal modello.

La vista è il merge delle due, dedupe per chiave; se una cosa è sia nel menù sia aggiunta, una sola riga. API previste: `GET /api/v1/shopping?week=`, `POST /api/v1/shopping` (aggiunta, dedupe), `POST /api/v1/shopping/checks` (spunta/despunta), `DELETE /api/v1/shopping/{id}`. Audit `WEB`/`TELEGRAM`, `409`/`422`.

Fette:

- **M12.4a** (fatto, `2fab0b0`): sezione in **sola lettura** derivata da `/menu`; settimana, piatto che richiede l'ingrediente, scheda «Spesa del menù» nel Menù, nessuna nuova API.
- **M12.4b** (fatto, `79d747f`/`24b5eab`): `shopping_items` (nome, chiave normalizzata, sorgente manual/telegram, soft delete) e `shopping_checks` (scope settimana o `home`, idempotenti). API `GET /shopping?week=`, `POST /shopping` (dedupe), `POST /shopping/checks`, `DELETE /shopping/{id}`; merge nel servizio, prime righe con il piatto, audit, contract test. La SPA aggiunge, spunta, toglie e copia la lista; se `/shopping` manca torna alla proiezione del menù.
- **M12.4c** (fatto, `1350cd2`): bot `list_shopping_list` (lista unita, senza comprati, tetto 20), `add_shopping_item` (proposta con conferma, `Source.TELEGRAM`), `check_shopping_item` (spunta/despunta, risolve il nome, niente invenzioni). Esecuzione con `ShoppingActionExecutors`; la regola dell'elenco lungo ora include la spesa. Test sul motore e sugli executor.

## Criteri di accettazione

- Un admin modifica ruolo, Telegram id, timezone, stato e notifiche di un membro da un'unica area; l'ultimo admin attivo non può essere rimosso.
- Un admin aggiunge un membro e lo disabilita; un'email o un Telegram id duplicato è rifiutato con un messaggio chiaro.
- Qualsiasi membro attivo modifica le preferenze di famiglia da Configurazione; un non-admin riceve 403 sulle route admin e non vede i controlli.
- Ogni scrittura ha audit `WEB` e `expected_version`; una modifica concorrente dà 409.
- La navigazione è per sezioni e tutte le configurazioni statiche del DB stanno in Configurazione; niente segreti, env o risorse GCP nella SPA.
- Test API, test SPA e prova dal browser; `v0.19.0`.

## Aperti

- Se un membro possa modificare le proprie notifiche, oltre all'admin: oggi è admin-only.
- Se aggiungere un invito/onboarding per il nuovo membro o lasciare l'accesso con Google + Telegram id inserito dall'admin.
- Se ridurre il `MemberDTO` pubblico (oggi espone Telegram id e notification_prefs) o lasciarlo com'è per non rompere la SPA vecchia.
- Spesa: resta la prova dal browser (dashboard e bot) e il giro dal telefono; la struttura delle sezioni è decisa (A + Spesa).

## Riferimenti

- [[progetto/roadmap]], [[progetto/m11-backoffice]], [[progetto/m13-apprendimento-dall-uso]], [[architettura/sicurezza]]
- `{{repo:family-bot}}/primer.md` §10 e §11, `{{repo:family-bot}}/docs/dashboard.md`.
