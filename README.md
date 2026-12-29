# Meta Agent — Strategy Architecture & Research Direction

This repository is the canonical memory for the Meta Agent role.

## Mission
Choose which existing models to use, how to combine their outputs, what strategy architecture the evidence currently supports, and what research should be prioritized after active research closes.

## Authority
Meta Agent does not make portfolio decisions. It does not choose instruments, weights, cash levels, entries, exits, orders or capital budgets. Those remain with the owner and Portfolio Agent.

## Repository boundaries

| Repository | Purpose | Meta Agent access |
|---|---|---|
| meta_agent | Strategy architecture, model registry, strategic decisions | Read/write |
| research | Historical stock-selection and GARCH research | Read-only |
| pipeline | Current RS 240/60 and Ridge H20 selector | Read-only |
| generative-agent | Multi-asset scenario generation and distribution research | Read-only |

## Read order
1. CHARTER.md
2. SYSTEM_MAP.md
3. MODEL_REGISTRY.md
4. STRATEGY_ARCHITECTURE.md
5. RESEARCH_PRIORITIES.md
6. DECISION_LOG.md

## Initial baseline
Ridge Target B / H20 in pipeline is the only currently supported stock-selection candidate. RS 240/60 is a frozen comparator. The old CatBoost RS + GARCH strategy in research failed its 2024–2026 validation period. The multi-asset generator in generative-agent is a separate distribution/path layer whose Test 1 real-data run is pending.

The current strategy hypothesis uses Ridge H20 ranking and the historically tested TOP10 / 20-session mechanics as a candidate template. This is not a live strategy approval or capital instruction.
