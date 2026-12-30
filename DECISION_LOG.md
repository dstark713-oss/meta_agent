# Strategic Decision Log

Append-only. Add new decisions at the top; do not rewrite historical entries.

## 2026-12-30 — Ridge working exposure set to 0.25 after risk/return review

Source: pipeline, `docs/research/models/results/stock_picking/RIDGE_TOPN_EXPOSURE_SENSITIVITY_REPORT.md`.

The fixed sensitivity test covered 1,904 OOS dates (2016-01-13 to 2024-10-10), folds wf1–wf4, excluding final_lockbox. It compared TOP5 and TOP10 at exposure fractions 0.25, 0.50, 0.75 and 1.00 with 10 bps per side and identical 20-session overlapping-vintage mechanics.

Decision:
- Ridge Target B / H20 remains the only working stock selector.
- TOP10 is selected over TOP5: TOP10 has higher CAGR and Sharpe and lower MDD at every tested exposure fraction.
- Adopt exposure_fraction=0.25 as the default working model-level exposure setting.
- Retain exposure_fraction=0.50 as a conditional upper bound, not the default.
- At TOP10 × 0.25: CAGR 4.50%, annualized volatility 4.29%, Sharpe 1.0483, MDD -8.79%, daily CVaR95 -0.65%, mean gross exposure 21.60%, mean cash 78.40%, annualized turnover 1.7971.
- Residual capital is assigned to SBMM at the strategy-architecture level.
- RS 240/60 remains a diagnostic comparator/degradation control. It receives no working capital allocation, does not select live positions and does not automatically alter Ridge decisions.
- No Ridge/RS score blending.

Reasoning:
- 0.25 has the highest Sharpe and lowest MDD among tested TOP10 exposure settings.
- Moving to 0.50 approximately doubles CAGR but also approximately doubles volatility and MDD; Sharpe is marginally lower.
- Given the owner's stated priority of limiting drawdown, 0.25 is the more defensible default. 0.50 is retained as an upper bound pending a materially different risk objective or better combined-portfolio evidence.

Interpretation limits:
- Exposure fraction scales each daily vintage's normal NAV/20 allocation. At 0.25, average gross exposure is 21.60%; it is not an exact continuously invested 25% allocation.
- The experiment leaves residual capital in zero-yield cash. SBMM return, volatility and interaction with Ridge were not modeled; the combined Ridge+SBMM MDD is unknown.
- The historical folds were previously inspected; this is not untouched independent confirmation or live validation.
- Adjusted prices do not reinvest cash dividends; taxes, market impact and capacity are not modeled.
- No source repository was modified.

## 2026-12-30 — Meta Agent role and initial strategy architecture

Owner assigned Meta Agent the role of choosing model architecture, model use, model-level capital allocation and future research priorities. Portfolio Agent and owner retain instrument-level portfolio construction and execution. Meta Agent must not interfere in active research workflows or demand audits as a condition for decisions.

Initial conclusions:
- Ridge Target B / H20 in pipeline is the primary supported stock-selection candidate.
- RS 240/60 is a frozen comparator/reference, not a score to blend with Ridge.
- Historical CatBoost RS + GARCH in research failed its 2024–2026 VAL.
- MBB + quantile bridge in generative-agent is a separate multi-asset path layer; Test 1 real-data run remains pending.
- Historical TOP10 / 20-session mechanics are retained as the tested candidate template.
- No validated Ridge regime filter or sizing overlay is available.

Constraints:
- No instrument-level position weights, orders, timing or execution decisions.
- No writes to source repositories.
- No interference with active Generator Validation research.
- Next research priority remains provisional until current generator research closes.
