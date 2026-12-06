---
provenance: [sources/2026-11-13-primer-md-fonte-di-verita-del-progetto-family-bot]
status: done
timestamp: 2026-12-06
title: M11 — Backoffice del menù e delle preferenze
type: Pagina
---
# M11 — Backoffice del menù e delle preferenze

**Stato: chiusa (`done`, 2026-12-06, `v0.18.0`).** Registrata il 2026-12-02 scambiandola con l'apprendimento (ora [[progetto/m13-apprendimento-dall-uso]]): la modifica dal web non dipende dall'anello di apprendimento, e M13 parte poi con più dati d'uso. Una milestone alla volta ([[progetto/roadmap]]). M11.1 e M11.2 sono **API**; la UI di modifica è **M11.3**, approvata e implementata il 2026-12-05.

Le API M11.1/M11.2 sono nel codice dal commit `9decac6` (2026-12-02): route `PATCH`, `swap`, `expected_version`, audit `WEB`, CORS, test e documentazione. La UI M11.3 è nel commit `09f4be4` (2026-12-05): vista/modifica a lista, trascinamento delle sere, form preferenze, test vitest. Le API sono rilasciate in `v0.18.0` (revisione `family-bot-api-00060-zuh`, 2026-12-05); resta la prova dal browser.

## Obiettivo

Portare nella dashboard due sezioni che **modificano** dati già programmati — menù e preferenze — cambiando in modo esplicito la regola «dashboard in sola lettura». Il criterio di accettazione è nella roadmap.

## Decisione

- Qualsiasi membro **attivo** può scrivere, come in chat; nessun ruolo nuovo. L'admin resta richiesto solo per il log agente.
- Route di scrittura autenticate con lo stesso ID token Firebase in `Authorization: Bearer`; niente cookie e niente sessione, quindi niente CSRF.
- CORS con allowlist `DASHBOARD_ORIGINS` e metodi espliciti `GET`, `PATCH` (più `OPTIONS`); nessuna credenziale.
- Ogni scrittura produce `audit_events` con `Actor.source = WEB`.
- Concorrenza ottimistica: la UI manda `expected_version`; `409` significa che il dato è cambiato e si ricarica.
- Lo scambio di due sere è un'operazione del servizio (`swap: [giornoA, giornoB]`), non due modifiche copiate dalla UI: così si scambiano anche le note.
- Una nuova allergia dal web **non** riscrive un piano già confermato e non blocca il salvataggio: la UI avvisa che vale dai menù successivi (M11.3).
- DOM con `textContent`, CSP invariata, nessun segreto in `VITE_*`.

## M11.1 — Menù (`v0.18.0`)

Perimetro: solo un piano **confermato**; una bozza resta in sola lettura finché il bot non la conferma. Modifiche: scambia, togli (avanzi/fuori), metti (piatto e ingredienti). **Niente «rigenera» dal web**: è una chiamata LLM lenta e produce una nuova bozza da confermare, con un flusso suo.

Contratto:

- `PATCH /api/v1/menu/{plan_id}` con `{expected_version, changes[]}` oppure `{expected_version, swap: [giornoA, giornoB]}` → `MealPlanDTO` aggiornato, spesa ricalcolata dal servizio. Il body **non** accetta `draft`: «rigenera» resta solo in chat.
- `changes[]` copre «togli» (`kind` avanzi/fuori) e «metti» (piatto e ingredienti); `swap` scambia le cene intere. Una modifica che cambia piatto o tipo può azzerare la nota della cena.
- Riuso di `UpdateMealPlanService`: allergie, piano confermato, spesa e versione sono già lì.
- Errori: 401 token assente o non valido, 403 membro non registrato o disabilitato, 409 versione, 422 regola (per esempio un'allergia), 404 piano.
- `GET /api/v1/menu` espone già `plan.id`, `plan.version` e `plan.status`; si aggiunge un campo additivo `editable: true`, così una SPA nuova contro un'API vecchia (o un rollback) resta in sola lettura.
- UI (M11.3): modifica per sera, conflitto di versione con invito a ricaricare, errore leggibile, niente auto-refresh.

## M11.2 — Preferenze (`v0.18.0`)

`PATCH /api/v1/preferences` con `{expected_version, allergies, avoid, notes}`, riusando `UpdatePreferencesService` (che acquisisce `expected_version` opzionale: il bot continua come oggi). Stesso modello di errori, audit e concorrenza; anche la creazione del documento controlla la versione. Rilascio separato. `GET /api/v1/menu` espone `preferences_editable: true` solo in questo rilascio.

## M11.3 — UI del backoffice (fase separata)

Le API di M11.1 e M11.2 sono il contratto; la UI arriva dopo, in una fase separata. L'operatore aggiunge le skill di prototipazione quando si arriva qui.

**Prototipo in corso (2026-12-03).** Domanda: *quale forma deve avere l'editor del menù e delle preferenze?* Tre varianti switchabili con `?variant=A|B|C` su `/prototype/menu.html` in `{{repo:family-bot}}/dashboard`: A riga per sera (editor inline), B banco di lavoro (piano + pannello), C settimana a griglia (board). Dati finti, nessuna scrittura; il verdetto torna qui e la variante scelta si implementa nella SPA.

Per rivederlo: `cd dashboard && npm run dev`, poi `http://localhost:5173/prototype/menu.html?variant=A` (o `B`, `C`). Le frecce in basso e ←/→ cambiano variante; «Simula 409» mostra lo stato di conflitto.

**Verdetto (2026-12-04):** nessuna delle tre convince, tutte troppo complicate. La direzione è una sola modalità **vista → modifica → un solo Salva** sulla lista esistente, senza board, pannello laterale o salvataggio per riga. Prototipo: `/prototype/menu-simple.html` (vista), `?mode=edit` (modifica), `?mode=edit&conflict=1` (conflitto al salvataggio). **Verdetto (2026-12-05): approvata e implementata.** Il prototipo vincitore è sul branch locale `prototype/m11.3-menu`; la produzione sta in `main` con il commit `09f4be4`. Prova dal browser riuscita il 2026-12-06; il tag `v0.18.0` è live. Lo scambio delle sere è un **trascinamento della maniglia** di una riga su un'altra (pointer events, quindi anche touch); da tastiera la maniglia si sposta con ↑/↓.

- Prototipo dell'editor del menù (per sera: tipo, piatto, ingredienti, «scambia con…») e del form delle preferenze, con le skill fornite dall'operatore.
- Implementazione nella SPA: `apiPatch`, `ApiError.detail`, tipi, vista menu, handler, stili, test vitest.
- I controlli compaiono solo se l'API risponde `editable` / `preferences_editable`; senza i flag la SPA resta in sola lettura.
- Prova dal browser: scambia, togli, metti, spesa, `409` con due schede, preferenze usate dal bot al giro successivo. La milestone si chiude solo qui.
- Nessuna nuova versione API: la SPA si pubblica a ogni merge su `main`; `v0.18.0` è la versione delle API (M11.1 e M11.2 insieme).

## Deploy

La SPA si pubblica a ogni merge su `main`, l'API solo da tag. Sequenza: API M11.1/M11.2 in un solo tag (`v0.18.0`), poi M11.3 (SPA, senza tag) e prova dal browser. I controlli compaiono solo se l'API risponde `editable` / `preferences_editable`; un rollback dell'API li nasconde e riporta la SPA in sola lettura. Le API sono additive: la SPA vecchia ignora i flag e resta in sola lettura.

## Test

- API (M11.1/M11.2): 401/403/404/409/422, preflight CORS con `PATCH`, audit con `Source.WEB`, `editable`/`preferences_editable`, allowlist delle sole route di scrittura.
- Contract: modifica di un piano confermato e conflitto di versione (già coperti dalla suite repository).
- SPA (M11.3): form, conflitto, errore, controlli nascosti senza `editable`, nessun `innerHTML`.
- Prova dal browser (M11.3) su un piano confermato e su una preferenza.

## Criteri di accettazione

- Un piano confermato si modifica dal web (scambia, togli, metti) e la spesa si aggiorna; una modifica concorrente dà 409 e non sovrascrive. La verifica dal browser è M11.3.
- Le preferenze si modificano dal web e il bot le usa al giro successivo (M11.3).
- Nessuna route pubblica di scrittura fuori dal backoffice: `/api/v1` resta in sola lettura per tutto il resto.
- Audit e versione verificati; nessun segreto nella SPA.

## Aperti

- Se consentire la modifica di una **bozza** dal web (oggi no, per coerenza con [[progetto/m8-3-modifica]]).
- Se aggiungere «rigenera» in un incremento successivo, con stato di avanzamento.
- Se servire un ruolo admin per le preferenze (scelta attuale: no).
- Quali skill di prototipazione servono per M11.3: le aggiunge l'operatore quando si arriva alla fase UI.
- **[Chiuso il 2026-12-05]** Tagliate in `v0.18.0` insieme, dopo la UI; la prova dal browser resta il criterio finale.

## Riferimenti

- [[progetto/roadmap]], [[progetto/m13-apprendimento-dall-uso]], [[architettura/agente]], [[architettura/sicurezza]]
- `{{repo:family-bot}}/docs/dashboard.md` per contratto e flusso, `{{repo:family-bot}}/primer.md` §10 per la sicurezza.

## Chiusura (2026-12-06)

M11 è chiusa con `v0.18.0`: API M11.1/M11.2 live nella revisione `family-bot-api-00060-zuh` (2026-12-05), UI M11.3 in produzione e prova dal browser riuscita. Le decisioni sono migrate nel primer §10/§11 e in `AGENTS.md`. La prossima milestone è [[progetto/m12-redesign-spa-admin]].
