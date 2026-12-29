# Model Registry

Updated: 2026-12-30.

## Ridge Target B / H20
- Repository: pipeline.
- Role: primary cross-sectional stock selector candidate.
- Estimator: StandardScaler + Ridge(alpha=1000), refit each signal run.
- Target: forward H20 cross-sectional percentile/rank outcome.
- Training: complete-case labels whose H20 endpoint is strictly earlier than the signal date.
- Output: predicted cross-sectional percentile; TOP10 ranking.
- Evidence: Stage 5 H20 inference passed on 1,904 paired OOS dates; mean Top-10-lift advantage +0.016532 rank units, HAC 95% CI [+0.007933, +0.025130], Holm p=0.00301871.
- Economic evidence: direct historical TOP10 path test, 2016-01-13 to 2024-10-10, 10 bps per side: CAGR 17.59%, vol 17.37%, Sharpe 1.0203, MDD -31.61%. No dividend reinvestment, tax, impact or capacity model.
- Current tool: 2026-12-29 signal HEALTHY; historical evidence COMPLETE but last paired date 2026-11-11. Recent trailing 63/126 absolute lift negative for Ridge and RS, Ridge less negative.
- Allowed: relative cross-sectional ranking.
- Not allowed: expected return, price target, profit probability, market direction, calibrated confidence or position size.
- Status: supported research candidate; not automatic live promotion.

## RS 240/60
- Repository: pipeline.
- Role: frozen comparator and separate reference signal.
- Status: benchmark/reference, not an alpha score to blend with Ridge.
- Scores are not on the same semantic scale as Ridge.

## CatBoost RS + GARCH sizing
- Repository: research.
- Role: historical selector plus volatility sizing.
- Result: failed 2024-01-30 to 2026-10-31 VAL. RS CAGR -13.78%; RS+GARCH CAGR -13.42%; negative Sharpe and severe drawdown.
- Status: historical negative result. Do not revive from IS performance alone.

## Other sizing / regime models
- Repository: research/regime_model/.
- Includes GARCH, linear, target-volatility and regime-based sizing.
- Status: not an accepted sizing layer for Ridge.

## MBB + quantile bridge
- Repository: generative-agent.
- Role: multivariate joint path generator.
- Status: validation in progress; Test 1 real-data WF pending.
- Not a stock selector or market-timing overlay.

## Unconditional MBB
- Repository: generative-agent.
- Role: unconditional multivariate bootstrap control.
- Status: implemented; 17 synthetic tests green; predictive value not yet established.

## Volatility-state / tail EDA
- Repository: generative-agent.
- Role: descriptive risk-scale and tail analysis.
- Status: descriptive only. Not calibrated forward probabilities.

## Combination rules
1. Do not average Ridge and RS scores.
2. Ridge may be primary selector; RS remains comparator/reference.
3. Do not add GARCH/regime/volatility/generator overlays without evidence of incremental value for the intended strategy.
4. Do not use the generative path engine as stock alpha.
5. Do not translate Ridge rank scores into return forecasts or weights.
6. Preserve model version, signal date, data vintage and evidence status.
