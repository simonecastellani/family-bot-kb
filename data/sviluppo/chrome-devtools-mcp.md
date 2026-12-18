---
timestamp: 2026-12-18
title: Chrome DevTools MCP
type: Pagina
provenance: [sources/2026-12-18-chromedevtools-chrome-devtools-mcp-chrome-devtools-mcp-per-a]
status: active
---
# Chrome DevTools MCP

## Obiettivo

Documentare `ChromeDevTools/chrome-devtools-mcp`, server MCP e CLI che dà a un coding agent accesso a Chrome DevTools per controllare, ispezionare e fare debug di un browser Chrome live. Fonte: [[sources/2026-12-18-chromedevtools-chrome-devtools-mcp-chrome-devtools-mcp-per-a]].

## Cosa offre

- **Debug e ispezione**: richieste di rete, messaggi console con source map, screenshot, trace di performance con insight (README §Key features).
- **Automazione** tramite Puppeteer, con attesa automatica del risultato delle azioni (README §Key features).
- **Due interfacce**: server MCP (`npx -y chrome-devtools-mcp@latest`) e CLI `chrome-devtools` (README §Getting started, §CLI).
- **Skill incluse** per l'agente: `chrome-devtools`, `chrome-devtools-cli`, `a11y-debugging`, `cookie-debugging`, `debug-optimize-lcp`, `inspect-in-devtools`, `memory-leak-debugging`, `troubleshooting`; vanno riallineate al pacchetto (README §Skills).

## Requisiti e limiti

- Node.js LTS, Chrome stabile corrente o superiore, npm (README §Requirements).
- Supporto ufficiale solo per Google Chrome e Chrome for Testing (README §Disclaimers).
- Espone il contenuto del browser ai client MCP: niente dati personali o sensibili non destinati ai client (README §Disclaimers).
- Statistiche d'uso attive di default (`--no-usage-statistics` per disattivarle); opzionale l'invio di trace URL alla Google CrUX API (`--no-performance-crux`) (README §Usage statistics, §Disclaimers).
- Il repository GitHub è un mirror in sola lettura; il sorgente vive in `for_agents/` in DevTools Frontend (README §Contributing and reporting issues).

## Nel progetto

Strumento esterno per coding agent documentato dalla KB; non è un'integrazione di runtime di family-bot. Lo stack e il tooling del progetto sono in [[progetto/stack]].
