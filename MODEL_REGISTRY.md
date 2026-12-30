# Model Registry

Updated: 2026-12-30.

## Ridge Target B / H20
- Repository: pipeline.
- Role: primary cross-sectional stock selector.
- Estimator: StandardScaler + Ridge(alpha=1000), refit each signal run.
- Target: forward H20 cross-sectional percentile/rank outcome.
- Training: complete-case labels whose H20 endpoint is strictly earlier than the signal date.
- Output: predicted cross-sectional percentile; rank eligible names and select TOP10.
- Selector evidence: Stage 5 H20 inference passed on 1,904 paired OOS dates; mean Top-10-lift advantage over frozen RS +0.016532 rank units, HAC 95% CI [+0.007933, +0.025130], Holm p=0.00301871.
- Direct path evidence: TOP10, 2016-01-13 to 2024-10-10, 10 bps per side: CAGR 17.59%, vol 17.37%, Sharpe 1.0203, MDD -31.61%. No dividend reinvestment, tax, impact or capacity model.
- Sensitivity evidence: TOP10 dominates TOP5 on CAGR, Sharpe, volatility and MDD at each tested exposure fraction 0.25/0.50/0.75/1.00.
- Working configuration adopted by Meta Agent: TOP10 × exposure_fraction=0.25. At this setting: CAGR 4.50%, annualized vol 4.29%, Sharpe 1.0483, MDD -8.79%, daily CVaR95 -0.65%, mean gross exposure 21.60%, mean cash weight 78.40%, annualized turnover 1.7971.
- Conditional upper bound: exposure_fraction=0.50, not default. At 0.50: CAGR 8.96%, annualized vol 8.61%, Sharpe 1.0390, MDD -17.00%, mean gross exposure 43.10%, mean cash 56.90%.
- Reason for 0.25 default: the tested 0.50 setting roughly doubles CAGR but also roughly doubles volatility and drawdown, while Sharpe is marginally lower. Given the stated priority of containing drawdown, the lower setting is the more defensible starting point.
- Exposure fraction scales each daily vintage's normal NAV/20 allocation. It is not an exact statement that 25% of NAV is continuously invested in shares.
- Residual capital is intended for the SBMM sleeve. The sensitivity experiment left residual capital in zero-yield cash; SBMM yield and combined portfolio drawdown were not modeled.
- Current tool: 2026-12-29 signal HEALTHY; historical evidence COMPLETE but last paired date 2026-11-11. Recent trailing 63/126 absolute lift negative for Ridge and RS, Ridge less negative.
- Allowed: relative cross-sectional ranking and the adopted model-level exposure multiplier.
- Not allowed: expected return, price target, profit probability, market direction, calibrated confidence or deriving individual position weights from the Ridge score.
- Status: adopted strategic working configuration, supported by historical research but not live-validated.

## RS 240/60
- Repository: pipeline.
- Role: frozen comparator and degradation-control reference.
- Status: no working capital allocation; does not form positions or change Ridge weights.
- Monitor relative Ridge-versus-RS selector performance as a diagnostic. A deterioration is a review trigger, not an automatic switch or blending rule.
- Scores are not on the same semantic scale as Ridge and must not be averaged.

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
2. Ridge is the primary selector; RS remains comparator/degradation control.
3. Do not add GARCH/regime/volatility/generator overlays without evidence of incremental value for the intended strategy.
4. Do not use the generative path engine as stock alpha.
5. Do not translate Ridge rank scores into return forecasts or individual position weights.
6. Preserve model version, signal date, data vintage and evidence status.
