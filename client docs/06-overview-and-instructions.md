# Overview and Instructions: SaaS Metrics Agent

Dec 30, 2026 · Kamil Kolacek

*A guide for the FP&A team that runs the agent each month: what it does, what to prepare, how to run it, what it produces and how to review it before the pack goes out. Every example uses the synthetic sample data for the fictional FlowSync Inc.*

## What it is

The SaaS metrics agent turns monthly subscription data into a recurring revenue pack. For each month it reports MRR and ARR, how MRR moved (new, expansion, contraction, churn), customers won and lost, net revenue retention, engagement, unit economics, a six-month forecast, the alert rules that fired and a short written summary. An interactive dashboard and an executive deck show 24 months at a glance.

- **Python does every calculation**: retention, the MRR waterfall, LTV to CAC, month-on-month and year-on-year change, outliers, the forecast and the alert checks. Same data, same answer, every time.
- **The written summary is a template**, filled from the figures. No AI model is called by the code.
- **People decide**: FP&A ties the figures to billing and the ledger, alert owners act on what fired, and the CFO approves release.

## Who does what each month

| Role | Each month |
| --- | --- |
| Billing or RevOps owner | Exports the final month of subscription data |
| Preparer (FP&A analyst) | Runs the steps below, ties closing MRR to billing, reads every alert, drafts commentary |
| Reviewer (FP&A lead or Controller) | Ties MRR to recognised revenue in the ledger, checks definitions, signs off |
| Alert owners | Acknowledge any critical or high alert and say what they will do |
| CFO | Approves release to leadership and the board |

## When to run it

Run it once a month, after billing for the month is final and before the leadership or board pack is built. On the sample, the latest month is May 2026 and the data runs from June 2024.

## What to prepare

The agent reads one file, `data/synthetic_data.json`: one record per month with 28 fields and a split by plan. On the sample, the repository's generator writes it. On a client engagement, that file is built from the billing system's export, and that mapping is the first job of a pilot.

| Field group | Fields | Where it would come from |
| --- | --- | --- |
| Revenue | MRR, ARR, new, expansion, contraction and churned MRR, net revenue retention, ARPU | Billing or subscription system (for example Stripe, Chargebee or Zuora) |
| Customers | Total, new and churned customers; trial starts, conversions and rate | Billing system and product sign-up data |
| Engagement | Monthly and daily active users, stickiness, viral coefficient | Product analytics |
| Unit economics | CAC, LTV, LTV to CAC, payback, gross margin | Marketing spend, the ledger and the billing data |
| Plans | Customers and MRR for Starter, Pro and Business | Billing system |
| Cash | Burn and runway | The P&L and cash forecast (the sample's are simplified and should not be used) |

## How to run it

You need Python 3.10 or later. The code uses only the standard library.

```
# 1. Get the code
git clone https://github.com/kamilkolacek/saas-metrics-agent.git
cd saas-metrics-agent

# 2. Rebuild the sample data (seed 42, 24 months); skip on client data
make data

# 3. Check the data file
python3 agent/schema.py data/synthetic_data.json

# 4. Run all four test files (34 tests)
python3 -m pytest agent/tests
```

Then run the forecast, alerts and summary on the data:

```
python3 - <<'EOF'
import json, sys
sys.path.insert(0, 'agent')
from forecaster import Forecaster
from alerter import alert_summary
from reporter import monthly_report
data = json.load(open('data/synthetic_data.json'))
print(Forecaster(data).summary())
print(alert_summary(data['months']))
print(monthly_report(data['months']))
EOF
```

Open `dashboard/index.html` for the four-tab dashboard and `docs/executive_deck.html` for the ten-slide executive deck. Without pytest, run each of the four files in `agent/tests/` with `python3`; `make test` today runs only two of them.

## What it produces

| Output | Read it for | Sample, May 2026 |
| --- | --- | --- |
| Schema check | Start here. It must say PASSED | PASSED, 24 months |
| Growth summary | MRR and customers from first month to latest, average churn and NRR | MRR $19,570 to $90,184 (+360.8%); customers 402 to 1,401 |
| Forecast | MRR range six months out; churn trend | Nov 2026 MRR $133,260 (range $129,098 to $137,270); churn trend 3.14% |
| Alerts | Every rule that fired, by severity | 2 fired: NRR below 100% (high), churn above 3.5% (medium) |
| Monthly report | Four template paragraphs and headline figures | MRR up 5.0% to $90,184 |
| Dashboard | Revenue, customers, engagement and unit economics over 24 months | `dashboard/index.html` |
| Executive deck | Ten-slide board view | `docs/executive_deck.html` |

## How to review

Work in this order before anything leaves FP&A.

1. **Schema.** If the check fails, fix the data file and start again. The later steps do not stop on their own.
2. **MRR bridge.** Check that opening MRR plus new and expansion, less contraction and churn, gives closing MRR. On the sample for May: $85,876 + $7,530 + $625 - $136 - $3,712 = $90,184.
3. **Customer bridge.** Opening customers plus new less churned gives closing. On the sample: 1,342 + 117 - 58 = 1,401.
4. **Tie to the books.** Closing MRR to the billing system, and the month's subscription revenue to the ledger.
5. **Definitions.** Check churn against the counts. On the sample, the churn-rate field reads 3.99% for May, but 58 lost from 1,342 is 4.32%. Report the one your company has defined, and say which.
6. **Alerts.** Read every alert and send it to its owner:

| Severity | What to do |
| --- | --- |
| Critical | Owner acknowledges the same day; the CFO hears before the pack goes out |
| High | Owner acknowledges and gives an action before release |
| Medium | Log it and review at the next metrics meeting |
| Low | Log only |

7. **Summary text.** Read every sentence of the template summary. Strike any that the figures do not support; the churn paragraph, for example, adds a fixed action for each churn band, such as reviewing month-3 onboarding.
8. **Forecast.** Show it only with the advisory disclaimer, and never as the plan.

## Setting it up for a new company

1. Agree a metric dictionary with Finance: churn, NRR (monthly or annual), LTV, CAC and payback.
2. Map the billing export to the monthly fields, and take MRR by plan from billing rather than allocating it.
3. Set the alert thresholds with the analytics lead in `agent/alerter.py` and record who owns each rule.
4. Run the last six closed months, tie each to the ledger, and walk the results with FP&A before going live.

## Limits

- It reads one JSON format; there is no loader for a billing system yet.
- It does not tie MRR to the ledger, change billing, or send anything to anyone.
- The forecast extends recent growth; it is not a driver-based forecast.
- Net revenue retention is monthly; annual NRR needs customer-level cohorts.
- The cohort retention matrix in `metrics_calculator.py` gives different results on each run and should not be shown.
- Every figure in this repository is synthetic.
