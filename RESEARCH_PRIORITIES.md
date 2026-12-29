# Research Priorities

Status: strategic backlog only. Meta Agent does not start, reorder or modify active research workflows.

## Active work to leave alone
Generative Agent's Generator Validation & Model Selection sequence is active:
- C0b unconditional MBB control and 17 synthetic tests: closed.
- Test 1 real-data WF runner: implemented.
- Test 1 local-data run/report: pending owner-side execution.
- Test 2: feature-conditioned generator versus best unconditional candidate.
- Test 3: one audited remediation and one sealed confirmation.

Meta Agent does not interfere. Revisit priorities after the owner-reviewed research conclusion.

## Strategic gaps
1. Ridge has selector evidence but no validated regime/risk context.
2. Historical economic path evidence ends in 2024-10-10, while latest paired OOS data end 2026-11-11; recent 63/126 windows are negative in absolute terms.
3. The multi-asset generator may eventually provide distribution context, but its predictive value is not yet established.

## Candidate queue after active work closes
1. Ridge strategy stability by point-in-time market context. Ask whether ranking edge and economic path vary systematically across states; do not assume descriptive EDA states are predictive.
2. Risk-context integration for Ridge. If context is useful, test the simplest interpretable overlay against unmodified Ridge on identical origins and mechanics.
3. Strategy mechanics sensitivity: a small predeclared set of implementable selection breadth and holding mechanics, not broad parameter search.
4. Alternative selector families only if Ridge's relative edge degrades materially or a specific gap remains.
5. Distribution model as a strategy input only after generator validation and a separate use test.

## Selection rule
Choose one next question, not a batch of models. Rank by expected strategy value, relevance to a documented weakness, data and baseline availability, complexity and whether a simpler existing model already answers it.

Research Agent and owner own method, scope, implementation and approval.

## Deferrals
No new research while current Generator Validation is active. No HMM by default, no LSTM/Transformer by fashion, no complex copula/EVT without tail support and a clear use, no optimizer or broker integration.
