# Verdant · Green Customer Insights Platform

**Megathon X: Singularity · Problem Statement 1 (Lloyds) · Team 116**

Verdant turns bank transactions into green-finance opportunities. Each opportunity comes with a
take-up propensity, a sourced CO₂e estimate and an explanation a customer can read. It covers
four products (EV Finance, Green Home, Solar Finance, Paperless) and has two views: a customer
view and a business dashboard that drills down from the whole portfolio to one customer's evidence and action.
All data is synthetic: 10,013 customers and 4.9M transactions, calibrated to official UK statistics.

This is a five-person team project. **My role was P2, the Sustainability Engine:**
transaction categorisation (FR2), the physical quantities derived from spending, and the
supporting work for the carbon-impact estimates (FR4). My contributions are summarised below,
followed by the team credits. The 4-minute pitch deck is `Verdant · 4-minute pitch.pdf`, and the
final report is `deliverables/final_report.pdf`.

## My contributions (P2 · Sustainability Engine)

### Transaction categoriser (FR2): `src/categorisation/`, `config/categories.yaml`
Every transaction gets exactly one of eight categories: Fuel, Electricity, Gas, Public
Transport, Home Improvement, Automotive, Utilities, Other.

- **Boundary decisions and a 7-step rule engine.**
  - Steps, in order: text normalisation, then fuel-station shop purchases, EV charging, energy-bill fuel hints (supplier names are never treated as hints), unambiguous merchant category codes (MCCs), longest-match brand keywords, ambiguous MCCs, and finally a default.
  - Secondary flags (`is_ev_charging`, `is_dual_fuel`) keep EV charging from being counted as petrol, and let dual-fuel bills be split into electricity and gas.
- **ML fallback model:** TF-IDF on character 2–5-grams of merchant and description, with one-hot MCC and channel, log amount, and logistic regression.
- **Rules-first selector.** Any rule that recognises a transaction decides; the model only replaces a rule's fallback when it is at least 90% confident. This fixed a regression where the model overrode correct rules:

  | Validation (14 merchant brands held out, 736,485 transactions) | Before | After |
  |---|---|---|
  | Unseen-brand macro-F1 | 81.6% | 100% |
  | Missing-MCC accuracy | 75.6% | 100% |
  | Misclassified validation transactions | 14,020 | 0 |
  | Errors across all 4.87M production transactions | 190 | 12 |

  Caveat: the synthetic merchant names overlap the keyword lists, so real bank data would be harder.
  The remaining 12 errors are all model decisions, and they are disclosed rather than tuned away.
- **Evaluation design** (`src/categorisation/evaluate.py`):
  - whole merchant brands held out of training, with seen and unseen brands reported separately;
  - boundary-case slices (missing MCC, EV charging, forecourt shop purchases, energy bills, dual fuel) and confusion matrices;
  - a 105-row hand-labelled set (`tests/categorisation/fixtures/`), written independently of the data generator.
- **Regression tests** (`tests/categorisation/`): boundary decisions and the output contract, including tests that fail on the old selector.

### Physical quantities from spending: `src/carbon/conversions.py`
These fill the feature-store columns that the carbon estimates and the models read:
- annual mileage from **road-fuel spend only** (EV charging excluded);
- electricity and gas kWh from bills, net of standing charges;
- dual-fuel bills apportioned into electricity and gas using Ofgem typical-consumption costs.

The median electricity estimate comes out at 2,660 kWh/year against Ofgem's typical 2,700, without being targeted. Teammates later extended the module to use the historical Ofgem price-cap quarters inside the feature window.

### Carbon-impact groundwork (FR4)
- The impact output contract (method, assumptions, horizon, `factor_edition`).
- Additions to the emission-factor table (hybrid fuel economy, Ofgem standing charges).
- The methodology framing: GHG Protocol avoided emissions on DESNZ 2026 factors, and "insufficient data with a reason, never a zero".
- The per-product scenario formulas in `src/carbon/engine.py` (heat pump, solar, paperless) were implemented by Krish Agarwal (see credits).

### Cross-team review and stress testing
- **Consistency review.** Before integration I reviewed every role's interfaces and found 12 issues, for example EV charging being read as petrol by downstream features, and missing dual-fuel energy.
- **Stress tests.** I ran full and scaled pipeline runs (500 to 25,000 customers), reproducibility checks, concurrent API load tests, malformed requests and corrupt-bundle tests, and documented 11 findings with causes and fixes.
- **Outcomes after the team's fixes:**
  - small runs no longer crash;
  - the 10k rebuild's peak memory fell from about 6.5 GB to about 4 GB, and 25k runs now complete;
  - portfolio endpoints went from about 1 s (and 35 s under load) to milliseconds;
  - impact "unavailable" reasons now reach the UI;
  - implausible gas baselines are rejected;
  - deprecation warnings went from 3,585 to 0.

## How the system works

```
Customers and transactions → Categorise spending → Feature store → Score, size and check → Explain → App and API
```

One job per component, enforced in code:
- **ML models** predict take-up.
- **Deterministic formulas** compute CO₂e from published UK factors, with no ML.
- **Catalogue rules** decide what may be shown before anything is ranked.
- **An LLM** only explains the finished result, and every explanation is validated.

## Results (team)

| | |
|---|---|
| Take-up models (held-out test ROC-AUC, scored once) | EV 0.74 · Green Home 0.73 · Solar 0.80 · Paperless 0.81 (one-signal rule: 0.62 / 0.47 / 0.52 / 0.69) |
| Calibration error (ECE, test) | 0.01–0.07 |
| Judge scenarios | 13 of 13 pass (existing EV, sold car, renter, existing solar, no consent, missing and conflicting data, …) |
| LLM explanations | 100% numeric faithfulness, 0 prompt-injection leaks, preferred over the template by two independent LLM judges (74% and 84%) |
| Portfolio | 6,915 customers with at least one opportunity; about 4,619 t CO₂e/year potential (one main product per customer, not double-counted) |
| Engineering | Byte-identical reruns from one seed; 309 automated tests |

## Team and credits

| Role | Team member | Main work |
|---|---|---|
| P1 · Data | Sajiv Singh | Synthetic data generator calibrated to UK statistics, labels, splits, feature store; memory fixes |
| **P2 · Sustainability Engine** | **Kiruba Selvakumar** | Transaction categoriser, physical conversions, carbon-impact groundwork, cross-team review and stress testing (above) |
| P3 · Models | Aryan Shrivastava | Calibrated propensity models, confidence, reason codes, ML evaluation; UI animation, PDF brief, Groq provider |
| P4 · GenAI and Responsible AI | Krish Agarwal | LLM explanation layer, validator and evaluation, customer memory, Responsible AI note; impact scenarios and several integration fixes |
| P5 · Integration | Prakhar Gupta | Product catalogue and eligibility rules, recommendation engine, API, Verdant web app, end-to-end integration |

The original team repositories hold the full commit history. This repository is a snapshot of
the final version.

## Requirements

- Python 3.11+ (also tested on 3.10 and 3.14)
- About 2 GB of free disk space for the generated synthetic data
- RAM: the committed preview runs in under 1 GB. A full 10,000-customer rebuild (`--fast`) peaks at
  about 4 GB, so an 8 GB laptop works (close other heavy apps). Any `--n` works, including
  quick runs such as `--n 300` (about 25 seconds, under 0.5 GB).
- No API key is needed. Explanations come from the committed cache or from validated templates.

## Install

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
# optional, for live LLM calls only:
pip install -r requirements-llm.txt
cp .env.example .env               # then add a provider key
```

## Run the app straight away

A labelled 213-customer preview built from the full trained run is committed, so this works on a fresh clone:

```bash
make app        # Streamlit dashboard
make api        # FastAPI on http://127.0.0.1:8000, docs at /docs
```

Without `make`:

```bash
python run_all.py --serve app
python run_all.py --serve api
```

## Using the app

1. Open the URL Streamlit prints (usually http://localhost:8501).
2. On the landing page choose **Open business dashboard** or **Explore my opportunities**.
   Use **Home** in the sidebar to return; `?page=business` and `?page=customer` also work.
3. In the customer view, pick a customer with "Previewing customer" (for example `C10144`, or `C10013` for the
   optional Green Loans card, or the test customers `C90001`-`C90013`).
4. The API docs, including what-if and ask-the-portfolio, are at http://127.0.0.1:8000/docs
   after `python run_all.py --serve api`.

Use `LLM_PROVIDER=offline` for fast, reproducible template-only explanations. A description of the
interface is in `docs/ui.md`.

## Rebuild everything from scratch

```bash
python scripts/run_pipeline.py --fast      # 10,000 customers + 13 judge scenarios
make app
```

This command generates the synthetic data, categorises transactions, builds cutoff-only features, trains and calibrates the four product models, computes impacts, exports `data/processed/team_bundle.json` and writes offline explanations. The app then uses that bundle instead of the preview. Useful options:

| Option | Effect |
|---|---|
| `--n 2000` | Smaller, quicker run. Very small runs may lack enough positive labels for calibration. |
| `--skip-generate` | Reuse the existing `data/raw/` tables |
| `--live-llm` | Allow live provider calls when warming explanations (needs `.env`) |

To load another bundle, set `GREEN_BUNDLE_PATH=/absolute/path/bundle.json`, then restart the app. `make demo` runs labelled mock fixtures without training.

## Tests and evaluation

Run from the repository root with the virtual environment active. On Windows use these
`python` commands rather than `make`.

```bash
export PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 LLM_PROVIDER=offline   # PowerShell: $env:LLM_PROVIDER="offline"
python -m pytest -q tests                      # full suite, about 1 minute
python -m pytest -q tests/scenarios            # judge scenarios, API, app and portfolio checks
python -m pytest -q tests/carbon               # impact formulas against hand calculations
python -m src.memory.demo                      # feedback memory: cool-off, erase, scores unchanged
python scripts/benchmark.py                    # load time and API latency
python -m src.llm.eval.build_integrated_set    # evaluation cases from real integrated rows
python -m src.llm.eval.run_eval --provider offline --set integrated     # template baseline
python -m src.llm.eval.run_eval --provider gemini --set integrated --judge   # live LLM, needs GEMINI_API_KEY
```

The held-out test set has already been evaluated (`outputs/test_predictions.csv`, runs logged). Don't rerun `python -m src.models.run_test` as a routine check.

## Outputs

| Path | Contents |
|---|---|
| `models/` | Trained categoriser and GP01–GP04 propensity models with manifests |
| `outputs/test_predictions.csv` | Test-set predictions (submission item I) |
| `outputs/portfolio_summary.json` | Portfolio totals from the last pipeline run |
| `reports/` | Validation metrics, categorisation, calibration, fairness and LLM evaluation |
| `deliverables/` | Milestone and final report PDFs |

## Third-party data and libraries

All customer data is synthetic. Public reference data is stored in `data/reference/` and listed in `DATA_SOURCES.md`:

- DESNZ GHG Conversion Factors 2026, DESNZ weekly road fuel prices, DESNZ UK Solar Roadmap (2025), ONS Family Spending FYE 2025, DfT National Travel Survey and vehicle licensing statistics (Open Government Licence v3.0)
- Ofgem energy price cap and typical domestic consumption values
- PVGIS v5.3 solar yields (European Commission JRC)
- MCS MGD 003 Issue 2.0 solar self-consumption tables (a small extract, cited in `config/solar_self_consumption.csv`)
- Energy Systems Catapult Electrification of Heat heat-pump trial results and the BEIS boiler efficiency impact assessment (2022)

Libraries: pandas, NumPy, PyArrow, scikit-learn, LightGBM, FastAPI, Uvicorn, Streamlit, Plotly, fpdf2, PyYAML, Matplotlib, requests, httpx, python-dotenv and pytest. The optional LLM layer uses google-genai and anthropic.

LLM APIs and models: Google Gemini (explanations) and Gemma 4 (evaluation judge) via Google AI Studio; openai/gpt-oss-120b via the Groq API (fallback and second judge). Responses are cached in `data/llm_cache/`, so no key is needed to rerun.

Fonts: Atkinson Hyperlegible Next and Schibsted Grotesk, both under the SIL Open Font License (licence files in `app/static/fonts/`).

## Licence

MIT. See `LICENSE`.
