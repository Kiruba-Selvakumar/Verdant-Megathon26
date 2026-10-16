# FR2 categorisation evaluation

Generated 2026-10-11 by `python -m src.categorisation.evaluate --split val` on `data/raw`. Model `fr2_tfidf_lr_v2`.

Trained on 2,240,940 transactions of train-split customers, excluding 14 held-out brands (BIRMINGHAM, BP, BRISTOL, CAR, EDF, LIVERPOOL, LONDON, OVO, PRET, SHELL, STAGECOACH, TESCO, VIRGIN, WICKES). Scored on 736,485 transactions of `val` customers.

## Headline: macro-F1 / accuracy

| Transactions | n | Rules baseline | Model only | Final (rules + model) |
|---|---|---|---|---|
| all | 736,485 | 100.0% / 100.0% | 92.7% / 95.7% | 100.0% / 100.0% |
| seen brands | 485,238 | 100.0% / 100.0% | 100.0% / 100.0% | 100.0% / 100.0% |
| unseen brands | 251,247 | 100.0% / 100.0% | 65.5% / 87.3% | 100.0% / 100.0% |

Seen brands approximate a transaction-level split; unseen brands are the honest test (D4).

## Per-class F1 (all transactions)

| Category | Support | Rules | Model | Final |
|---|---|---|---|---|
| Fuel | 61,805 | 100.0% | 85.8% | 100.0% |
| Electricity | 13,076 | 100.0% | 99.5% | 100.0% |
| Gas | 9,300 | 100.0% | 100.0% | 100.0% |
| Public Transport | 91,620 | 100.0% | 99.7% | 100.0% |
| Home Improvement | 9,106 | 100.0% | 85.5% | 100.0% |
| Automotive | 25,501 | 100.0% | 77.7% | 100.0% |
| Utilities | 77,603 | 100.0% | 96.0% | 100.0% |
| Other | 448,474 | 100.0% | 97.4% | 100.0% |

## Boundary cases (accuracy)

| Slice | n | Rules | Model | Final |
|---|---|---|---|---|
| missing MCC | 57,507 | 100.0% | 74.5% | 100.0% |
| EV charging | 3,161 | 100.0% | 100.0% | 100.0% |
| fuel-station shop purchases | 13,079 | 100.0% | 0.0% | 100.0% |
| energy-supplier bills | 32,003 | 100.0% | 99.6% | 100.0% |
| dual-fuel bills | 9,627 | 100.0% | 100.0% | 100.0% |

## Confusion matrix, final categoriser (all)

Rows are the true category, columns the predicted one.

| true \ pred | Fuel | Electricity | Gas | Public Transport | Home Improvement | Automotive | Utilities | Other |
|---|---|---|---|---|---|---|---|---|
| **Fuel** | 61805 | · | · | · | · | · | · | · |
| **Electricity** | · | 13076 | · | · | · | · | · | · |
| **Gas** | · | · | 9300 | · | · | · | · | · |
| **Public Transport** | · | · | · | 91620 | · | · | · | · |
| **Home Improvement** | · | · | · | · | 9106 | · | · | · |
| **Automotive** | · | · | · | · | · | 25501 | · | · |
| **Utilities** | · | · | · | · | · | · | 77603 | · |
| **Other** | · | · | · | · | · | · | · | 448474 |

## Confusion matrix, final categoriser (unseen brands)

Rows are the true category, columns the predicted one.

| true \ pred | Fuel | Electricity | Gas | Public Transport | Home Improvement | Automotive | Utilities | Other |
|---|---|---|---|---|---|---|---|---|
| **Fuel** | 29445 | · | · | · | · | · | · | · |
| **Electricity** | · | 4473 | · | · | · | · | · | · |
| **Gas** | · | · | · | · | · | · | · | · |
| **Public Transport** | · | · | · | 22912 | · | · | · | · |
| **Home Improvement** | · | · | · | · | 2248 | · | · | · |
| **Automotive** | · | · | · | · | · | 6279 | · | · |
| **Utilities** | · | · | · | · | · | · | 27643 | · |
| **Other** | · | · | · | · | · | · | · | 158247 |

Who decided the final category: rule:MCC_STRONG: 60.8%, model: 20.1%, rule:KEYWORD: 11.5%, rule:FORECOURT_SHOP: 1.8%, rule:ENERGY_ELECTRICITY: 1.8%, rule:ENERGY_DUAL_FUEL: 1.3%, rule:ENERGY_GAS: 1.3%, rule:DEFAULT_OTHER: 1.0%, rule:EV_CHARGING: 0.4%.

## Independent hand-labelled set

105 transactions written by hand, independently of P1's generator, covering the boundary cases (`tests/categorisation/fixtures/hand_labelled_transactions.csv`).

| | Rules | Model | Final |
|---|---|---|---|
| macro-F1 | 99.3% | 61.0% | 100.0% |
| accuracy | 99.0% | 69.5% | 100.0% |

Errors of the final categoriser:

| txn | merchant | description | MCC | true | predicted | decided by | note |
|---|---|---|---|---|---|---|---|
