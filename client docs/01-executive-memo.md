# Executive Memo: SaaS Metrics, May 2026

Dec 30, 2026 · Kamil Kolacek

**To:** Chief Financial Officer, FlowSync Inc.
**From:** Kamil Kolacek
**Re:** Recurring revenue, retention and unit economics at May 31, 2026, and the decisions needed before these figures go to the board

*Illustrative memo. FlowSync Inc. and every figure below come from the synthetic 24-month sample in this repository (Jun 2024 to May 2026), run through the agent's own metrics, forecast, alert and report modules. See the data note at the end.*

FlowSync closed May with $90,184 of monthly recurring revenue, a $1.08M annual run rate and 1,401 paying customers. MRR grew 5.0% in the month and 131% over the year. The growth is real, but all of it comes from new customers: net revenue retention has been below 100% in every month on record, so the existing base loses between 2.4% and 5.3% of its revenue each month before any new sale. In May, churned MRR of $3,712 cancelled out half of the $7,530 of new MRR. The unit economics look exceptional on paper (CAC payback of 1.35 months, LTV to CAC of 24.3 times), but the lifetime value behind them rests on a churn-rate field that does not match the customer counts. The decision that matters most is to settle the churn definition before any LTV or retention figure goes to the board, and then to fund retention ahead of more acquisition.

## Where May landed

| Measure | May 2025 | Apr 2026 | May 2026 | Change in month |
| --- | --- | --- | --- | --- |
| MRR | $39,003 | $85,876 | $90,184 | +$4,308 (+5.0%) |
| ARR (MRR x 12) | $468,035 | $1,030,517 | $1,082,210 | +$51,693 |
| Paying customers | 634 | 1,342 | 1,401 | +59 |
| New customers | 58 | 131 | 117 | -14 |
| Customers lost | 28 | 48 | 58 | +10 |
| Net revenue retention (monthly) | 95.97% | 96.80% | 96.25% | -0.55 pp |
| ARPU | $61.52 | $63.99 | $64.37 | +$0.38 |
| Gross margin | 75% | 78% | 76% | -2 pp |

- **ARR crossed $1M in April 2026.** May added $51,693 of run rate.
- **Growth is slowing.** May's 5.0% is the lowest monthly growth since July 2025 (4.9%), against a peak of 9.5% in April 2025.
- **May lost more customers than any month on record:** 58, up from 48 in April and 28 a year earlier. New customers fell from 131 to 117.

## How MRR moved in May

| Opening MRR | New | Expansion | Contraction | Churned | Closing MRR |
| --- | --- | --- | --- | --- | --- |
| $85,876 | +$7,530 | +$625 | -$136 | -$3,712 | $90,184 |

The bridge closes to within a cent in every month of the data, as does the customer bridge (1,342 opening, plus 117 new, less 58 lost, gives 1,401). Two points stand out:

- **Expansion is too small to offset churn.** Upgrades added $625 in May, less than a fifth of the $3,712 lost to churn. Existing customers took MRR down by $3,223 before new sales.
- **Churned MRR has more than tripled in two years,** from $1,123 in June 2024 to $3,712 in May 2026, while the base grew 4.6 times. The rate has improved slowly; the dollars have not.

## Retention

Monthly net revenue retention ran between 94.69% (June 2024) and 97.60% (January 2026) and has never reached 100%. In plain terms, for every $100 of MRR at the start of May, $96.25 was still there at the end, counting upgrades and downgrades.

The churn rate itself is not settled. The data's churn-rate field reads 3.99% for May. Counting customers gives a different answer: 58 lost from 1,342 at the start of the month is 4.32%, and churned MRR over opening MRR gives the same 4.32%. The two differ by more than 0.2 percentage points in 13 of the 23 months that can be checked. This memo does not pick a definition, because it is a decision for Finance (see decision 1). Either way, May's churn is above the agent's 3.5% warning line, so the alert outcome is the same.

## Customers and plans

| Plan | List price per seat | Customers | Share of customers | MRR | Share of MRR |
| --- | --- | --- | --- | --- | --- |
| Starter | $12 | 728 | 52% | $21,064 | 23% |
| Pro | $29 | 490 | 35% | $34,262 | 38% |
| Business | $79 | 183 | 13% | $34,858 | 39% |
| **Total** | | **1,401** | **100%** | **$90,184** | **100%** |

Business customers are 13% of the base but 39% of revenue. Plan MRR here is total MRR split by each plan's customers times its list price, not revenue billed by plan, so it shows the mix rather than proving it.

## Unit economics

| Measure | May 2025 | May 2026 |
| --- | --- | --- |
| Customer acquisition cost (CAC) | $79.79 | $66.32 |
| CAC payback, months | 1.72 | 1.35 |
| Lifetime value (ARPU over churn-rate field) | $1,455 | $1,612 |
| LTV to CAC | 18.2x | 24.3x |
| Trial conversion | 18.0% | 21.0% |

On the churn-rate field, LTV is $1,612 and LTV to CAC is 24.3 times. On the counted churn of 4.32%, LTV is $1,489 and the ratio 22.5 times. Both are far above the usual 3 times floor, so the conclusion holds, but the board should see one figure with one stated definition. CAC in the data is acquisition spend per new customer; whether that spend includes all of sales and marketing would need confirming on real data.

## Outlook and alerts

- **Six-month forecast.** The agent's forecaster projects November 2026 MRR at $133,260, with a 10th to 90th percentile range of $129,098 to $137,270. It extends the trailing six-month growth of 6.7% a month, so it assumes the recent pace continues. May's 5.0% is already below that pace, and the range is narrow because six months of history vary little. Treat it as a trend line, not a plan.
- **Alerts.** Of the agent's 14 alert rules, two fired for May: net revenue retention below 100% (high) and churn above the 3.5% warning level (medium). None is critical. The only critical alert in the data was in July 2024, when customers fell from 402 to 395.

## Decisions needed

1. **Churn definition (CFO and analytics lead).** Choose one definition, customers lost over opening customers or the field as calculated today, write it down, and recompute LTV and LTV to CAC on it before the next board pack.
2. **Retention before acquisition (CFO, Head of Product, Head of Customer Success).** Set a monthly net revenue retention target, owned by one person, and fund the upgrade path from Starter. Each point of monthly retention on today's base is worth about $900 of MRR a month.
3. **Board reporting of NRR (CFO).** Report net revenue retention on a stated monthly or annual basis. Benchmarks are usually annual; a monthly 96% is not comparable to them.
4. **Forecast use (CFO and FP&A).** Keep the forecaster's output out of the operating plan until it is tested against a driver-based forecast built from new customers, churn and expansion.
5. **Real data (Controller).** Before a pilot, tie MRR from the billing system to recognised revenue in the ledger for at least one closed month.

## Data note

The sample is generated by the repository's own code with a fixed seed (42), and a fresh run reproduces the committed data exactly. Every figure here comes from that data or from the agent's modules run on it: 34 tests pass. Burn and runway fields in the data come from a simplified formula, not a P&L, and are not used. The headline figures match the repository's README and dashboard; the differences found are listed in this folder's README.
