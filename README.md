# Crude oil scenario simulation

> Deep Learning · RAG · GenAI · NLP · Monte Carlo · LSTM · Geospatial AI

The notebook compares Brent and WTI prices around events in the 2026 US–Iran conflict. Start with `oil_price_timeline.csv` to check the dates and prices behind the charts. Events and price moves can coincide without one causing the other.

> **Note on sources:** statements here about Claude, military operations and government actions have no claim-by-claim citations. The outlets under [Data Sources](#data-sources) are named without links, article titles or dates.

---

![Demo: Input: Brent crude timeline; Hand-entered input: three price scenarios; Impact score by country. Sources: Chart drawn from a CSV committed in this repo; Chart of a hand-entered scenario CSV.](demo-workflow.gif)

## Project Structure

```
iran-war-oil-crisis/
├── iran_war_oil_claude_ai.ipynb      # Main Jupyter/Kaggle notebook
├── oil_price_timeline.csv            # Brent & WTI price data (Feb-Mar 2026)
├── world_impact.csv                  # Global economic impact scores (12 countries)
├── ml_scenario_forecasts.csv         # 3 hand-entered price scenarios (W+1 to W+4)
├── claude_military_timeline.csv      # Claude AI battlefield deployment timeline
└── README.md
```

Open the notebook with the repository root as the working directory. The first installation cell lists the packages it uses. To inspect the CSVs alone, start with the [price interval check](docs/price-intervals.md), which needs only pandas.

---

## Features

### Notebook (`iran_war_oil_claude_ai.ipynb`)
- **Oil Price Analysis** — Timeline visualisation of Brent & WTI from $74 to $120/barrel
- **Volatility Analysis** — Percentage changes between consecutive observations, with gaps of one to four days
- **LSTM Forecasting** — Deep learning model trained on price sequence data
- **Monte Carlo Simulation** — 1,000-path simulation across 3 geopolitical scenarios
- **World Impact Scoring** — 12 countries ranked by oil dependency and market exposure
- **Claude AI Timeline** — 4-phase breakdown of Claude's battlefield role
- **RAG Q&A** — Live Claude API integration with knowledge base retrieval
- **Interactive Dashboard** — Plotly writes `summary_dashboard.html` in the working directory. See [which inputs drive the scenario charts](docs/scenario-charts.md).

---

## Datasets

| File | Rows | Description |
|---|---|---|
| `oil_price_timeline.csv` | 12 | Brent & WTI prices with event labels (Feb 20 – Mar 10 2026) |
| `world_impact.csv` | 12 | Country impact scores, type (importer/exporter), market detail |
| `ml_scenario_forecasts.csv` | 5 | Hand-entered W+1 to W+4 prices for 3 scenarios; an input the notebook reads, not a model result |
| `claude_military_timeline.csv` | 4 | Claude AI deployment phases, dates, tech stack |

---

### Claude API (for RAG module)
```bash
export ANTHROPIC_API_KEY=your_key_here
```
On Kaggle, add `ANTHROPIC_API_KEY` as a Kaggle Secret and uncomment the secrets block in the notebook.

---

## Key Findings

| Metric | Value |
|---|---|
| Total Brent surge (pre-war to peak) | +61% ($74 to $120) |
| Peak price | $119.80 — March 8, 2026 |
| Hormuz threat single-day drop | -6% |
| Still above pre-war (Mar 10) | +25% |
| Claude targets generated Day 1 | ~1,000 |
| Most impacted country | Japan (score: 92) |
| Ceasefire scenario W+4 (hand-entered input) | $71/barrel |
| Hormuz closure scenario W+4 (hand-entered input) | $241/barrel |

---

## Tech Stack

`Python` `TensorFlow/Keras` `LSTM` `Monte Carlo` `Pandas` `Plotly` `Matplotlib` `scikit-learn` `Anthropic Claude API` `RAG` `React` `Recharts`

---

## Data Sources

- BBC News — Oil price reporting, March 2026
- Al Jazeera — Claude AI military use reporting, March 2026
- Reuters — Operation Epic Fury coverage
- Washington Post — Palantir Maven Smart System reporting

---

*March 2026 — Educational/research project*
