# Strategy Architecture

Status: evidence-based strategy hypothesis, not a live portfolio instruction. Capital allocation and trade decisions are outside Meta Agent authority.

## Objective
Build a repeatable strategy using a supported cross-sectional selector while keeping market-risk context and path generation separate until incremental value is demonstrated.

## Primary selector
Ridge Target B / H20 is the strongest current stock-selection candidate:
- refit on matured labels only;
- rank the current point-in-time eligible cohort by predicted cross-sectional percentile;
- use TOP10 as the historically evaluated candidate selection cut;
- preserve H20 target meaning;
- retain RS 240/60 as frozen comparator/reference;
- do not combine raw scores.

Ridge H20 inference passed its predeclared gate on 1,904 paired OOS dates. Direct historical TOP10 portfolio-path evidence is positive, but the path test ends 2024-10-10, has MDD -31.61% at 10 bps per side, and omits cash dividend reinvestment, taxes, market impact and capacity.

The current tool's latest paired OOS date is 2026-11-11. Trailing 63/126-date absolute lift is negative for both Ridge and RS, although Ridge is less negative. Current signal HEALTHY is an operational status, not proof of recent profitability.

## Candidate mechanics from the historical test
- Form after close.
- Execute next source-session adjusted open.
- Select top ten Ridge predictions.
- Create one equal-weight vintage per signal date.
- Hold each vintage for 20 open-to-open intervals without intra-vintage rebalancing.
- Allow up to 20 overlapping vintages.
- The historical test used a 1/20 NAV vintage budget, but Meta Agent does not prescribe that budget for live capital.

These are historical research mechanics, not live instructions.

## Layer boundaries
- Selector: Ridge ranks eligible names on H20 Target B.
- Reference: RS measures a separate frozen ranking.
- Regime context: existing EDA is descriptive, not a validated Ridge filter.
- Distribution/path: Generative Agent MBB engine is under validation and is not stock alpha.
- Capital policy: Portfolio Agent and owner.

## Unsupported today
- Blending Ridge and RS scores.
- Interpreting Ridge score as expected return or position size.
- Transferring old GARCH sizing to Ridge.
- Using retrospective EDA states as live regime filters.
- Calibrating joint tails from sparse cells.
- Generator-driven allocation/timing before validation and a strategy-level use test.
- Claiming live validation.

Current answer: Ridge H20 primary stock-ranking model; RS 240/60 frozen comparator. No capital decision follows.
