---
provenance: [sources/2026-11-13-primer-md-fonte-di-verita-del-progetto-family-bot]
status: active
timestamp: 2026-12-05
title: M12 — Redesign della SPA e pannello di amministrazione
type: Pagina
---
# M12 — Redesign della SPA e pannello di amministrazione

**Stato: registrata, non avviata.** Va dopo M11.3 (2026-12-05). L'apprendimento scala a **M13**, i chores a **M14** ([[progetto/roadmap]]). Nasce dalla domanda aperta del primer §14 sulla riorganizzazione della dashboard.

## Obiettivo

Ridisegnare la SPA con una **navigazione per sezioni** e un'unica area **Configurazione** per le configurazioni statiche che oggi sono sparse o gestite solo da CLI. Il pannello non è un posto per tutto: dentro ci stanno solo i dati che vivono nel DB, con le regole di autorizzazione già esistenti.

## Decisioni

- **Navigazione a sezioni** (da prototipare): indicativamente Panoramica, Scadenze/Calendario, Menù, Configurazione; le etichette e l'ordine si decidono nel prototipo.
- **Configurazione**:
  - **Preferenze di famiglia**: visibili e modificabili da tutti i membri attivi, come M11.2; API `PATCH /api/v1/preferences` già esistente. Si spostano dalla vista menu a Configurazione.
  - **Membri**: solo `admin`. Campi modificabili: ruolo (`admin`/`member`), Telegram user id, timezone, stato (`active`/`disabled`), preferenze di notifica (`reminders`, `daily_digest`). Aggiunta di un membro con email e, se serve, Telegram id e ruolo. Disabilitazione invece di cancellazione. L'email è l'identità: non si modifica; per cambiarla si aggiunge un membro e si disabilita il vecchio.
  - **Notifiche**: le preferenze per membro, nella stessa scheda Membri, solo admin.
  - **Log agente** e **reminder log**: restano admin-only; la collocazione definitiva la decide il prototipo di navigazione.
- **Scritture**:
  - `POST /api/v1/admin/members` (aggiunta), `PATCH /api/v1/admin/members/{id}` (modifica), `PATCH /api/v1/preferences` (tutti i membri attivi).
  - `PATCH` con `expected_version`; audit `Source.WEB`; `409` su versione; `403` per i non-admin sulle route admin; CORS esteso a `POST`.
  - L'ultimo admin attivo non si può disabilitare o declassare: guardia server-side.
  - Email/Telegram duplicati → conflitto leggibile; timezone non valida → 422.
- **Solo DB**: niente nuova collezione `settings`. Env, segreti, project ID, calendario condiviso, orari Cloud Scheduler/Cloud Tasks restano configurazione di deploy: fuori dalla SPA.
- **Nessun segreto** in `VITE_*`; auth con ID token Firebase; autorizzazione server-side.
- **Design**: prima un prototipo di navigazione e pannello con `prototype` + `impeccable`, poi implementazione e prova dal browser.

## Contratto API (proposta)

| Metodo | Path | Accesso | Corpo | Risposta |
|---|---|---|---|---|
| GET | `/api/v1/me` | membro attivo | — | `MemberDTO` con `role` |
| GET | `/api/v1/members` | membro attivo | — | `list[MemberDTO]` (per i nomi) |
| GET | `/api/v1/admin/members` | admin | — | `list[MemberDTO]` completo per il pannello |
| POST | `/api/v1/admin/members` | admin | email, telegram id?, role?, timezone?, notification_prefs? | `MemberDTO` |
| PATCH | `/api/v1/admin/members/{id}` | admin | `expected_version` + campi | `MemberDTO` |
| PATCH | `/api/v1/preferences` | membro attivo | `expected_version`, allergies, avoid, notes | `FamilyPreferencesDTO` |

Il `GET /admin/members` separato evita di far dipendere il pannello dalla route di lettura condivisa; la route pubblica `/members` resta per i nomi delle scadenze.

## Criteri di accettazione

- Un admin modifica ruolo, Telegram id, timezone, stato e notifiche di un membro da un'unica area; l'ultimo admin attivo non può essere rimosso.
- Un admin aggiunge un membro e lo disabilita; un'email o un Telegram id duplicato è rifiutato con un messaggio chiaro.
- Qualsiasi membro attivo modifica le preferenze di famiglia da Configurazione; un non-admin riceve 403 sulle route admin e non vede i controlli.
- Ogni scrittura ha audit `WEB` e `expected_version`; una modifica concorrente dà 409.
- La navigazione è per sezioni e tutte le configurazioni statiche del DB stanno in Configurazione; niente segreti, env o risorse GCP nella SPA.
- Test API, test SPA e prova dal browser; `v0.19.0`.

## Fuori perimetro

- Modifica di task/eventi (restano in chat), «rigenera» del menù, editing libero della SPA.
- Env, segreti, project ID, calendario condiviso, orari Scheduler/Cloud Tasks.
- Multi-famiglia/multi-tenant, Telegram Mini App, inviti via email, cancellazione definitiva dei membri.
- Apprendimento dall'uso (M13) e chores (M14).

## Aperti

- Etichette e ordine delle sezioni della nuova navigazione: si decidono col prototipo.
- Se un membro possa modificare le proprie notifiche, oltre all'admin: oggi la scelta è admin-only.
- Se aggiungere un invito/onboarding per il nuovo membro o lasciare l'accesso con Google + Telegram id inserito dall'admin.
- Se ridurre il `MemberDTO` pubblico (oggi espone Telegram id e notification_prefs) o lasciarlo com'è per non rompere la SPA vecchia.

## Riferimenti

- [[progetto/roadmap]], [[progetto/m11-backoffice]], [[progetto/m13-apprendimento-dall-uso]], [[architettura/sicurezza]]
- `{{repo:family-bot}}/primer.md` §10 e §11, `{{repo:family-bot}}/docs/dashboard.md`.
