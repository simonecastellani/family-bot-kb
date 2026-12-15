---
review_after: 2027-01-31
status: active
timestamp: 2026-12-15
title: Idee ed evolutive
type: Pagina
---
# Idee ed evolutive

Elenco delle idee di prodotto **non pianificate**, registrate a partire dal
2026-11-29. Non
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
| **I5 — App nativa Android** | Al posto di Telegram: schermate vere, FCM, Firebase Auth; Telegram si spegne quando l'app copre tutto | canale, M12, M13 |
| **I6 — Idee dal bot** | Il membro (beta tester compreso) manda un'idea in chat, il tap la registra in `product_ideas`; la promozione al repo resta separata | M12, M10, M13.1 |
| **I7 — Lista condivisa** | Voci senza assegnatario che ogni membro può prendere e spuntare; chi ha completato e quando resta registrato; dato di partenza del carico | M1, M12.4, M14 |

Le più economiche sono **I6** e **I4**; poi **I1 → I2 → I3**; **I7** si valuta
insieme a M14, di cui è il dato di partenza; **I5** in fondo perché è un cambio
di piattaforma, non una funzione.

## Perché non sono milestone

- Il problema non è ancora osservato, solo plausibile: la regola del progetto è
  promuovere un'idea quando il dolore è misurato ([[progetto/roadmap]]).
- Due delle quattro (I3 in particolare) richiedono sorgenti esterne nuove
  (siti e volantini per insegna) e una decisione sui ToS: non sono lavoro da
  aprire senza progetto.
- I1/I2 toccano il modello dati (dispensa, consumo) e la regola «la spesa è
  derivata»: vanno scritte nel primer prima di qualsiasi collection.
- I5 non è una funzione: tocca ogni capacità (vocali, foto, conferme,
  promemoria, approvazioni, report) e non si apre senza un progetto di canale.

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

## I5 — una piattaforma, non una funzione

- **Niente big-bang**: Telegram resta acceso durante la transizione e la stessa
  proposta si conferma da entrambi i canali, sullo stesso stato — non due verità.
- **Il canale va dietro una porta** (`Notifier`/`Channel`) prima di scrivere
  l'app: oggi worker e servizi conoscono Telegram.
- **Identità**: Firebase Auth (email) al posto di `telegram_user_id`; token FCM
  per dispositivo, notifiche spente e cambio dispositivo gestiti come oggi.
- **La via più economica prima del nativo** è una PWA installabile della SPA
  attuale (push Android, fotocamera, icona in home): copre la maggior parte dei
  bisogni senza Play Store né CI Android.
- **Android nativo esclude gli iPhone**: se in famiglia ce ne sono, serve
  cross-platform (Flutter/KMP) o la PWA.
- Media e file restano **effimeri** (vocali mai salvati, documenti cancellati
  dopo l'estrazione); il turno e i suoi limiti (50 s, budget) non cambiano.

## I6 — cattura sì, repo no

- Il bot **non scrive nel repo**: cattura in `product_ideas` (Firestore), la
  fonte di verità resta `{{repo:family-bot}}/docs/idee-evolutive.md`. La
  promozione è un export (`python -m app.cli.ideas`) o una lettura dell'API
  admin, fatta dall'agente o dall'operatore.
- Il testo dell'idea è **non fidato**: dato, mai istruzione; un'idea non cambia
  prompt, tool o roadmap.
- Ogni membro attivo propone, la revisione è admin-only; «beta tester» è un
  membro, non un permesso nuovo.
- Idea ≠ correzione (M13.1) ≠ fatto (M13.2) ≠ dato mancante: il router sceglie,
  e nel dubbio chiede una volta sola (M10).
- Il bot dice «registrata», non «la faremo»; l'idea è dell'autore e si può
  ritirare.

## I7 — la spunta che alimenta il carico

- Oggi `assignee_id` è obbligatorio e `completed_by` esiste già sulle
  occorrenze: la parte nuova è una lista condivisa di voci **senza assegnatario**,
  spuntabile da ogni membro attivo, con chi e quando visibili.
- La spunta è una scrittura autenticata con audit `Source.WEB`, come le spunte
  della spesa (M12.4); reversibile da chi l'ha fatta o da un admin.
- Il conteggio per persona esiste per costruzione: è l'ingresso deterministico
  del carico di M14, non una stima dell'LLM.
- Si promuove insieme a M14: se M14 parte senza questa lista, la prima cosa da
  costruire è la spunta per persona.

## Promozione

Un'idea diventa lavoro solo quando si scrivono nel `primer.md` §11 i criteri di
accettazione e la versione; a quel punto la storia e il design vivono nella
pagina della milestone (per il menu, [[progetto/m8-2-menu]]), e le domande
ancora aperte passano in [[progetto/questioni-aperte]].
