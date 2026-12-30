# Client docs

Six pieces for taking the SaaS metrics agent to a client, a CFO or a board. Each comes as a PDF to send; the memos and the guide also have a Markdown copy that reads on GitHub, and the two decks come as editable PowerPoint in Arial.

| # | Document | For | Files |
|---|---|---|---|
| 1 | Executive memo | A CFO: May 2026 recurring revenue, the MRR bridge, retention, plans, unit economics, the forecast and alerts, and the decisions needed | [Markdown](01-executive-memo.md) · [PDF](01-executive-memo.pdf) |
| 2 | Controls and risk memo | The Controller, FP&A and an audit committee: where the agent sits, control matrix, segregation of duties, data handling, AI risks, gaps to close before a pilot | [Markdown](02-controls-and-risk-memo.md) · [PDF](02-controls-and-risk-memo.pdf) |
| 3 | Board presentation, 9 slides | A board: summary, revenue, the May MRR bridge, retention, customers and plans, unit economics, outlook and alerts, decisions | [PowerPoint](03-board-presentation.pptx) · [PDF](03-board-presentation.pdf) |
| 4 | SaaS metrics dashboard, 2 pages | A one-glance view: headline figures, 24 months of MRR, the May bridge, plans, the six-month bridge, retention by month, customers won and lost, forecast, alerts and unit economics | [PDF](04-saas-metrics-dashboard.pdf) |
| 5 | Client pitch deck, 11 slides | A first meeting with a prospective client: problem, what the agent does and finds, how it works, controls, what is fixed first, a 4-week pilot and pass marks | [PowerPoint](05-client-pitch-deck.pptx) · [PDF](05-client-pitch-deck.pdf) |
| 6 | Overview and instructions | The FP&A team that runs it each month: inputs, commands, outputs, how to review and limits | [Markdown](06-overview-and-instructions.md) · [PDF](06-overview-and-instructions.pdf) |

Documents 1, 3 and 4 are written as if for the fictional FlowSync Inc. at May 31, 2026, the last month of the sample. Every figure comes from [`data/synthetic_data.json`](../data/synthetic_data.json) or from the agent's own modules run on it (`metrics_calculator`, `forecaster`, `alerter`, `reporter`). A fresh run of `agent/data_generator.py` with seed 42 reproduces the committed data exactly, the dashboard's copy in `dashboard/assets/data/metrics.json` is identical, and all 34 tests pass. The existing [dashboard](../dashboard/index.html) and [executive deck](../docs/executive_deck.html) are unchanged and their headline figures match this run.

## Differences found and how these documents handle them

- **Churn rate is not settled.** The data's churn-rate field reads 3.99% for May, but 58 customers lost from 1,342 at the start of the month is 4.32%, and churned MRR over opening MRR (the definition in `CLAUDE.md`) gives the same 4.32%. The two differ by more than 0.2 points in 13 of the 23 months that can be checked. These documents show both, pick neither, and recommend that Finance decides. LTV and LTV to CAC are built on the field ($1,612 and 24.3x); on the counted rate they are $1,489 and 22.5x.
- **Net revenue retention is monthly.** The NRR field is the share of last month's MRR kept after upgrades, downgrades and churn. The existing executive deck compares it with annual NRR benchmarks; these documents do not, and label it monthly. For scale only, twelve months of the monthly figures multiplied together give 67.3%; that is not a cohort measure.
- **Rounding of May NRR.** The field is 96.25%. The agent's report and alert text print it as 96.2%, and the README and dashboard show 96.3%. These documents use 96.25% and quote the alert text as the agent writes it.
- **First month's NRR.** The 94.69% stored for June 2024 cannot be recomputed, because the data has no May 2024; the calculator gives 100% for that month. The NRR for the other 23 months recomputes exactly.
- **Test count.** `INSTRUCTIONS.md` says 33 tests; there are 34 and all pass. `make test` runs only two of the four test files.
- **Run log.** The last entry in `logs/app.log` (Jun 1, 2026) shows average NRR of 96.4%; a fresh run gives 96.3%. The log predates the generator fix and was not used.
- **Cohort matrix.** `cohort_retention_matrix()` adds noise from Python's string hash, which changes on every run, so it gives different numbers each time. It is not used here.
- **Figures in the existing deck with no source in the data.** The executive deck mentions a 44% activation rate and a month-3-to-6 churn window. Neither is in the data, and neither is used.
- **Plan MRR is an allocation.** Plan MRR is total MRR split by customers times list price, so a Business customer carries about $190 a month against a $79 list price. It is shown as a mix only.
- **Burn and runway** in the data come from a simplified formula, not a P&L, and are not used. `agent/requirements.txt` lists numpy, which no module imports.

Targets and names in [brackets] in the controls memo, the board deck's decision dates and the pitch deck are placeholders to fill in per client. The decks were checked as PDFs rendered by LibreOffice, not in PowerPoint itself.

Nothing here is accounting, audit or investment advice. The company, its customers and its figures are made up, and no firm has reviewed or endorsed these documents.
