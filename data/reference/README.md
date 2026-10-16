# Reference data manifest

These are public aggregate statistics used to calibrate the synthetic data and the carbon engine. They are small (about 8 MB in total) and committed, so judges can rerun everything offline. Retrieved 2026-10-10. See `DATA_SOURCES.md` for licences and citations.

| Folder | Files | Source | Used for |
|---|---|---|---|
| `desnz_ghg_2026/` | `ghg-conversion-factors-2026-flat-format-revised.xlsx` (**the July 2026 revision**; use this one), full set, methodology report, major-changes report | DESNZ GHG Conversion Factors 2026 | Every emissions factor in `config/emission_factors.csv` (IDs cited per row) |
| `desnz_fuel_prices/` | `weekly_road_fuel_prices_2018_2026.csv` (weekly, to 2026-10-05) | DESNZ Weekly road fuel prices | £ → litres; calibrating fuel transaction amounts. Feature-window mean: petrol 140.33p, diesel 154.55p |
| `ons_family_spending_fye2025/` | Workbooks 1–4 (detailed, by income, by region, by household characteristic) | ONS Family Spending, **FYE 2025** (Apr 2024–Mar 2025) | Spend per category by income, region and tenure |
| `dft_nts/` | `nts0303` (trips and miles by mode), `nts0601` (by age and sex), `nts0318` (by mode and region), `nts9902` (household car availability by region) | DfT National Travel Survey 2025 (England) | Annual mileage, public transport use, car ownership |
| `dft_veh/` | `veh1103` (by fuel type), `veh1104` (by region), `veh0141` (plug-in vehicles by fuel type), `veh0130` (ULEVs by region) | DfT/DVLA Vehicle licensing statistics | Shares of petrol, diesel, hybrid and EV; regional EV adoption |
| `ofgem/` | TDCV and price-cap letter (1 Jul 2026), `price_cap_unit_rates_direct_debit.csv` | Ofgem | TDCV medium values; unit rates for Jul–Sep and Oct–Dec 2026 |
| `pvgis/` | `solar_yield_by_region.csv`, `raw/*.json` | PVGIS v5.3 (EU JRC), SARAH3 2005–2023 | Solar yield per kWp: 1 kWp, 14% loss, 35° pitch, south-facing, one city per region |

## Cited but not stored

These documents supply single values or a small table extract. They are cited with page or table references in `config/emission_factors.csv`, `config/solar_self_consumption.csv` and `DATA_SOURCES.md` (sections 11-14) rather than stored here: DESNZ UK Solar Roadmap (2025), MCS MGD 003 Issue 2.0, the Energy Systems Catapult Electrification of Heat interim insights (2023) and the BEIS boiler efficiency impact assessment (2022).

## Considered but not used

- **EPC open data** (MHCLG) needs a sign-in. EPC bands come from the English Housing Survey tables instead (`config/calibration_targets.yaml`).
- **Sparkov / kartik2112** (Kaggle). Merchant strings are generated instead.

## Resolved gaps

- **Ofgem unit rates inside the feature window** (Jul 2025 to Jun 2026) are no longer on the live Ofgem page. They were taken from archived copies of Ofgem's "Energy price cap explained" page and are listed with sources in `config/energy_prices.csv`.
- **Ofgem TDCV high-band values** come from the TDCV review decision of 27 May 2026, table 1 (`electricity_tdcv_high_2023_kwh`, `gas_tdcv_high_2023_kwh` in `config/emission_factors.csv`).
