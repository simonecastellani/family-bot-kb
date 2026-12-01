---
provenance: [sources/2026-11-13-primer-md-fonte-di-verita-del-progetto-family-bot]
status: active
timestamp: 2026-12-02
title: M11 — Backoffice del menù e delle preferenze
type: Pagina
---
# M11 — Backoffice del menù e delle preferenze

**Stato: aperta, non avviata.** Registrata il 2026-12-02 scambiandola con l'apprendimento (ora [[progetto/m12-apprendimento-dall-uso]]): la modifica dal web non dipende dall'anello di apprendimento, e M12 parte poi con più dati d'uso. Una milestone alla volta ([[progetto/roadmap]]).

## Obiettivo

Portare nella dashboard due sezioni che **modificano** dati già programmati — menù e preferenze — cambiando in modo esplicito la regola «dashboard in sola lettura». Il criterio di accettazione è nella roadmap.

## Decisione

- Qualsiasi membro **attivo** può scrivere, come in chat; nessun ruolo nuovo. L'admin resta richiesto solo per il log agente.
- Route di scrittura autenticate con lo stesso ID token Firebase in `Authorization: Bearer`; niente cookie e niente sessione, quindi niente CSRF.
- CORS con allowlist `DASHBOARD_ORIGINS` e metodi espliciti `GET`, `PATCH` (più `OPTIONS`); nessuna credenziale.
- Ogni scrittura produce `audit_events` con `Actor.source = WEB`.
- Concorrenza ottimistica: la UI manda `expected_version`; `409` significa che il dato è cambiato e si ricarica.
- DOM con `textContent`, CSP invariata, nessun segreto in `VITE_*`.

## M11.1 — Menù (`v0.18.0`)

Perimetro: solo un piano **confermato**; una bozza resta in sola lettura finché il bot non la conferma. Modifiche: scambia, togli (avanzi/fuori), metti (piatto e ingredienti). **Niente «rigenera» dal web**: è una chiamata LLM lenta e produce una nuova bozza da confermare, con un flusso suo.

Contratto:

- `PATCH /api/v1/menu/{plan_id}` con `{expected_version, changes[]}` → `MealPlanDTO` aggiornato, spesa ricalcolata dal servizio.
- Riuso di `UpdateMealPlanService`: allergie, piano confermato, spesa e versione sono già lì.
- Errori: 401 token assente o non valido, 403 membro non registrato o disabilitato, 409 versione, 422 regola (per esempio un'allergia), 404 piano.
- `GET /api/v1/menu` espone già `plan.id`, `plan.version` e `plan.status`; si aggiunge un campo additivo `editable: true`, così una SPA nuova contro un'API vecchia (o un rollback) resta in sola lettura.
- UI: modifica per sera, conflitto di versione con invito a ricaricare, errore leggibile, niente auto-refresh.

## M11.2 — Preferenze (`v0.19.0`)

`PATCH /api/v1/preferences` con `{expected_version, allergies, avoid, notes}`, riusando `UpdatePreferencesService`; stesso modello di errori, audit e concorrenza. Rilascio separato.

## Deploy

La SPA si pubblica a ogni merge su main, l'API solo da tag: la UI mostra i controlli solo se `editable` è presente. Sequenza: merge e tag API, poi prova dal browser; un rollback dell'API nasconde gli strumenti.

## Test

- API: 401/403/409/422, preflight CORS con `PATCH`, audit con `Source.WEB`.
- Contract: modifica di un piano confermato e conflitto di versione.
- SPA: form, conflitto, errore, controlli nascosti senza `editable`, nessun `innerHTML`.
- Prova dal browser su un piano confermato e su una preferenza.

## Criteri di accettazione

- Un piano confermato si modifica dal web (scambia, togli, metti) e la spesa si aggiorna; una modifica concorrente dà 409 e non sovrascrive.
- Le preferenze si modificano dal web e il bot le usa al giro successivo.
- Nessuna route pubblica di scrittura fuori dal backoffice: `/api/v1` resta in sola lettura per tutto il resto.
- Audit e versione verificati; nessun segreto nella SPA.

## Aperti

- Se consentire la modifica di una **bozza** dal web (oggi no, per coerenza con [[progetto/m8-3-modifica]]).
- Se aggiungere «rigenera» in un incremento successivo, con stato di avanzamento.
- Se servire un ruolo admin per le preferenze (scelta attuale: no).

## Riferimenti

- [[progetto/roadmap]], [[progetto/m12-apprendimento-dall-uso]], [[architettura/agente]], [[infrastruttura/identita-e-runtime]]
- `{{repo:family-bot}}/docs/dashboard.md` per contratto e flusso, `{{repo:family-bot}}/primer.md` §10 per la sicurezza.
