# Controls and Risk Memo: SaaS Metrics Agent

Dec 30, 2026 · Kamil Kolacek

**To:** [Client Name] Controller, FP&A lead and the Audit Committee
**From:** Kamil Kolacek
**Re:** Control design of the SaaS metrics agent ahead of a pilot

*This memo assesses control design only, on synthetic sample data for the fictional FlowSync Inc. It is not an audit opinion, and nothing here is accounting or investment advice.*

The SaaS metrics agent turns monthly subscription data into the recurring revenue pack: MRR and its bridge, customers, retention, engagement, unit economics, a six-month forecast, threshold alerts and a short written summary. All of its calculations are plain Python with no network calls and no AI model inside the code. It reads one data file, writes files and an HTML dashboard, and cannot change a billing system, a ledger or a plan. That makes the design low-risk in what it can touch. The main risks sit in what it reports: a churn-rate definition that is not settled, a net revenue retention figure that is monthly while benchmarks are annual, a forecast that extends recent growth, and, today, no loader for a client's real billing data. Each is a gap to close in the first week of a pilot, not after.

## Where the agent sits in the month-end cycle

The agent does not replace billing, revenue recognition or the close. It produces the metrics pack after the month's billing data is final, for FP&A to review before it reaches leadership or the board. Today steps 2 to 6 are separate commands run in order (the guide in this folder lists them); `agent/agent.py` itself only builds the sample data and logs a summary.

| Step | Who | What happens | Fails or stops if |
| --- | --- | --- | --- |
| 1. Extract | Billing or RevOps owner | Exports the month's subscriptions, customers, upgrades, downgrades and cancellations | Outside the agent |
| 2. Validate | Python (`schema.py`) | Checks every month has the 28 required fields and three plans, MRR is not negative, churn and gross margin are between 0 and 1 | A field or plan is missing, or a value is out of range: the check fails and lists each error |
| 3. Compute | Python (`metrics_calculator.py`) | Net revenue retention, MRR waterfall, LTV to CAC, month-on-month and year-on-year change, outliers over 3 standard deviations | Not a stop; a zero denominator returns no value and is logged |
| 4. Forecast | Python (`forecaster.py`) | Six-month MRR range by simulation; churn by straight-line trend | Not a stop; output is advisory |
| 5. Alert | Python (`alerter.py`) | Checks 14 threshold rules against the latest month | Not a stop; alerts are routed to people |
| 6. Summarise | Python (`reporter.py`) | Template sentences on revenue, churn, engagement and unit economics | Not a stop |
| 7. Review and release | FP&A, then the CFO | Ties the pack to billing and the ledger, reads every alert, approves release | Outside the agent |

## Control matrix

| Objective | Risk | Control in the agent | Control the client adds | Evidence |
| --- | --- | --- | --- | --- |
| Complete and valid input | A month, field or plan is missing, or a value is impossible | Schema check on every month: required fields, three plans, non-negative MRR, churn and gross margin within 0 to 1 | Billing owner confirms the export is the final one for the month | Schema check output, `logs/app.log` |
| MRR adds up | New, expansion, contraction and churn do not explain the change in MRR | The bridge closes to within a cent in all 23 months of the sample (checked for this memo) | Add the bridge check to the run so it stops on a break; FP&A ties closing MRR to billing | Bridge check in the build notes; to become a run step |
| MRR ties to the books | MRR differs from revenue recognised in the ledger | None today | Controller ties MRR to recognised subscription revenue each month, with a stated tolerance | Tie-out workpaper |
| Definitions are stated | Churn, NRR, LTV or CAC is calculated one way and read another | Formulas are in code and in the skill files | Finance signs off a metric dictionary; any change goes through review | Signed metric dictionary |
| Consistent results | The same data gives different figures on a rerun | Fixed seed for the sample; every core calculation is deterministic | Keep each month's input and output files with the pack | Saved inputs and outputs |
| Alerts are acted on | A breach is noticed late or not at all | 14 rules with severities; every rule is tested to have a valid operator and message | Named owner per rule; critical and high alerts acknowledged in writing | Alert log, owner sign-off |
| Forecast is not misused | A trend line is read as a plan or guidance | Forecast module says it is advisory; the policy in `HUMAN_IN_THE_LOOP.md` requires a disclaimer wherever it is shown | FP&A tests it against a driver-based forecast before any use in planning | Forecast comparison |
| No unauthorised change | Output reaches a system or a third party without review | Files only; no connection to billing, the ledger, email or chat | CFO approves release of the pack | Release approval |

## Segregation of duties

| Role | Does | Must not |
| --- | --- | --- |
| Billing or RevOps owner | Produces the monthly export and confirms it is final | Review the metrics pack built from it |
| Preparer (FP&A analyst) | Runs the agent, ties MRR to billing, reads every alert, drafts commentary | Change a metric definition or alert threshold alone, or release the pack |
| Reviewer (FP&A lead or Controller) | Ties MRR to the ledger, reviews definitions, signs off the pack | Prepare the same month's pack |
| Analytics lead | Owns the metric dictionary and the alert thresholds | Change a threshold in the same cycle it would have fired |
| CFO | Approves release to leadership and the board; decides on forecast use | Delegate release to the agent |

## Data handling

| Step | Where it runs | What leaves the machine |
| --- | --- | --- |
| Validate, compute, forecast, alert, summarise | Locally, standard-library Python, no network calls, no API key | Nothing |
| Dashboard (`dashboard/index.html`) | In the viewer's browser | The page loads its chart library from a public CDN; no data is sent |
| Claude Code, if used to run the agent or draft commentary | Claude Code session on the same machine | Whatever files the session reads, which could include customer counts and revenue. Sent to Anthropic's model under the client's Claude account terms |

Subscription revenue by month is commercially sensitive, and a customer-level export would also hold names and contact details. The agent itself needs only monthly totals. In a pilot, aggregate before the data reaches the repository, keep real data in a private copy, never the public one, and confirm the client's AI policy allows any Claude Code step. The dashboard's chart library loads from a pinned version on a public CDN without an integrity hash; the repository's own audit file lists that as pending.

## Audit trail

| Recorded today | Where |
| --- | --- |
| Each agent run: start, settings, months written, summary figures, errors | `logs/app.log` |
| The data the pack was built from, with seed and generation time | `data/synthetic_data.json` |
| Code, definitions and threshold changes | Git history and pull requests |
| Releases and data regenerations | `AUDIT.md` |
| Who approved each alert override | `AUDIT.md`, by the policy in `HUMAN_IN_THE_LOOP.md` (a manual step) |

Not recorded today: who reviewed a month's pack, the tie to billing or the ledger, and who acknowledged each alert. These belong in the pilot.

## AI-specific risks

The agent's figures come from deterministic code, so the usual AI risk of a wrong number is low. The risks are in how the figures are read and written up.

| Risk | How it could happen | Mitigation in the design | Residual risk |
| --- | --- | --- | --- |
| Commentary goes beyond the numbers | A person or a Claude session adds causes or claims the data does not hold | The built-in summaries are templates filled from the data | The templates include fixed advice (for example, reviewing month-3 onboarding) that no figure supports. Reviewers should strike any sentence without a figure behind it |
| Definition drift | A metric is quoted against a benchmark calculated another way | Formulas are visible in code | NRR here is monthly; most benchmarks are annual. The repository's existing board deck compares the two. Fix in the metric dictionary |
| Over-precise forecast | A narrow range is read as certainty | Forecast labelled advisory | The range is narrow because it reflects six months of steady growth; it does not capture a change in trend |
| Hidden instructions in data | Text in a customer or plan field tries to steer a Claude session | The agent reads numbers only; no free-text fields are used | Low |
| Overstated sample results | Synthetic results are read as a promise | Every document says the data is synthetic | A pilot on the client's own closed months is the real measure |

## Gaps and remediation

| Gap | Status | Control now | Next step | Needed by |
| --- | --- | --- | --- | --- |
| No loader for real billing data; the agent reads only its own JSON format | Open | Schema check on that format | Map the client's billing export (subscriptions, upgrades, downgrades, cancellations) to the monthly fields | Pilot week 1 |
| Churn-rate field does not match the counts (3.99% against 4.32% for May; over 0.2 pp apart in 13 of 23 months) | Open, definition undecided | Both figures shown side by side in these documents | Finance picks one definition; recompute churn and LTV from counts on real data | Pilot week 1 |
| NRR is monthly; benchmarks are annual | Open | Labelled monthly in these documents | Add a 12-month NRR from customer cohorts once customer-level data exists | Pilot |
| MRR bridge and customer bridge are not checked in the run | Open | Both close in the sample (checked for these documents) | Make both a stop in the run | Pilot week 1 |
| MRR not tied to the ledger | Open | None | Monthly tie to recognised subscription revenue with a tolerance | Pilot |
| Cohort retention matrix changes on every run | Open | Not used in these documents | It uses Python's string hash for noise, which differs per process; replace with seeded noise or real cohorts | Before any cohort view is shown |
| Plan MRR is an allocation, not billed revenue | Sample only | Labelled in these documents | On real data, take MRR by plan from billing | Pilot |
| Burn and runway use a simplified formula | Sample only | Not used in these documents | Take them from the P&L and cash forecast | Production |
| `make test` runs 2 of the 4 test files; the guide says 33 tests, 34 exist | Open | All 34 pass when run directly | Point `make test` at all four files and update the count | Pilot week 1 |
| Steps are separate commands, so a failed schema check does not stop the later steps | Open | The preparer runs the check first | Wrap the steps in one run that stops on any failed check | Pilot week 1 |
| Alert acknowledgement and pack approval are not recorded | Open | Policy written in `HUMAN_IN_THE_LOOP.md` | Record owner, time and decision for every critical or high alert and for each release | Pilot |
