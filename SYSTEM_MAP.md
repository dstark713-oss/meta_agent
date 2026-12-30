# System Map and Knowledge Inventory

Snapshot: 2026-12-30. Source branches inspected: main.

## Repository topology
- meta_agent: strategy architecture, model-level capital allocation and research direction.
- research: historical MOEX stock-selection / GARCH experiment.
- pipeline: current RS and Ridge cross-sectional stock selector.
- generative-agent: multi-asset scenario generation and distribution research.

These are complementary repositories, not successive versions of one codebase.

## research
Repository: https://github.com/dstark713-oss/research

Entry points: README.md, daily_reports.md, rs_model/, regime_model/, freeze_model/, final_tests/val/reports/val_report.md, hardcore_tests/.

The historical system used CatBoostRegressor to rank 185 MOEX ordinary shares by future 20-session excess return, selecting TOP10 and rebalancing every 20 sessions. GARCH(1,1)-t sized exposure to a 15% volatility target.

The frozen strategy failed VAL from 2024-01-30 to 2026-10-31:
- RS baseline CAGR -13.78%, Sharpe -0.533, MDD -51.40%.
- RS + GARCH CAGR -13.42%, Sharpe -0.857, MDD -42.97%.
It underperformed the reported VAL benchmarks on CAGR and Sharpe. This is a historical negative result. Do not reuse IS metrics as evidence of a working strategy.

## pipeline
Repository: https://github.com/dstark713-oss/pipeline

Scope: RS 240/60 and Ridge Target B / H20.
Key files:
- docs/tools/rs_ru_stocks/README.md
- docs/tools/rs_ru_stocks/latest.md
- docs/research/models/results/stock_picking/LEVEL1_STAGE5_INFERENCE_REVIEW.md
- docs/research/models/RIDGE_H20_PORTFOLIO_TEST_DESIGN_01.md
- docs/research/models/results/stock_picking/RIDGE_H20_PORTFOLIO_TEST_REPORT.md
- docs/research/models/results/stock_picking/RIDGE_TOPN_EXPOSURE_SENSITIVITY_REPORT.md
- docs/research/RESEARCH_JOURNAL.md
- scripts/experiments/stock_picking/
- scripts/tools/01_rs_ru_stocks/

Ridge estimates a cross-sectional percentile/rank target, not absolute return. It is refit using only matured H20 labels. Its score is not a price target, profit probability or sizing input. RS and Ridge scores have different meanings and must not be averaged.

Stage 5 inference, 1,904 paired OOS dates from wf1–wf4, excluding the previously inspected final lockbox:
- H20 mean paired Top-10-lift advantage over RS: +0.016532 on the 0–1 rank scale.
- HAC(299) 95% CI: [+0.007933, +0.025130].
- Holm-adjusted p: 0.00301871.
- Positive chronological folds: 4/4; leave-one-fold-out estimates positive.
H60 did not pass the multiplicity-adjusted gate. No feature family passed the separate 72-test corrected gate.

Direct historical TOP10 portfolio-path test, 2016-01-13 to 2024-10-10, at 10 bps per side: CAGR 17.59%, annualized volatility 17.37%, Sharpe 1.0203, MDD -31.61%. This is evidence for one historical implementation, not live proof. Cash dividends were not reinvested; taxes, market impact and capacity were not modeled.

### TOP-N × exposure sensitivity
The fixed sensitivity test compared TOP5/TOP10 at exposure fractions 0.25/0.50/0.75/1.00 on the same 1,904 OOS dates, using 10 bps per side and the same 20-session overlapping-vintage mechanics. TOP10 outperformed TOP5 on CAGR, Sharpe, volatility and MDD at all four tested exposure fractions.

At TOP10 × exposure_fraction=0.25:
- CAGR 4.50%; annualized volatility 4.29%; Sharpe 1.0483.
- MDD -8.79%; daily CVaR95 -0.65%.
- Mean gross exposure 21.60%; mean cash 78.40%; annualized turnover 1.7971.

The 0.50 setting approximately doubles CAGR, volatility and MDD (CAGR 8.96%, vol 8.61%, MDD -17.00%) while Sharpe is marginally lower (1.0390). Meta Agent therefore adopted 0.25 as the conservative working setting and retained 0.50 as a conditional upper bound. Exposure fraction scales each daily vintage's normal NAV/20 allocation; it is not an exact continuously invested 25% NAV share.

Residual capital is intended for SBMM. The sensitivity test left residual capital in zero-yield cash and did not model SBMM. The combined Ridge+SBMM path and drawdown remain unknown. The previously inspected OOS folds are not untouched independent confirmation or live validation.

Latest signal report is dated 2026-12-29:
- RS and Ridge current signals HEALTHY.
- Historical OOS evidence COMPLETE, 2,434 paired dates including a previously inspected final_lockbox.
- Latest paired OOS date 2026-11-11, 48 calendar days old.
- Trailing 63/126-date absolute lift is negative for both Ridge and RS, although Ridge is less negative.
HEALTHY describes current signal construction checks. COMPLETE means fold coverage, not fresh independent confirmation.

## generative-agent
Repository: https://github.com/dstark713-oss/generative-agent

Entry points: README.md, llm_memory/system/CHARTER.md, llm_memory/system/STATE.md, llm_memory/research/AGENT.md, docs/JOURNAL.md, docs/research/GENERATOR_VALIDATION_MODEL_SELECTION.md, docs/research/REGIMES_TAILS_REPORT.md, docs/research/REGIMES_TAILS_SYNTHESIS.md.

The Joint Future Generator creates coherent multivariate paths from one validated Probability Input JSON. It is not a stock selector or autonomous portfolio optimizer.

Research status:
- EDA and PIT panel stages complete.
- Regimes/tails findings are descriptive. Retrospective full-sample states, overlapping forward returns and sparse joint-tail cells prevent calibrated probability claims.
- Stage 4 Pass A: UNRESOLVED.
- Unconditional MBB control implemented; 17 synthetic tests owner-confirmed green.
- Test 1 real-data WF runner implemented to compare MBB + quantile bridge with plain unconditional MBB using identical raw paths and past-only archives.
- Actual local-data Test 1 run and report pending owner-side execution.
- Test 2 compares a point-in-time feature-conditioned generator with the best unconditional candidate.
- Test 3 permits one audited remediation and one sealed confirmation.
- FHS belongs to a separate future model-selection path.

The generator is a separate distribution/path layer. It is not current stock alpha or a validated Ridge overlay.

## Cross-repository model taxonomy

| Model | Repository | Job | Status |
|---|---|---|---|
| CatBoost RS | research | Historical cross-sectional selector | Failed VAL |
| GARCH(1,1)-t sizing | research | Old RS exposure sizing | Did not rescue VAL |
| RS 240/60 | pipeline | Comparator / degradation control | Diagnostic only |
| Ridge Target B / H20 | pipeline | Primary cross-sectional selector | TOP10 × 0.25 adopted; 0.50 conditional ceiling |
| RV/EWMA/state EDA | generative-agent | Descriptive risk/tail context | Descriptive only |
| MBB + quantile bridge | generative-agent | Multivariate path generation | Validation in progress |
| Unconditional MBB | generative-agent | Generator control baseline | Implemented; Test 1 pending |

## Authority
Meta Agent writes only to meta_agent and owns model architecture, model-level capital allocation and research priorities. Research Agent owns research execution. Pipeline owns selector research/tooling. Generative Agent owns generator research. Portfolio Agent and owner retain instrument-level portfolio construction and execution.
