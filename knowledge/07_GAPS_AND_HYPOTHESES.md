# Knowledge Gaps and Research Hypotheses

This file is a map of unknowns, not an instruction to interrupt active research. Research Agent owns experiment design and execution. Meta Agent only prioritizes a new question after active work closes.

## 1. Missing cross-market evidence

Our internal empirical work is overwhelmingly Russian-market focused. We do not yet have a comparable, survivorship-aware and cost-aware portfolio study spanning:
- MOEX / Russian government bonds / RUB cash-like instruments;
- S&P 500 and Nasdaq-100;
- BTC, ETH, SOL, TRX and XRP.

Therefore, do not transfer RU model parameters or drawdown assumptions to US equities or crypto. The asset universes, market hours, fees, currency, liquidity and market structure differ.

## 2. Candidate knowledge gaps

### A. Cross-asset dependence through crises
Question: how do conditional correlations and tail dependence change across calm, inflation/rate shocks, liquidity shocks, geopolitical events and crypto-specific failures?
Need: synchronized total-return series, consistent cutoffs, event windows, block/episode inference, and out-of-sample monitoring.

### B. Portfolio allocation robustness
Question: do constrained 1/N, inverse volatility, minimum variance, risk parity, volatility-managed and CVaR/ES-budgeted allocations beat simple baselines out of sample?
Need: same investable universe, same rebalance dates, same costs, point-in-time inputs, parameter stability and turnover reporting.

### C. Cash / money-market sleeve
Question: what is the actual risk-adjusted contribution of Russian money-market funds / short-duration instruments when combined with risky sleeves?
Need: NAV series, yield accrual, settlement, liquidity, stress drawdown, taxes/fees and synchronized portfolio path.

### D. Crypto asset-specific portfolio contribution
Question: do SOL, TRX and XRP add incremental diversification after synchronization, delistings, liquidity, venue and tail-dependence controls?
Need: timestamp alignment, token lifecycle, stablecoin and exchange failure events, spot/perpetual distinction and stress liquidity.

### E. US equity concentration
Question: how much of S&P 500 / Nasdaq-100 risk is explained by common mega-cap, sector, duration and momentum exposures?
Need: point-in-time constituent weights, sector decomposition, concentration metrics, and stress tests.

### F. Risk model utility
Question: can any risk estimator improve the actual utility of Ridge + cash-like residual, not merely reduce realized volatility?
Need: paired Ridge-specific test, explicit utility/risk budget, net returns, tail loss, turnover, drawdown duration and combined sleeve simulation.

## 3. Hypotheses worth keeping falsifiable

1. In high-volatility states, both upside and downside tail frequencies rise; volatility state is primarily a scale descriptor, not a directional forecast. This is supported descriptively for five-session horizons in our RU data, but point-in-time predictive value remains unproven.
2. Crypto correlations and tail dependence rise during systemic stress, so equal weights across tokens may diversify idiosyncratic risk but not eliminate common crypto beta.
3. S&P 500 and Nasdaq-100 should be treated as overlapping equity exposures, not separate independent asset classes.
4. Robust allocation constraints may outperform unconstrained mean-variance optimization out of sample by limiting estimation error and unstable weights.
5. Volatility targeting may improve drawdown or utility only where volatility forecasts are timely and the return premium does not rise proportionally with risk; it can reduce Sharpe when applied to a strategy with a strong but volatile premium.
6. A cash-like sleeve can materially change total portfolio risk/return, but only when its realized return and liquidity are included rather than assumed.

## 4. Explicitly unknown / not yet demonstrated

- A stable long-run optimal allocation across RU, US and crypto assets.
- That any one of BTC, ETH, SOL, TRX or XRP is a dependable hedge for the others.
- That SOL or TRX has a stable, separately identifiable risk premium.
- That historical crypto tail-risk estimates survive current market structure and token survivorship.
- That a GARCH, target-vol or regime overlay improves the current Ridge selector.
- That the MBB/quantile-bridge generator improves portfolio allocation or total-portfolio drawdown.
- That historical index drawdown averages bound future losses.
- That a strategy's in-sample Sharpe or CAGR is stable under future market structure changes.

## 5. Priority rule

Do not start a new cross-market allocation project while an explicitly active research sequence is unresolved. When it closes, choose the next question by expected decision value: which uncertainty, if resolved, could materially change the model architecture or capital allocation?
