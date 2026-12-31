# Internal Research Ledger

**Sources:** `dstark713-oss/research`, `dstark713-oss/pipeline`, `dstark713-oss/generative-agent`. All are read-only to Meta Agent. This file summarizes reports visible in those repositories as of 2026-12-31.

## 1. Russian equity selection and portfolio path

### Legacy RS research — `research`

The repository contains:
- RS cross-sectional ranking and walk-forward tests.
- GARCH, linear, target-volatility and regime-based sizing experiments.
- Stress tests for costs, slippage, annual concentration, survivorship, concentration, Monte Carlo drawdown, crash shocks, entry-date sensitivity, random-signal controls, liquidity, execution delay, benchmark comparison, cash carry and volume filters.
- Separate audits for leakage, target purging, universe survivorship, concentration and independent rebuilds.

The historical stress summary is especially informative because it records failure modes, not just headline returns:
- Baseline reported CAGR 28.30%, Sharpe 1.645 and MDD -31.99% in that historical test.
- Extra 30 bps per side reduced CAGR to 22.86%; 50 bps slippage reduced it to 15.38%.
- Results were concentrated in 2020 (+55.6%) and 2023 (+63.9%); 2022 was negative (-11.97%, Sharpe -0.622).
- Restricting to the top 25 by volume reduced Sharpe to 0.90 versus 1.645 baseline; top 75/100 retained materially better results. This is a warning that the signal's apparent edge relied on less-liquid names.
- A synthetic one-day -40% shock produced MDD -53.48%; GARCH did not prevent the immediate shock.
- Monte Carlo worst observed MDD was about -49.3%.
- The report's survivorship stress used an external-market haircut, not a measured point-in-time MOEX survivorship correction. It must not be described as a direct estimate of MOEX survivorship bias.

**Risk sizing was not a free improvement:**
- Target-vol sizing: Sharpe 1.464 → 1.386; MDD -32.34% → -24.82%.
- GARCH sizing: Sharpe 1.504 → 1.385; MDD -32.34% → -26.05%.
- Linear sizing: Sharpe 1.423 → 1.212; MDD almost unchanged (-32.34% → -32.49%).
- Regime sizing: Sharpe 1.464 → 1.076; MDD -32.34% → -24.27%.
- A decomposition found regime multiplier alone did not improve Sharpe versus baseline; the combination with target vol was marginally better than target vol alone in that particular IS decomposition. This is not sufficient to generalize or port the rule to Ridge.

A later VAL result recorded in Meta Agent's registry found the CatBoost RS + GARCH strategy failed in the 2024-01-30 to 2026-10-31 validation period: both RS and RS+GARCH had negative CAGR and severe drawdown. Do not resurrect it on the basis of in-sample results.

### Current stock selector — `pipeline`

Ridge Target B / H20 is the current primary selector:
- StandardScaler + Ridge(alpha=1000), refit each signal run.
- Target is a forward H20 cross-sectional percentile/rank outcome.
- Labels are complete-case and matured strictly before signal date.
- Output is a relative cross-sectional rank, not expected return, price target, profit probability or calibrated confidence.

Stage 5 inference:
- 1,904 paired OOS dates.
- Mean Top-10-lift advantage over frozen RS: +0.016532 rank units.
- HAC(299) 95% CI [+0.007933, +0.025130].
- Holm-adjusted p = 0.00301871.
- Positive chronological folds: 4/4.

Direct Ridge TOP10 portfolio-path test (2016-01-13 to 2024-10-10; final lockbox excluded; 10 bps per side):
- CAGR 17.59%; annualized volatility 17.37%; Sharpe 1.0203; MDD -31.61%.
- Worst 20-session return -27.71%; worst 60-session return -28.30%.
- These are historical path results, not live validation. Adjusted prices did not reinvest cash dividends; taxes, market impact and capacity were not modeled.

Fixed TOP-N/exposure sensitivity:
- TOP10 beat TOP5 at each tested exposure fraction.
- TOP10 × 0.25: CAGR 4.50%, vol 4.29%, Sharpe 1.0483, MDD -8.79%, mean gross exposure 21.60%, mean cash 78.40%.
- TOP10 × 0.50: CAGR 8.96%, vol 8.61%, Sharpe 1.0390, MDD -17.00%.
- TOP10 × 0.75: CAGR 13.34%, vol 12.99%, Sharpe 1.0296, MDD -24.65%.
- TOP10 × 1.00: CAGR 17.59%, vol 17.37%, Sharpe 1.0203, MDD -31.61%.
- Exposure fraction scales each vintage's normal NAV/20 allocation. It is not a fixed fraction of NAV continuously invested.
- Residual cash in the test had zero yield. It did not test a combined Ridge + SBMM portfolio.

Current adopted architecture remains Ridge TOP10 × 0.25, 0.50 as conditional upper bound, RS as a comparator/degradation control only, and residual capital intended for SBMM. This is an adopted working configuration, not a live-validated optimum.

### RS 240/60 falsification

The RS selector research uses point-in-time TOP50 membership at formation, selects TOP10 using 240-session cumulative log-return relative to the contemporaneous cohort median, and measures the next 60 source-session relative outcome. It includes matched-random TOP10, bottom-10 placebo, concentration diagnostics and dependence-aware inference. The result is historical selector evidence, not standalone alpha or a ready-to-trade strategy. The universe is liquidity-selected; adjusted prices are not total-return series; no costs, slippage, capacity or live execution are included.

## 2. Risk model lessons from our own experiments

The most important internal result is not “GARCH works” or “regimes work”. It is that risk overlays have to be judged against the actual strategy and objective.

On the legacy RS path, several overlays lowered MDD but also lowered CAGR and Sharpe. GARCH is reactive: a sudden gap or crash arrives before a volatility estimate can scale down. A smooth target-vol rule is not automatically a better investor outcome if the return sacrificed is too large.

Therefore:
- Do not transfer legacy RS sizing results to Ridge without a Ridge-specific paired test.
- Do not assume a lower MDD is a superior portfolio without a stated utility/risk budget.
- Do not use GARCH as crash insurance.
- Do not treat retrospective regime labels as live filters.
- Preserve cash yield and its risk as part of the full portfolio.

## 3. Generative Agent — market distribution and path research

### Regimes and tails

The six-series descriptive work covers IMOEX, MCFTR, GLDRUB, CNYRUB, RGBI and RGBITR. It finds:
- At 5 sessions, observed crossing frequencies of unconditional q05/q95 thresholds rise monotonically from low to extreme starting-volatility state in all six series.
- Both left and right tails become more frequent. High volatility is information about scale/tail exposure, not return direction.
- The gradient is instrument-specific and directionally asymmetric.
- At 20 sessions results are mixed; at 60/240 sessions they are heterogeneous and should not be turned into universal rules.
- Adjacent 20-day rolling-vol observations share 19/20 returns; short-lag state persistence is mechanically inflated.
- Joint-tail cells are sparse; current estimates are not adequate for copula or joint-crash calibration.
- State thresholds are full-sample retrospective, not point-in-time live boundaries.

### Scenario generator

The real-data WF Test 1 compared plain moving-block bootstrap (MBB) paths with the same paths transformed by a quantile bridge:
- 4, series: MCFTR, RGBITR, CNY/RUB and RUB gold.
- 247 eligible forecast origins: 149 development, 48 purged, 50 sealed.
- 20,000 paths per origin; point-in-time empirical archives.
- In the sealed sample, the quantile bridge did not demonstrate robust improvement over plain MBB; primary marginal and joint scores generally did not support promoting the bridge.
- This is a forecast-distribution comparison, not a portfolio strategy test. It does not show that the generator improves allocation or drawdown.

Test 2 and later audit reports should be treated as separate evidence records and not inferred from Test 1. The generator remains a distinct distribution/path research layer, not a stock selector or autonomous allocator.

## 4. Repository links

- [research](https://github.com/dstark713-oss/research)
- [pipeline](https://github.com/dstark713-oss/pipeline)
- [generative-agent](https://github.com/dstark713-oss/generative-agent)
- [RS stress summary](https://github.com/dstark713-oss/research/blob/main/hardcore_tests/stress_on_is/reports/summary.md)
- [Ridge portfolio test](https://github.com/dstark713-oss/pipeline/blob/main/docs/research/models/results/stock_picking/RIDGE_H20_PORTFOLIO_TEST_REPORT.md)
- [Ridge exposure sensitivity](https://github.com/dstark713-oss/pipeline/blob/main/docs/research/models/results/stock_picking/RIDGE_TOPN_EXPOSURE_SENSITIVITY_REPORT.md)
- [RS selector falsification](https://github.com/dstark713-oss/pipeline/blob/main/docs/research/models/results/rs_selector/RS_SELECTOR_FALSIFICATION_REPORT.md)
- [Regimes/tails synthesis](https://github.com/dstark713-oss/generative-agent/blob/main/docs/research/REGIMES_TAILS_SYNTHESIS.md)
- [Generator WF Test 1](https://github.com/dstark713-oss/generative-agent/blob/main/docs/research/GENERATOR_WF_TEST1_REPORT.md)
