# Impact of Global Political Events on Vietnamese Petroleum Stock Prices

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Random%20Forest-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-statistical%20tests-8CAAE6?logo=scipy&logoColor=white)

An event study that uses a **machine-learning counterfactual (Random Forest)** to measure how four global geopolitical events affected the share price of **Petrolimex (HOSE: PLX)**, Vietnam's largest petroleum distributor. The model learns how PLX normally moves with oil prices, the exchange rate and the stock market, predicts what the price "should" have been around each event, and tests whether the gap between actual and predicted price is statistically significant.

![Actual vs counterfactual PLX price](images/actual_vs_counterfactual.png)

---

## Table of Contents

- [Key Findings](#key-findings)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Results](#results)
- [Statistical Tests](#statistical-tests)
- [Limitations](#limitations)
- [Repository Structure](#repository-structure)
- [How to Run](#how-to-run)
- [Author](#author)

---

## Key Findings

- **Oil-shock events pushed PLX above its counterfactual:** over the 10-day window PLX traded on average 8% above the model price around the start of the Russia-Ukraine war (2022) and 10% above it around the Iran / Strait of Hormuz escalation (2026).
- **The US tariff shock pushed PLX below its counterfactual**, on average 15% under the model price, the largest and most consistent effect.
- **The OPEC+ production cut had no measurable effect**, consistent with the decision being largely priced in.
- **Significance depends on the test.** Classic t-tests flag three of the four events. A stricter placebo test on ~340 dates without events shows that this method also produces large gaps by chance, and only the tariff shock comes close to the 5% level. I report all three tests so the strength of the evidence is transparent.

## Dataset

| Property | Value |
|---|---|
| Frequency | Daily, trading days (weekends removed) |
| Period | January 2021 - April 2026 (1,390 rows) |
| File | `data/PLX_data.xlsx` |
| Target | `PLX` - Petrolimex closing price (thousand VND) |
| Features | `USD/VND` - exchange rate |
| | `Brent` - Brent crude oil price (USD/barrel) |
| | `VNIndex` - VN-Index, the main Vietnamese stock index |

## Methodology

**1. Data preparation.** Load daily data, remove weekends (the Vietnamese stock market is closed on Saturday and Sunday), standardise column names. Weekday public holidays carry the previous close.

**2. Events**

| # | Date | Event |
|---|---|---|
| 1 | 2022-02-24 | Russia-Ukraine war begins |
| 2 | 2023-04-03 | OPEC+ announces voluntary production cuts |
| 3 | 2025-04-02 | US "Liberation Day" import tariffs |
| 4 | 2026-03-02 | Iran / Strait of Hormuz escalation (fighting began 28 Feb 2026; 2 Mar is the first full trading session) |

**3. Time-based train/test split (no data leakage).** Windows are in trading days relative to the event (day 0):

- **Train:** 100 trading days ending at least 10 calendar days before the event (roughly day -110 to day -10), so the model only learns "normal" behaviour.
- **Buffer:** the ~10 days right before the event are excluded to avoid anticipation effects.
- **Test (event window):** 10 trading days, day -2 to day +7.

**4. Random Forest with time-series Grid Search.** A separate `RandomForestRegressor` is tuned for each event with `GridSearchCV` and **`TimeSeriesSplit` (5 folds)**, so every validation fold lies after its training fold. Grid: `n_estimators` = [50, 100, 200], `max_depth` = [5, 10, 20, None], `min_samples_split` = [2, 5, 10]; criterion: mean squared error.

**5. Abnormal price (AP) and cumulative abnormal price (CAP).** The model predicts a price level, so the gap is measured in price:

```
AP_t   = P_t(actual) - P_t(predicted)          (thousand VND)
AP%_t  = AP_t / P_t(predicted) * 100           (comparable across events)
CAP    = sum of AP_t over day -2 .. day +7
```

`AP > 0` means PLX traded above its counterfactual, `AP < 0` below it.

**6. Significance tests** (see [Statistical Tests](#statistical-tests)): t-test on daily AP, standardised CAP using out-of-sample model error, and a placebo test.

## Results

### Model fit

| Event | Best parameters (trees, depth, min split) | R² train | CV RMSE | Out-of-fold σ |
|---|---|---|---|---|
| Russia-Ukraine | 50, 5, 2 | 0.935 | 2.05 | 1.91 |
| OPEC+ cut | 100, 20, 2 | 0.963 | 3.68 | 2.49 |
| US tariffs | 50, 5, 10 | 0.850 | 2.13 | 2.01 |
| Iran / Hormuz | 200, 5, 10 | 0.972 | 8.79 | 7.40 |

In-sample R² is high for all models, but the cross-validated error is 3-5 times larger than the in-sample error. The out-of-fold σ is the honest measure of model error and is used in Test B.

### Cumulative abnormal price

| Event | CAP (thousand VND) | Mean daily AP % | Direction |
|---|---|---|---|
| Russia-Ukraine | +40.57 | +8.0% | Positive |
| OPEC+ cut | -1.05 | -0.3% | None |
| US tariffs | -60.98 | -14.9% | Negative |
| Iran / Hormuz | +53.07 | +10.0% | Positive |

![Cumulative abnormal price](images/cumulative_abnormal_price.png)

**Interpretation**

- **Oil shocks (Russia-Ukraine, Iran).** Petrolimex is a fuel importer and distributor, not an oil producer, and Vietnam imports far more crude oil and fuel than it exports, so the positive reaction does not come from export revenue. The more likely channel is investor sentiment: markets tend to buy energy stocks during oil spikes and expect gains on fuel inventory bought at lower prices. Reported results did not confirm this (Petrolimex's profit fell in Q1 2022 and it reported a loss in Q1 2026), which fits the short-lived reaction: in the Iran window the gap closes by day +6.
- **OPEC+ cut.** No measurable effect. The cut was a smaller, partly expected oil-price move.
- **US tariffs.** Not an oil event, but the strongest effect: a global risk-off shock hit Vietnamese equities broadly, and PLX fell far below what oil, FX and the index level implied.

## Statistical Tests

| Event | p (A) t-test on daily AP | p (B) standardised CAP | p (C) placebo test |
|---|---|---|---|
| Russia-Ukraine | 6.2 × 10⁻⁸ | 8.7 × 10⁻⁵ | 0.20 |
| OPEC+ cut | 0.58 | 0.90 | 0.91 |
| US tariffs | 5.0 × 10⁻⁵ | 5.1 × 10⁻⁶ | 0.07 |
| Iran / Hormuz | 0.018 | 0.050 | 0.15 |

- **Test A - one-sample t-test on the 10 daily AP values** (H₀: mean AP = 0, df = 9). Simple, but it treats the 10 days as independent, while price gaps persist from day to day, so p-values are too small.
- **Test B - standardised CAP:** `z = CAP / (σ_oof * √10)`, where σ_oof is the standard deviation of the model's out-of-fold errors on normal days (TimeSeriesSplit). It asks whether the 10-day gap is larger than ordinary forecast error.
- **Test C - placebo test:** the same pipeline is run on 338 dates with no known event (every 3rd trading day, at least 30 trading days from all four events). The p-value is the share of placebo dates whose |CAP%| is at least as large as the event's. It makes no independence or normality assumption. For speed, the placebo runs use one fixed configuration (50 trees, depth 5) and the events are re-scored with the same configuration.

![Placebo test](images/placebo_test.png)

The placebo distribution is wide: on ordinary dates the counterfactual is often off by 100% or more cumulatively over 10 days. This says as much about the method as about the events, and it is the main reason the conclusions are stated cautiously.

*An earlier version of this project also ran a t-test on the CAR series. That test was removed: CAR values are running totals of the same 10 numbers, so they are strongly dependent and the test has no valid interpretation.*

## Limitations

- **Random Forest cannot extrapolate.** Trees predict only within the range of prices seen in training and treat feature values beyond the training range like its edge. Around three of the four events Brent moved outside its training range (6-8 of 10 days), so the counterfactual goes almost flat; for the Iran escalation it sits at 56.15 on 7 of 10 days. Part of the CAP is the gap between a moving price and a frozen prediction.
- **Same-day VN-Index as a feature.** The index itself reacts to the event, so the counterfactual partly absorbs the event (e.g. the one-day drop of the Iran counterfactual to 44.5 on 9 March 2026).
- **Price levels, not returns.** AP and CAP are price gaps, not abnormal returns as in a classic event study, and price-level errors are autocorrelated.
- **Short windows and few features.** 10 test days per event, three explanatory variables; news, earnings and policy changes (e.g. domestic fuel price adjustments) are not modelled.

**Next steps:** model daily returns with lagged features, compare with a classic market-model event study, XGBoost and neural networks, extend to other petroleum stocks (PV OIL, BSR) and more events.

## Repository Structure

```
├── PLX_event_study.ipynb        # full analysis, executed with outputs
├── data/
│   └── PLX_data.xlsx            # daily PLX, USD/VND, Brent, VN-Index (2021-2026)
├── images/                      # charts generated by the notebook
├── docs/
│   └── PLX_event_study_paper_RU.pdf   # original paper (in Russian)
├── requirements.txt
└── README.md
```

The paper in `docs/` is the original Russian-language write-up. The notebook is the up-to-date version: it adds the Grid Search implementation, the renamed AP/CAP metrics, the standardised CAP and placebo tests, and the corrected interpretation of the oil-shock channel, so some numbers differ slightly from the paper.

## How to Run

```bash
git clone https://github.com/trieusonovich/Project-impact-of-political-events-on-the-stock-price-of-the-largest-petroleum-company-in-Vietnam.git
cd Project-impact-of-political-events-on-the-stock-price-of-the-largest-petroleum-company-in-Vietnam
pip install -r requirements.txt
jupyter notebook PLX_event_study.ipynb
```

Run all cells from the repository root (the notebook reads `data/PLX_data.xlsx` and writes charts to `images/`). A full run takes about one minute, most of it the placebo test.

## Author

**Nguyen Dinh Trieu**
Economics (Analytical Economics and Econometrics)

trieu31072004@gmail.com
