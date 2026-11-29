---
review_after: 2027-01-31
status: active
timestamp: 2026-11-29
title: Idee ed evolutive
type: Pagina
---
# Idee ed evolutive

Elenco delle idee di prodotto **non pianificate**, registrate il 2026-11-29. Non
sono milestone: niente numeri di versione, niente criteri di accettazione e
nessun cambio al modello dati finché non vengono promosse. L'elenco canonico,
con vincoli e domande aperte, è
`{{repo:family-bot}}/docs/idee-evolutive.md`; questa pagina tiene il perché e il
percorso di promozione.

## Le quattro idee

| Idea | In una riga | Dipende da |
|---|---|---|
| **I1 — Scontrini e dispensa** | Foto/PDF di scontrino, effimero, diventano righe di dispensa; «ho finito X» corregge; vista in sola lettura | M8.2 |
| **I2 — Menu dalla dispensa** | Lista = fabbisogno − dispensa, oppure menu da ciò che risulta; il piano confermato consuma | I1, M8.2 |
| **I3 — Volantini e spesa conveniente** | Confronto tra insegne diverse dai volantini della settimana, al massimo due opzioni, prezzi non conservati | I2, negozi scelti |
| **I4 — Due preparazioni, un paniere** | Ogni cena offre una versione lunga e una corta con gli stessi ingredienti; la scelta si fa quella sera | M8.2, M8.3 |

Ordine suggerito, dal più economico: **I4 → I1 → I2 → I3**.

## Perché non sono milestone

- Il problema non è ancora osservato, solo plausibile: la regola del progetto è
  promuovere un'idea quando il dolore è misurato ([[progetto/roadmap]]).
- Due delle quattro (I3 in particolare) richiedono sorgenti esterne nuove
  (siti e volantini per insegna) e una decisione sui ToS: non sono lavoro da
  aprire senza progetto.
- I1/I2 toccano il modello dati (dispensa, consumo) e la regola «la spesa è
  derivata»: vanno scritte nel primer prima di qualsiasi collection.

## Vincoli già decisi (2026-11-29)

- **Scontrini effimeri** come i documenti di M8.1: nessun file conservato,
  restano solo le righe estratte; testo non fidato.
- **Prezzi non conservati**: cambiano ogni settimana, quindi la proposta «cosa
  comprare dove» si ricalcola a ogni giro. L'offerta estratta vive solo nella
  settimana di validità del volantino e poi si butta: cache di lavoro, non
  archivio, nessuno storico dei costi.
- **I4 a scelta della sera**: niente euristiche sul tempo disponibile, la
  decisione arriva quando c'è l'informazione. Le due preparazioni usano **lo
  stesso paniere**, così la lista della spesa resta una; se non esiste una
  versione corta credibile, la cena ha una sola opzione.
- **I3 confronta insegne diverse**, non solo punti vendita della stessa catena;
  i due negozi comodi del paese vicino sono la configurazione iniziale, i
  dettagli arriveranno.

## Promozione

Un'idea diventa lavoro solo quando si scrivono nel `primer.md` §11 i criteri di
accettazione e la versione; a quel punto la storia e il design vivono nella
pagina della milestone (per il menu, [[progetto/m8-2-menu]]), e le domande
ancora aperte passano in [[progetto/questioni-aperte]].
