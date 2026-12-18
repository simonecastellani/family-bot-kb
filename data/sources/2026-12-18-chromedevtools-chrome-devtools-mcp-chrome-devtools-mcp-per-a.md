---
type: Source
title: ChromeDevTools/chrome-devtools-mcp — Chrome DevTools MCP per agenti
source_kind: codebase
locator: "https://github.com/ChromeDevTools/chrome-devtools-mcp"
timestamp: 2026-12-18
ingest_status: ingested
source_shape: collection
connector: client web read
recipe: "Estrai dal README e dalla documentazione del repository cos'è chrome-devtools-mcp, a cosa serve, requisiti, configurazione MCP/CLI, skill incluse, limiti e avvertenze su privacy e dati."
shape: source
ingested_at: "2026-12-18T15:24:02Z"
---
# ChromeDevTools/chrome-devtools-mcp — Chrome DevTools MCP per agenti

Fonte primaria: [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) (README consultato il 2026-12-18). Pagina di conoscenza: [[sviluppo/chrome-devtools-mcp]].

## Cos'è

- **Chrome DevTools for agents** (`chrome-devtools-mcp`) permette a un coding agent (Antigravity, Claude, Cursor, Copilot, ecc.) di **controllare e ispezionare un Chrome live**; è disponibile come **server MCP** e come **CLI** (README §intro).
- Funzioni chiave: **performance insights** registrando trace con Chrome DevTools; **debug avanzato** di rete, console, screenshot con source map; **automazione affidabile** tramite Puppeteer con attesa automatica dei risultati delle azioni (README §Key features).

## Requisiti e configurazione

- Requisiti: **Node.js LTS**, **Chrome** stabile corrente o superiore, **npm** (README §Requirements).
- Configurazione MCP client: comando `npx` con argomenti `-y`, `chrome-devtools-mcp@latest` (README §Getting started).
- Il browser parte automaticamente al primo tool che richiede un'istanza attiva; connettersi al server da solo non lo avvia (README §Getting started).
- Prompt di prova: `Check the performance of https://developers.chrome.com` (README §Your first prompt).
- Il pacchetto include la CLI `chrome-devtools`, installabile con `npm i chrome-devtools-mcp@latest -g` (README §CLI).
- Parametri e funzioni avanzate (es. `--headless`, `--isolated`, `--slim`, sessioni concorrenti, `--executablePath`, connessione a un Chrome già avviato, debug Android) sono nei documenti del repository (README §Configuration, §Advanced Usage).

## Skill incluse

Il pacchetto include otto skill: `chrome-devtools`, `chrome-devtools-cli`, `a11y-debugging`, `cookie-debugging`, `debug-optimize-lcp`, `inspect-in-devtools`, `memory-leak-debugging`, `troubleshooting` (README §Skills).

- Si possono installare come plugin (Claude Code, Codex, Copilot/VS Code, Gemini CLI) o copiando le cartelle nella directory delle skill dell'agente (README §Install skills as a plugin, §Install skills manually).
- La skill `chrome-devtools-cli` richiede la CLI installata globalmente.
- Le skill vanno riallineate a ogni aggiornamento del server/CLI, perché descrivono i tool di una versione specifica (README §Keep skills up to date).

## Avvertenze e privacy

- Il server **espone contenuto del browser** ai client MCP, che possono ispezionarlo, modificarlo e vedere dati sensibili; non condividere informazioni personali non destinate ai client MCP (README §Disclaimers).
- Supporto ufficiale solo per **Google Chrome** e **Chrome for Testing**; altri browser basati su Chromium non sono garantiti (README §Disclaimers).
- I tool di performance possono inviare trace URL alla **Google CrUX API**; si disattiva con `--no-performance-crux` (README §Disclaimers).
- Le **statistiche d'uso** verso Google sono attive di default; opt-out con `--no-usage-statistics`, oppure tramite `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS` o `CI` (README §Usage statistics).
- Il controllo aggiornamenti sul registry npm si disattiva con `CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS` (README §Update checks).

## Sviluppo

- Il codice sorgente vive in `for_agents/` in DevTools Frontend (Chromium); il repository GitHub è un **mirror in sola lettura**; bug e feature si segnalano nel Chromium issue tracker (README §Contributing and reporting issues).

