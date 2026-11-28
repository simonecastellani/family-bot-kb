---
timestamp: 2026-11-29
title: M8.2 — Piano delle cene e preferenze
type: Pagina
provenance: [sources/2026-11-13-primer-md-fonte-di-verita-del-progetto-family-bot]
status: done
---
# M8.2 — Piano delle cene e preferenze

## Obiettivo

Il bot prepara la **bozza** delle cene di una settimana (sette sere, anche avanzi/fuori) a partire dal menù del nido, dagli impegni di calendario, dalle preferenze di famiglia e dalle ultime settimane; la spesa è derivata dagli ingredienti e la conferma resta il tap del membro (criterio di M8 in [[progetto/roadmap]]). Le preferenze alimentari vivono in un documento di famiglia, non sul membro.

## Dentro

- `family_preferences`: un documento `_id = "family"` con `allergies` (vincolo duro), `avoid` (morbido) e `notes`; `updated_by`, `version`.
- `meal_plans`: `_id` = lunedì ISO, `status draft|confirmed`, `dinners` (`day`, `kind` `cook|leftovers|out`, piatto, ingredienti), `constraints` della settimana, `shopping_list` derivata, `nursery_snapshot`, `preferences_snapshot`, `confirmed_at/by`.
- Porta `MealPlanner` con adapter a output strutturato (`WeekPlanDraft`): sette sere esatte, piatti non duplicati, ingredienti solo per `cook`.
- `PlanWeekMenuService`: settimana di default la prossima (lunedì); legge nido, eventi 18–21, preferenze, ultimi due piani; valida le allergie (se compaiono, un retry e poi il piano non si propone) e il pranzo del nido; scrive la bozza.
- `ConfirmMealPlanService`: `draft → confirmed` con concorrenza ottimistica; un secondo tap non riscrive e una settimana confermata non si rigenera.
- `UpdatePreferencesService`: il bot aggiorna il documento solo con «ricorda che…», con la solita conferma.
- Tool: `plan_week_menu`, `get_week_menu`, `list_shopping_list`, `get_family_preferences`, `save_preferences`; azioni `menu.confirm` e `preferences.update`.
- Spesa: ingredienti dei soli `cook`, nomi deduplicati, ordine della settimana, nessuna quantità.

## Decisioni (2026-11-28)

- **Sette sere** con avanzi/fuori; una sera non cucinata non porta ingredienti.
- **Nido**: a cena non si ripete lo stesso piatto né l'ingrediente principale del pranzo; il pranzo del nido è un vincolo, non una cena da pianificare.
- **Allergie dure**: un piano che contiene un'allergia viene scartato e riprovato, poi si dice che non si riesce; non viene mai proposto.
- **Preferenze in un documento di famiglia**, aggiornate dal bot solo su richiesta esplicita; una restrizione detta in una richiesta vale per quella settimana (`constraints` sul piano).
- **Backoffice separato (M8.4)**: una sezione che modifica le preferenze dal web cambia la regola «dashboard in sola lettura»; serve una milestone dedicata con route di scrittura autenticate.
- **La bozza è un dato di lavoro**, la conferma è il tap: il tool può scrivere la bozza, non la decisione (stessa deroga già approvata per M8).

## Verifiche fatte

- Suite completa verde, `ruff` e `pyright` puliti; contract test dei due repository.
- Smoke test con il provider reale: settimana 30/11 con il nido di lunedì e martedì, dentista il mercoledì, «senza pesce»; il piano propone sette sere, avanzi mercoledì, nessun pesce, e la spesa deduplicata.
- Prova dal telefono (2026-11-29): piano della settimana 30/11 confermato e preferenza «evitare gli gnocchi» salvata; la settimana già confermata non si rigenera.

## Chiusura

Chiusa il 2026-11-29 (`done`, `v0.13.0`) con la prova dal telefono. Il prossimo lavoro è **M8.3** (modifica a linguaggio naturale di un piano confermato + vista menu in dashboard). Il backoffice è diviso in due milestone: **M8.4** per il menù e **M8.5** per le preferenze, entrambe da progettare e con la regola «dashboard in sola lettura» da cambiare.

## Riferimenti

- Modello: [[architettura/modello-dati]].
- Agente e conferme: [[architettura/agente]].
- Domande aperte: [[progetto/questioni-aperte]].
