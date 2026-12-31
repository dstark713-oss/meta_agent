# Evidence Standard

## Why this exists

Financial research often mixes six different things: descriptive facts, statistical association, out-of-sample prediction, economic value, portfolio-path behavior and operational feasibility. They are not equivalent.

## Evidence classes

| Class | Meaning | Example | What it does not prove |
|---|---|---|---|
| D0: descriptive | Historical distribution or co-movement | Volatility clusters; drawdowns | Future predictability |
| D1: inferential | Statistical evidence for a defined effect | HAC interval for a paired lift | Economic profitability |
| D2: predictive | Chronological point-in-time forecast improvement | Better sealed CRPS / quantile loss | Profitable allocation |
| D3: portfolio | Improvement in a portfolio path after costs | Lower ES or better utility net of costs | Live robustness |
| D4: operational | Feasible after liquidity, impact, borrow, custody and execution constraints | Capacity-tested live-like simulation | Future performance |
| D5: adopted | Explicit strategic decision by owner / Meta Agent | Current model sleeve configuration | Proof that the decision is optimal |

A result can be strong at one level and weak at another. Ridge has selector evidence and a historical portfolio-path test, but no live validation. Generative Agent's volatility-state work is descriptive; it is not a calibrated forecast. A risk-sizing overlay that reduces MDD but also damages Sharpe is a trade-off, not an unconditional improvement.

## Mandatory questions

1. Was the universe point-in-time, including delisted/disappeared assets?
2. Were all features available at the signal timestamp?
3. Were labels matured and purged from overlapping horizons?
4. Was the validation chronology frozen before seeing the result?
5. Were multiple testing and model selection accounted for?
6. Were overlapping observations handled with dependence-aware uncertainty?
7. Are costs, spread, slippage, impact, turnover, taxes and capacity represented?
8. Are dividends, funding, collateral yield, borrow and cash carry represented consistently?
9. Does the result survive alternative periods, entry dates, benchmarks and negative controls?
10. Is the measured output the same thing that the strategy will actually consume?

## Risk measurement

- Volatility measures dispersion, not the full loss distribution.
- VaR is a quantile threshold; Expected Shortfall / CVaR describes average loss beyond that threshold under a specified convention.
- Maximum drawdown is path-dependent and sample-dependent. It is not a tail probability.
- Correlation is an average linear co-movement statistic; it is not a crisis hedge guarantee.
- Tail dependence and conditional co-exceedance need their own estimates and uncertainty.
- A forecast distribution must be evaluated with proper scoring rules and calibration, not judged by a visually plausible fan chart.
- A risk model should be assessed on the portfolio it sizes, not an unrelated benchmark or an old selector.

## Portfolio decision hierarchy

1. Decide what risk budget is tolerable at total-portfolio level.
2. Decide which genuinely distinct return streams are supported.
3. Estimate risk and dependence using point-in-time data.
4. Allocate risk / exposure with robust, constrained rules.
5. Convert sleeve allocation into instrument-level weights outside Meta Agent.
6. Stress the combined portfolio, including cash and operational risks.
7. Monitor degradation and define review triggers without automatic model switching unless pretested.

## Common traps to reject

- Optimizing Sharpe on the same history used to invent the rule.
- Treating low historical correlation as a permanent hedge.
- Treating lower volatility as automatically better.
- Using a risk model whose response is slower than the shock it is supposed to contain.
- Confusing a 25% exposure multiplier with 25% of total NAV invested.
- Treating cash as riskless and zero-cost when its yield, inflation, currency and access risks matter.
- Treating multiple crypto tokens as diversified asset classes simply because they have different tickers.
- Promoting descriptive full-sample regimes into live state probabilities.
