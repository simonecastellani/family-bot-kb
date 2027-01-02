---
provenance: [sources/2026-11-13-primer-md-fonte-di-verita-del-progetto-family-bot, sources/2026-11-13-agents-md-e-readme-md-convenzioni-e-comandi-del-repo, sources/2026-11-13-codice-di-family-bot-struttura-porte-test-e-ci]
status: active
timestamp: 2026-11-13
title: Qualità del codice
type: Pagina
---
# Qualità del codice

Comandi, tooling e convenzioni di sviluppo, dal primer §12. L'ambiente locale e i test sono in [[sviluppo/locale-e-test]]; i tool adottati e le decisioni di stack in [[progetto/stack]].

## Comandi del repo

Comandi esatti del repository (coincidono in `README.md` e `AGENTS.md`):

```bash
uv sync
uv run ruff check .
uv run ruff format --check .
uv run pyright
uv run pytest
docker compose up --build
```

`pre-commit` è opzionale ma consigliato: `uv run pre-commit install`, poi `uv run pre-commit run --all-files`.

## Pre-commit

La configurazione è `.pre-commit-config.yaml`: un solo repository di hook, `astral-sh/ruff-pre-commit` (rev `v0.17.4`), con due hook — `ruff-check` con `--fix` e `ruff-format`. Sono gli stessi controlli ruff del job `python` della CI, applicati prima del commit; `pyright` e `pytest` non sono hook e restano in CI o a mano.

Installazione ed esecuzione sono in `## Comandi del repo`: restano facoltative, la CI non le richiede.

## CI

Un solo workflow, `.github/workflows/ci.yml`, su `ubuntu-latest`, con due job indipendenti:

| Job | Timeout | Cosa fa |
|---|---|---|
| `python` | 10 min | checkout con storia completa, `astral-sh/setup-uv@v5` con cache, installazione dal lockfile (`uv sync --frozen`), i quattro controlli di `## Comandi del repo` (ruff check, ruff format, pyright, `pytest --cov=app --cov-report=xml`) e l'analisi SonarCloud |
| `docker` | 15 min | build dell'immagine `family-bot-api:ci` dal `Dockerfile` e validazione del compose con `docker compose config`; non avvia i servizi |

- Una sola versione di Python, quella fissata dal progetto: nessuna matrice di versioni.
- Il job `docker` non esegue test e non pubblica l'immagine: verifica solo che Dockerfile e compose restino validi.
- Il deploy e l'autenticazione verso Google Cloud non stanno in questo workflow: la federazione è descritta in [[infrastruttura/eventi-e-ci]].

## SonarCloud (M16)

L'analisi gira in CI nel job `python` di `ci.yml`, dopo i test: `SonarSource/sonarqube-scan-action` pinnata a commit SHA (`v9.0.0`), `SONAR_TOKEN` come secret GitHub (i PR da fork lo saltano). `sonar-project.properties` fissa progetto (`simonecastellani_family-bot`), organizzazione (`simonecastellani`), sorgenti (`app`, `dashboard/src`, `.github`, `Dockerfile`, `docker-compose.yml`), test (`tests`), esclusioni e il report di copertura Python da `pytest-cov`.

L'Automatic Analysis di SonarCloud è disattivata: due analisi sullo stesso progetto si sovrascrivono. Dal M20 il quality gate è **bloccante**: `sonar.qualitygate.wait=true` in `sonar-project.properties` fa attendere lo scan e fallire il job `python` quando il gate non passa; i rilievi si chiudono nel codice o con un falso positivo motivato. Il server MCP SonarQube resta uno strumento facoltativo dell'agente.

## Pipeline e container (M17)

Le `uses:` dei workflow sono pinnate a commit SHA (commento con il tag); i permessi sono a livello job (`id-token: write` solo sui job che usano `google-github-actions/auth`); `npm ci --ignore-scripts`, Firebase CLI installata con `npm install --global --ignore-scripts firebase-tools@15.37.0`, `uv sync --frozen --no-build` per le dipendenze e `uv run --frozen --no-build` per i tool. Nel `Dockerfile` l'ultimo `uv sync` resta senza `--no-build` perché deve buildare il progetto locale (metadati di versione): falso positivo motivato in SonarCloud; stessa cosa per i due `secrets:S6694` sul Mongo locale del CI.

## Tooling

- Python ≥ 3.12, con type hints ovunque.
- `ruff` per il lint; type-check in CI.
- Configurazione solo da env (`pydantic-settings`).
- Immagini Docker minimali, non root.

## Convenzioni di codice

- Commit piccoli e atomici.
- Logging strutturato.
- Mai loggare token o contenuti sensibili non necessari.
