# Green Customer Insights architecture

```mermaid
flowchart LR
    P1[P1: synthetic tables and cutoff features] --> P2[P2: transaction categories]
    P2 --> C[P2: deterministic sourced carbon engine]
    P1 --> ML[P3: calibrated propensity models]
    CAT[P5: product catalogue] --> E[P5: structural eligibility]
    P1 --> E
    E --> R[P5: eligible ranking]
    ML --> R
    C --> R
    R --> L[P4: explanation and validator]
    R --> API[P5: FastAPI]
    L --> API
    R --> UI[P5: Streamlit]
    L --> UI
    R --> B[P5: portfolio, opportunity and segment aggregates]
    B --> UI
    B --> API
    P1 --> V[P1: Customer 360 view]
    V --> UI
    S[P1/P5: dated trend snapshots, frozen models rescore] --> B
    P1 --> O[P5: optional products GP05/GP06, rule-based signals]
    O --> API
    W[P5: what-if, profile edits replayed through rules, models and engine] --> API
    B --> Q[P4: ask the portfolio, LLM routes and words computed facts]
    Q --> API
    R --> M[P4: customer memory: hide, cool off, demote]
    M --> UI
    M --> API
```

The JSON integration bundle is a deployment boundary, not a replacement for the
team's data pipeline. P1/P2/P3 write their own artefacts and the team exports a
validated bundle. P5 owns stable joining, missing-output handling and presentation.
The UI and API use the same RecommendationService, preventing policy drift.

Eligibility never reads scores, take-up labels or carbon. Ranking uses propensity
× confidence after eligibility. P5 cannot compute new emissions factors. P4's
validated provider receives only final structured recommendation objects, never
raw tables, and may not change scores, rules or impact. The current fallback is
explicitly deterministic; it is not claimed as a GenAI deliverable.

Portfolio impact selects one highest-ranked visible finance intervention per customer,
with paperless reported separately. It reports
coverage and annual unweighted potential, not a realised reduction or a forecast
of conversions. Per-product opportunities overlap and are shown separately.
Missing impact remains null; it is never presented as zero. Customer memory runs after
ranking and only changes what is displayed; the snapshots that feed the trend are rebuilt
from their own 12-month windows and are never used to evaluate models.

This local synthetic prototype has no authentication and must not be deployed
with real banking data. Credit decisions and account-setting changes remain in
the institution's authorised workflow. The action buttons open a review step;
they do not submit an application or switch statements.

## Pipeline stages and files

| Stage | Owner | Module | Writes |
|---|---|---|---|
| Generate | P1 | `src/data_gen/generate.py` (mock version: `mock.py`) | `data/raw/*.parquet` |
| Categorise (FR2) | P2 | `src/categorisation/` | `data/processed/transactions_categorised.parquet` |
| Features and Customer 360 (FR1) | P1 | `src/features/build.py` | `data/processed/features.parquet`, `customer_360.parquet` |
| Train (FR3) | P3 | `src/models/train.py`, `predict.py`, `run_test.py` | `models/*.pkl`, validation reports; test CSV only in the separate one-shot evaluator |
| Impacts (FR4) | P2 | `src/carbon/engine.py` | `data/processed/impacts.json` |
| Trend snapshots (FR6) | P1/P5 | `src/features/snapshots.py` | `data/processed/portfolio_history.json` |
| Explain (FR5) | P4 | `src/llm/explain.py` (plugs in as `insight_provider`) | `data/llm_cache/` |
| Integrate and serve (FR6, FR7) | P5 | `run_all.py`, `src/recommend/`, `api/`, `app/` | `data/processed/team_bundle.json` |
| Committed preview | P5 | `scripts/build_preview.py` | `data/preview/team_bundle.json` (first 200 customers + 13 scenarios, own trend) |

`make pipeline` runs the P1–P5 stages in order (`scripts/run_pipeline.py`). `make all`
builds a missing full bundle and checks scenarios; `make app`/`make api` serve it.
The shared runtime wires P4 explanations and customer memory into both interfaces.
Contracts: raw tables and features in `src/schemas/tables.py`, reason codes in `config/reason_codes.yaml`, factors in `config/emission_factors.csv`, catalogue in `config/products.yaml`, bundle and recommendation row in `docs/integration.md`. Decisions are logged in `docs/decisions.md`.
