# Product Requirements Document
## UraniumIQ — Analyst Dashboard

**Version:** 1.0  
**Date:** June 26, 2026  
**Status:** Draft  
**Primary user:** Industry analyst  

---

## 1. Purpose

UraniumIQ is a web-based interactive analyst dashboard for the uranium market. It consolidates pricing, deal flow, supply/demand fundamentals, producer performance, inventory levels, reactor data, market sentiment, news intelligence, and a technical data library into a single terminal-style interface.

All market fundamentals must reference the **IAEA** and **World Nuclear Association (WNA)** as primary sources. Government-domain addresses (`*.gov.*`) are deemed credible secondary sources. Company disclosures from Kazatomprom, Cameco, and Orano are valid for producer-specific data.

---

## 2. Target user

- **Role:** Industry analyst (uranium market, nuclear fuel cycle, investment research)
- **Use context:** Daily monitoring, research, client reporting, fundamental analysis
- **Skill level:** Professional — expects precision, source attribution, and dense information without hand-holding

---

## 3. Format

Interactive web dashboard — sidebar navigation, multi-panel layout, Chart.js visualisations, filterable tables and news feed. Delivered as a self-contained HTML file operable in any modern browser without a backend.

**Design principles:**
- Interactive, informative, vivid yet plain
- Not overcrowded; information availability easily customisable per panel
- Clean flat surfaces, no gradients or decorative effects
- Sidebar navigation with labelled section groups
- Source badges on every data card (IAEA, WNA, gov.net verified)

---

## 4. Modules & requirements

### 4.1 Market overview
- Summary metric row: spot price (USD/lb U₃O₈), LT contract price, global operating reactors, supply deficit
- 12-month spot + LT price mini-chart
- Deal flow YTD split donut (LT end-user vs speculative)
- Reactor pipeline summary grid (operating / UC / planned / proposed)
- Inventory snapshot by holder type
- Top 5 producers by tU output

### 4.2 Deal flow — LT vs speculative
**Yearly indicator with monthly updates.**

- Year selector (current year default; 2–3 years of history)
- Monthly dual bar rows: long-term end-user volume vs speculative/intermediary volume (Mlb U₃O₈)
- Only completed months displayed for the current year
- YTD totals: LT Mlb, speculative Mlb, LT share %, speculative share %
- LT/speculative ratio donut chart
- Explanatory definitions:
  - **Long-term end-user:** Utility/reactor operator contracts, 5–15 year terms, fixed or floor pricing. Primary demand signal.
  - **Speculative/intermediary:** Traders, funds, brokers. Spot inventory/arbitrage/resale. Short-horizon. Amplifies spot volatility. Not a primary demand signal.

**Source:** WNA / industry reports

### 4.3 Price & charts
- Spot price, LT contract, 52-week range, spot/LT spread — metric cards
- 12-month line chart: spot + LT contract
- Weekly trading volume bar chart
- Spot/LT spread trend line chart

**Source:** UxC / TradeTech (pricing); WNA (volume estimates)

### 4.4 Inventory levels
- Total above-ground U₃O₈ estimate
- Utility inventory forward cover (years)
- Producer stockpile YoY change
- Strategic reserve volume
- Horizontal bar chart stratified by holder type:
  - Utility stocks
  - Conversion inventory
  - Producer stockpiles
  - Government / strategic reserves
  - Enricher tails / SWU inventory
  - Intermediary / trader holdings
- Utility inventory trend chart (quarterly, 8 periods)
- Inventory cover ratio trend chart

**Source:** WNA estimates

### 4.5 Producers — production vs guidance
**Primary production tracking: actual output separated from previously announced guidance.**

Table columns per producer:
- Company name
- Asset / mine
- Country
- 2025 actual production (tU) — H1 annualised or full-year reported
- 2025 guidance (tU) — company-published at start of year
- Variance (tU, signed)
- % of guidance achieved
- Status note (on track / below — reason / above)

Producers covered (minimum):
- Kazatomprom (Kazakhstan)
- Cameco (Canada)
- Orano (Niger / Kazakhstan)
- Uranium One (Kazakhstan)
- CGN Uranium / Husab (Namibia)
- Paladin Energy (Namibia)
- Energy Fuels (USA)
- Uranium Energy Corp (USA)

Charts:
- Actual vs guidance horizontal bar (top 6 producers)
- Global primary production trend line (2020–2025E)

**Source:** Company quarterly/annual reports; WNA production data

### 4.6 Uranium equities — top 10
Stocks covered:
1. Kazatomprom (KAP — LSE / AIX)
2. Cameco (CCO.TO — TSX / NYSE)
3. NexGen Energy (NXE — NYSE / TSX)
4. Denison Mines (DML.TO — TSX / NYSE MKT)
5. Paladin Energy (PDN.AX — ASX / TSX)
6. Uranium Energy Corp (UEC — NYSE MKT)
7. Energy Fuels (UUUU — NYSE MKT)
8. Fission Uranium (FCU.TO — TSX)
9. enCore Energy (EU.TO — TSX)
10. Sprott Uranium Miners ETF (URNM — NYSE ARCA)

Table columns:
- Ticker, company, exchange, type (Producer / Explorer / ETF)
- Current price, 52-week change, market cap
- EV/resource (USD/lb), P/NAV multiple
- Analyst signal (Buy / Hold / Sell)

Supporting charts:
- YTD performance horizontal bar (all 10)
- Equity type breakdown bar

Sector summary metrics: ETF price/YTD, Cameco price/YTD, Kazatomprom price/YTD, sector avg P/NAV

### 4.7 Nuclear power plants — global status
**All figures sourced exclusively from IAEA PRIS (Power Reactor Information System) and WNA reactor database.**

Status grid (6 cards):
| Status | Count | Notes |
|---|---|---|
| Operating | 440 | ~395 GWe, 32 countries |
| Under construction | 63 | ~70 GWe, 18 countries |
| Planned | 110 | Approvals secured, ~120 GWe |
| Proposed | 344 | Early-stage / government intent |
| Decommissioned / closed | 188 | Permanently shut |
| Commissioned 2024–25 | 8 | New grid connections |

Supporting charts:
- Under construction by country (top 9 + others)
- Global nuclear capacity trend GWe (2015–2025E)
- Reactor technology mix bar (PWR, BWR, PHWR/CANDU, VVER, Other)

### 4.8 Supply & demand balance
- Production share by country (% of global, bar rows)
- Demand by region (tU, bar rows) — Asia Pacific, North America, Europe, ME & Africa, Other
- Supply/demand balance forecast 2023–2030 grouped bar chart (tU)
- Structural deficit highlighted

**Source:** WNA market report; IAEA

### 4.9 News feed
**Updated on an hourly basis. 20 reputable sources.**

Verified sources (minimum):
- IAEA
- World Nuclear Association
- Nuclear Energy Institute (NEI)
- Kazatomprom
- Cameco
- Orano
- Marubeni
- BBC News
- Sky News
- Reuters
- Additional credible newswires and gov.net sources

Features:
- Tag filter bar: All / Supply / Policy / Market / Geopolitics / Technology / Safety/Reg.
- Each item: source name, tag, headline, 2-sentence body summary, timestamp (relative)
- "Updated hourly" badge with last-checked timestamp
- Minimum 20 items in feed at any time

### 4.10 Market sentiment
- 6 indicator bars with label and percentage score:
  - Analyst consensus
  - Hedge fund positioning
  - Retail investor interest
  - News sentiment index
  - Policy/regulatory risk
  - Geopolitical risk
- 6-month sentiment trend line chart (bullish / neutral / bearish %)
- Key risk & opportunity cards (4 cards): Kazatomprom logistics, SMR pipeline, US strategic reserve, geopolitical concentration

### 4.11 Data library
**Technical reference module. Static, always-available.**

Sections:
1. **Uranium conversion data**
   - Mass unit conversions (tU ↔ U₃O₈ ↔ UF₆ ↔ lbs)
   - Enrichment & SWU reference values (natural assay, LEU assay range, HEU threshold, tails assay, feed requirements, SWU price)
   - Fuel cycle conversion formulae (SWU value function, feed requirement formula)
   - Chemical properties (atomic number, weight, density, melting/boiling points, oxidation states)

2. **Physical & nuclear data**
   - Key isotopes and abundances (U-234, U-235, U-238)
   - Half-lives
   - Energy equivalents (fission energy, tU → MWh, LWR burnup)
   - Annual fuel requirement per GWe

3. **Common compounds**
   - U₃O₈, UO₂, UF₆, UO₃, UF₄ — names and roles in fuel cycle

4. **Fuel cycle stages** — mining → milling → conversion → enrichment → fabrication → reactor

5. **Reference coefficients & standards**
   - Price unit conventions (spot, LT, European, IAEA/WNA)
   - Credible source register:
     - Fundamentals: IAEA, WNA
     - Reactor data: IAEA PRIS
     - Government: `*.gov.*` addresses
     - Pricing: UxC, TradeTech
     - Company disclosures: KAP, CCO, Orano

---

## 5. Data source policy

| Data category | Primary source | Secondary / acceptable |
|---|---|---|
| Market fundamentals | IAEA, WNA | gov.net addresses |
| Reactor counts & status | IAEA PRIS | WNA reactor database |
| Production / supply | WNA market report | Company filings |
| Pricing | UxC, TradeTech | Market consensus |
| Company guidance | Company IR filings | WNA production data |
| Inventory estimates | WNA | EIA (US gov), Euratom |
| News | Named 20 sources above | gov.net press releases |

**Non-credible sources:** Anonymous forums, unverified aggregators, non-attributed estimates. These must not be referenced in any data card.

---

## 6. Navigation structure

```
Sidebar
├── Markets
│   ├── Overview
│   ├── Deal flow
│   ├── Price & charts
│   └── Inventory
├── Industry
│   ├── Producers
│   ├── Equities
│   ├── Reactors
│   └── Supply/demand
└── Intelligence
    ├── News feed
    ├── Sentiment
    └── Data library
```

---

## 7. Technical delivery

- **Format:** Self-contained HTML file (no backend required)
- **Charts:** Chart.js 4.x (loaded from cdnjs.cloudflare.com)
- **Data:** Simulated/illustrative at v1.0; structured for live API substitution
- **Responsiveness:** Sidebar collapses to icon-only at < 900px viewport
- **Clock:** Live updating timestamp in topbar
- **News refresh:** Hourly badge + last-checked display (simulated in v1.0)
- **Dark mode:** Not required in v1.0; CSS variable structure supports future implementation
- **Accessibility:** ARIA labels on all canvas elements; screen-reader-compatible table structures

---

## 8. Out of scope (v1.0)

- Live API data connections (pricing feeds, news APIs)
- User authentication or personalisation
- PDF/export functionality
- Mobile-native app
- Back-end database or server-side processing
- Historical data beyond illustrative ranges shown
