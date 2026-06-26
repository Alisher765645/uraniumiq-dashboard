# UraniumIQ — Analyst Dashboard

An interactive, terminal-style **analyst dashboard for the uranium market**, delivered as a single self-contained HTML file (no backend, no build step).

🔗 **Live site:** https://Alisher765645.github.io/uraniumiq-dashboard/

## Features

Eleven modules across three sections:

- **Markets** — Overview, Deal flow (LT vs speculative), Price & charts, Inventory
- **Industry** — Producers (production vs guidance), Equities (top 10), Reactors (global status), Supply/demand balance
- **Intelligence** — News feed, Market sentiment, Data library

Built with [Chart.js](https://www.chartjs.org/) for all visualisations. Data is simulated/illustrative at v1.0 and structured for live API substitution.

## Source attribution policy

- **Market data, spot & term price, inventory, deals, forecasts** → UxC · TradeTech · Numerco
- **Reactor data & requirements, policy & regulatory** → IAEA PRIS · WNA
- **Government** → `*.gov.*` addresses · **Company disclosures** → KAP · CCO · Orano

## Running locally

It's a single static file — just open `index.html` in any modern browser. No install required.

## Files

| File | Purpose |
|---|---|
| `index.html` | The complete dashboard |
| `prd.md` | Product requirements document |

---
*v1.0 — illustrative data. Built for educational use.*
