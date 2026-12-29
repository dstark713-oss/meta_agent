# Strategic Decision Log

Append-only. Add new decisions at the top; do not rewrite historical entries.

## 2026-12-30 — Meta Agent role and initial strategy architecture

Owner assigned Meta Agent the role of choosing model architecture, model use and future research priorities. Portfolio decisions remain outside scope. Meta Agent must not interfere in active research workflows or demand audits as a condition for decisions.

Initial conclusions:
- Ridge Target B / H20 in pipeline is the only currently supported stock-selection candidate.
- RS 240/60 is a frozen comparator/reference, not a score to blend with Ridge.
- Historical CatBoost RS + GARCH in research failed its 2024–2026 VAL.
- MBB + quantile bridge in generative-agent is a separate multi-asset path layer; Test 1 real-data run remains pending.
- Current strategy hypothesis: Ridge H20 ranking with historical TOP10 / 20-session mechanics as a candidate template.
- No validated Ridge regime filter or sizing overlay is available.

Constraints:
- No weights, allocations, orders, timing or capital decisions.
- No writes to source repositories.
- No interference with active Generator Validation research.
- Next research priority remains provisional until current generator research closes.
