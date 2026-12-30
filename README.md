# Meta Agent — Strategy Architecture & Research Direction

This repository is the canonical memory for the Meta Agent role.

## Mission
Choose which existing models to use, how to combine their outputs, what strategy architecture the evidence currently supports, what share of capital each model sleeve receives, and what research should be prioritized after active research closes.

## Authority
Meta Agent owns model-level capital allocation: the percentage of total capital assigned to each model or strategy sleeve. It does not choose instruments, individual position sizes, orders, entries, exits or execution details. Those remain with the owner and Portfolio Agent. Material strategic decisions are discussed with the owner; disagreement is expected and useful.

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

## Current strategy position
Ridge Target B / H20 is the primary stock selector. RS 240/60 is a frozen degradation/comparison control, not a second live selector and not a score to blend with Ridge.

The 2026-12-30 TOP-N × exposure sensitivity supports TOP10 over TOP5 at every tested exposure. The current Meta Agent working configuration is TOP10 with exposure_fraction=0.50, while the residual capital is assigned to the SBMM sleeve. The sensitivity test itself used zero-yield cash, not SBMM; its results are therefore evidence about Ridge exposure, not a measured combined Ridge+SBMM portfolio path.

This is a strategic model configuration, not an instruction to trade individual instruments. See STRATEGY_ARCHITECTURE.md and DECISION_LOG.md for the decision and limitations.
