# Strategy Architecture

Status: adopted Meta Agent working configuration based on existing historical evidence. It is not a live-trading instruction for individual instruments.

## Objective
Use the strongest supported cross-sectional selector while separating selector quality, model-level exposure, market-risk context and execution.

## Primary selector: Ridge Target B / H20
- Refit on matured labels only.
- Rank the current point-in-time eligible cohort by predicted cross-sectional percentile.
- Select TOP10.
- Preserve H20 Target B meaning.
- Retain RS 240/60 as frozen comparator and degradation-control reference.
- Do not combine raw scores.

Stage 5 inference passed its predeclared gate on 1,904 paired OOS dates. Mean Top-10-lift advantage over RS was +0.016532, with HAC(299) 95% CI [+0.007933, +0.025130] and Holm-adjusted p=0.00301871.

## Sensitivity decision: TOP10 × 0.25
The 2026-12-30 fixed sensitivity test compared TOP5/TOP10 at exposure fractions 0.25, 0.50, 0.75 and 1.00 on the same 1,904 OOS dates, using 10 bps per side and the same 20-session overlapping-vintage mechanics.

TOP10 outperformed TOP5 at every tested exposure:
- At 0.25: TOP10 CAGR 4.50%, Sharpe 1.0483, MDD -8.79%; TOP5 CAGR 3.96%, Sharpe 0.8647, MDD -9.83%.
- At 0.50: TOP10 CAGR 8.96%, Sharpe 1.0390, MDD -17.00%; TOP5 CAGR 7.82%, Sharpe 0.8590, MDD -18.93%.
- At 0.75: TOP10 CAGR 13.34%, Sharpe 1.0296, MDD -24.65%; TOP5 CAGR 11.55%, Sharpe 0.8533, MDD -27.35%.
- At 1.00: TOP10 CAGR 17.59%, Sharpe 1.0203, MDD -31.61%; TOP5 CAGR 15.11%, Sharpe 0.8486, MDD -35.05%.

**Adopted working configuration: TOP10 × exposure_fraction=0.25.**
**Conditional upper bound: exposure_fraction=0.50.**

Why 0.25:
- It preserves the better TOP10 breadth.
- It has the highest tested Sharpe (1.0483) and lowest tested MDD (-8.79%) among the TOP10 exposure settings.
- It keeps the historical Ridge sleeve's drawdown contribution materially below the 0.50 and full-exposure variants.
- Moving from 0.25 to 0.50 approximately doubles CAGR, but also approximately doubles volatility and MDD; Sharpe is marginally lower (1.0390 vs 1.0483).
- Given the owner's stated priority of limiting drawdown, 0.25 is the defensible starting point. The 0.50 setting remains a conditional ceiling, not a default.

Exposure semantics matter: exposure_fraction scales each daily vintage's normal 1/20 NAV allocation. At 0.25, historical mean gross exposure was 21.60% of NAV and mean cash weight 78.40%. It is not literally a continuously invested 25% allocation.

## SBMM residual sleeve and limits
The sensitivity test assigned residual capital to zero-yield cash. It did not model SBMM returns, NAV volatility, liquidity, taxes or the combined Ridge+SBMM portfolio path. The strategic architecture assigns residual capital to the SBMM sleeve, but the reported -8.79% MDD is Ridge-path evidence with residual zero-yield cash, not a forecast or measured MDD for the combined portfolio.

The direct portfolio-path sample ends 2024-10-10, excludes final_lockbox and was previously inspected. It is historical OOS evidence, not untouched independent confirmation or live validation. Adjusted prices do not reinvest cash dividends; taxes, market impact and capacity are not modeled.

## Candidate mechanics
- Form signals after close.
- Execute next source-session adjusted open.
- Create one equal-weight TOP10 vintage per signal date.
- Hold fixed quantities for 20 open-to-open intervals, no intra-vintage rebalance.
- Allow up to 20 overlapping vintages.
- Apply the adopted 0.25 exposure multiplier to the normal daily vintage allocation.
- Any individual security selection, order sizing and execution remain outside Meta Agent authority.

## Layer boundaries
- Selector: Ridge H20.
- Reference/degradation control: RS 240/60, no capital sleeve and no automatic action.
- Residual capital sleeve: SBMM, subject to owner/Portfolio Agent instrument and execution decisions.
- Regime context: existing EDA is descriptive, not a validated Ridge filter.
- Distribution/path: Generative Agent MBB engine remains under validation and is not stock alpha.
- Model-level capital split: Meta Agent.
- Instrument-level portfolio construction and execution: Portfolio Agent and owner.

## Unsupported
- Blending Ridge and RS scores.
- Interpreting Ridge score as expected return or individual position size.
- Transferring old GARCH sizing to Ridge.
- Using retrospective EDA states as live regime filters.
- Generator-driven allocation/timing before validation and a strategy-level use test.
- Claiming live validation.

Current answer: Ridge H20 TOP10 × 0.25 is the adopted Meta Agent working model; 0.50 is a conditional upper bound; RS is control only; residual capital belongs to SBMM. Revisit only when materially new evidence or a changed risk objective warrants it.
