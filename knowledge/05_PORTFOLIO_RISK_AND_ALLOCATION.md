# Portfolio Risk Management and Asset Allocation

This document focuses on portfolio construction and risk, not price direction.

## 1. Diversification is a property of joint returns, not asset count

Adding tickers only helps when they contribute sufficiently distinct return and risk drivers. Correlations are time-varying; average correlation can conceal crisis dependence. A useful hierarchy is:
- marginal volatility and tail behavior;
- conditional correlations / covariance;
- downside and tail dependence;
- contribution to portfolio volatility and Expected Shortfall;
- behavior under named stress episodes;
- liquidity and ability to rebalance in those episodes.

For Russia, domestic sector diversification cannot remove country risk. For US equities, S&P 500 plus Nasdaq-100 contains substantial overlap. For crypto, five tokens can remain one crowded risk complex.

## 2. Mean-variance optimization and estimation error

Mean-variance optimization is highly sensitive to expected-return estimates. DeMiguel, Garlappi and Uppal (2009) compared 14 allocation models across seven datasets and found none consistently beat naive 1/N out of sample on Sharpe, certainty-equivalent return or turnover. Their analysis highlights how estimation error can overwhelm the theoretical benefit of optimization.

Practical implications:
- Do not optimize dozens of unstable expected-return estimates.
- Shrink means and covariance estimates.
- Use constraints and regularization to avoid extreme weights.
- Compare every optimizer to equal weight, inverse volatility, minimum variance and simple risk-budget baselines.
- Evaluate turnover and out-of-sample stability, not only in-sample objective value.

A robust optimizer is not the one with the most sophisticated solver; it is the one whose weights remain useful when estimates are wrong.

## 3. Volatility management

Moreira and Muir (2017) show that portfolios scaled down when recent variance is high can improve factor Sharpe ratios and investor utility in several US equity factors and currency carry. Their mechanism is that volatility changes are not offset one-for-one by expected returns.

But this is not a universal law:
- Scaling based on recent realized volatility is reactive.
- A volatility estimator can lag abrupt gaps.
- Reducing exposure can lower drawdown while also lowering CAGR and Sharpe.
- A cap at 100% creates asymmetric exposure behavior.
- Target-vol performance depends on rebalance frequency, estimator, market, costs and the return process.

Our own Russian equity experiments are a direct warning: target-vol, GARCH, linear and regime sizing reduced MDD in some tests but did not improve Sharpe over the baseline. GARCH did not protect against a synthetic one-day crash. A risk overlay must prove incremental value on the intended selector and portfolio, not inherit credibility from a paper.

## 4. Time-series momentum and trend diversification

Moskowitz, Ooi and Pedersen (2012) document time-series momentum across 58 equity-index, currency, commodity and bond futures. They find persistence over roughly 1–12 months with partial longer-horizon reversal. A diversified multi-asset trend portfolio performed well in extreme markets in their sample.

However, momentum strategies can crash. Daniel and Moskowitz (2016) find momentum crashes after market declines, during panic/high-volatility states and contemporaneous with sharp rebounds. This is a reminder that trend can be a diversifying return stream, but its crash profile and rebound risk need explicit sizing.

Portfolio implication: cross-asset trend is a candidate diversification sleeve only if instruments, data, costs, financing and implementation are available. It is not a generic “buy what rose” rule.

## 5. Risk parity and risk budgeting

Risk parity allocates by risk contribution rather than capital weight. It can reduce domination by the most volatile asset, but it does not create diversification where correlations are high or risks are mismeasured.

Useful diagnostics:
- marginal contribution to portfolio volatility;
- component contribution to volatility;
- component contribution to Expected Shortfall;
- stress contribution under correlation shocks;
- gross/net exposure and leverage;
- concentration by underlying risk factor.

Equal risk contribution is not equal expected return, equal drawdown, or equal tail risk. In leveraged implementations, financing and liquidity become first-order constraints.

## 6. VaR, Expected Shortfall and drawdown

- VaR is a loss quantile. It says little about the average severity beyond the threshold.
- Expected Shortfall (ES/CVaR) focuses on the tail beyond VaR and is generally more informative for tail-budget allocation.
- Maximum drawdown captures the worst realized peak-to-trough path but has no stable sampling distribution in short samples.
- Drawdown duration and time-under-water matter alongside depth.
- Multi-period tail risk should be estimated at the horizon relevant to holding and liquidation, not extrapolated from daily VaR by square-root-of-time without validation.

For overlapping holding periods, uncertainty must account for dependence. Block bootstrap, non-overlapping diagnostics and event-level analysis can help, but no one technique removes structural-break risk.

## 7. Kelly and fractional sizing

The Kelly criterion maximizes long-run expected log wealth under a correctly specified return distribution and unconstrained idealization. In practice, estimates of edge and dependence are noisy; full Kelly can imply intolerable drawdowns and is highly sensitive to misspecification. Fractional Kelly is a pragmatic shrinkage of theoretical size, not a guarantee of safety.

A portfolio sizing rule should be constrained by:
- maximum tolerable drawdown / ruin probability;
- uncertainty in estimated edge;
- tail risk and gap risk;
- liquidity and exit capacity;
- leverage, collateral and margin;
- correlated exposures across sleeves.

No position-sizing formula can make a bad or unstable signal safe.

## 8. Cash and low-risk sleeves

Cash is not an abstract zero-risk residual. Its return depends on currency, rate, inflation, instrument NAV volatility, settlement, liquidity and counterparty exposure. Money-market funds and short-duration government instruments are not identical to cash deposits. Their yield can improve portfolio returns, but a combined portfolio must include their realized return path and correlations.

Our Ridge sensitivity test used zero-yield residual cash. It did not measure Ridge + SBMM performance. The SBMM sleeve should not be assumed to have constant NAV or perfectly stable liquidity without its own data and combined-path test.

## 9. Practical allocation architecture

A robust sequence:
1. Define total-portfolio risk budget and failure boundary.
2. Identify distinct sleeves with evidence of a return source.
3. Estimate point-in-time volatility, covariance and tail dependence.
4. Apply conservative constraints and shrinkage.
5. Allocate risk across sleeves, not just capital.
6. Stress common shocks, correlations, liquidity and funding simultaneously.
7. Evaluate net portfolio utility and drawdown duration.
8. Rebalance only when expected benefit exceeds costs and operational risk.
9. Monitor live degradation and data quality.
10. Change allocation only through a documented decision, not an automatic reaction to a noisy metric.

## Core literature

- [Moreira & Muir (2017), Volatility-Managed Portfolios](https://www.nber.org/papers/w22208)
- [Moskowitz, Ooi & Pedersen (2012), Time Series Momentum](https://www.sciencedirect.com/science/article/pii/S0304405X11002613)
- [Daniel & Moskowitz (2016), Momentum Crashes](https://ideas.repec.org/a/eee/jfinec/v122y2016i2p221-247.html)
- [DeMiguel, Garlappi & Uppal (2009), Optimal Versus Naive Diversification](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1376199)
- [DeMiguel et al. (2009), A Generalized Approach to Portfolio Optimization](https://researchportal.uc3m.es/display/act344223)
