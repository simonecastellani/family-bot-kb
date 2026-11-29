---
type: Pagina
provenance: [sources/2026-11-13-primer-md-fonte-di-verita-del-progetto-family-bot]
status: done
timestamp: 2026-11-29
title: M8.3 — Modifica del menù e vista dashboard
---
# M8.3 — Modifica del menù e vista dashboard

## Obiettivo

Un menù **già confermato** si modifica in chat («sposta il pesce a giovedì», «togli il pollo», «metti la pizza venerdì», «rigenera la settimana») con una proposta e il tap, e la dashboard mostra il menù della settimana in sola lettura (criterio di M8 in [[progetto/roadmap]]).

## Dentro

- Tool `edit_meal_plan` (modifiche esplicite, un giorno alla volta) e `regenerate_meal_plan` (la settimana rifatta dal planner); entrambi preparano una proposta `menu.update`.
- Semantica concordata: «sposta» = **scambio** delle due cene; «togli» = quella sera diventa **avanzi** (o fuori) senza ingredienti; «metti» = piatto e ingredienti nuovi. I giorni non nominati restano.
- Solo piani **confermati**: una bozza si conferma o si rigenera, non si modifica con questi strumenti. La proposta porta la versione vista: se il piano cambia nel frattempo il tap è rifiutato.
- Le **allergie** valgono anche qui: una modifica che le contiene viene rifiutata. La spesa è ricalcolata, mai scritta dal modello.
- Audit `meal_plan.edited` e `meal_plan.regenerated`.
- `GET /api/v1/menu?week=`: piano (anche bozza), menù del nido della settimana, preferenze. La SPA apre sulla **settimana corrente** con le frecce, etichetta la bozza e resta in sola lettura. Se l'API è più vecchia della SPA la sezione menu sparisce invece di rompere la pagina.
- Test: servizi di modifica/rigenerazione, tool e conferma, API `/menu`, SPA (lint, vitest, build).

## Decisioni (2026-11-29)

- **Scambia + avanzi/fuori** per «sposta» e «togli».
- **Rigenerazione in M8.3**: il tap scrive la nuova versione, che resta confermata.
- **La dashboard mostra anche la bozza**, con l'etichetta; il piano confermato è la decisione, la bozza è ciò che il bot ha proposto.
- **Settimana corrente** come apertura, con frecce.
- La modifica dal **web** resta M12.1 (menù) e M12.2 (preferenze), perché cambia la regola «dashboard in sola lettura».

## Chiusura

Chiusa il 2026-11-29 (`done`, `v0.14.0`) con la prova dal telefono: modifica, rigenerazione e vista dashboard. Il piano 30/11 è alla versione 6 dopo le prove. Prossime **M8.4** (backoffice del menù) e **M8.5** (backoffice delle preferenze), con la decisione sulla scrittura dal web.

## Riferimenti

- Modello e piani: [[progetto/m8-2-menu]].
- Agente e conferme: [[architettura/agente]].
- Contratto della dashboard: [[infrastruttura/inventario]] (API Cloud Run) e `docs/dashboard.md`.
