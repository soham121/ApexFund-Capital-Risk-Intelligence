# ApexFund Capital | Risk Intelligence & Analytics

**AFC-RA-001 · Business Analyst portfolio project · Power BI**

An end-to-end decision-support prototype for a simulated proprietary trading firm. It connects trader evaluation, trading performance, drawdown monitoring, compliance events, reward eligibility and data quality in one interactive report. All business records are synthetic; this is an independent portfolio demonstration, not a real firm's financial reporting or a production deployment.

![Executive overview](Screenshots/02_Executive_Overview.png)

## Business objective

Leadership needs a consistent view of profitability, account progression and risk exposure; risk and compliance teams need to distinguish warnings from breaches; reward operations need to understand eligibility and request exposure without treating requests as payments. The project translates these needs into documented business rules, analytical measures, an eight-page dashboard, QA evidence and recommendations.

## Deliverables and tools

- Excel: structured synthetic source workbook and correction history context.
- Power Query: data ingestion, transformation and source typing.
- Power BI and DAX: semantic model, time and account context, KPI definitions, filtering and report design.
- Business analysis: requirements, risk definitions, reconciliation, business insights and six user-reported successful UAT scenarios.
- [Final project documentation](Documentation/Final_Project_Documentation.md) · [Business insights report](Documentation/ApexFund_Capital_Business_Insights_Report.pdf) · [UAT sign-off](Documentation/ApexFund_Capital_Final_UAT_Signoff.pdf) · [Business analyst case study](Case_Study/Business_Analyst_Case_Study.md)

## Executive snapshot

Unfiltered report baseline; trading coverage 01 Jan–30 Oct 2026. Account figures use current state, risk figures include lifetime peaks, and reward-cycle end dates can extend into November.

| KPI | Dashboard value |
|---|---:|
| Accounts / distinct traders | 100 / 45 |
| Evaluation pass rate (55 / 71 completed) | 77.46% |
| Master accounts / active masters | 25 / 14 |
| Closed trades | 20,647 |
| Win rate (11,015 wins) | 53.35% |
| Realized net P&L | $323,298.41 |
| News-adjusted net P&L | $316,430.79 |
| Profit factor | 1.34 |
| Current breached accounts / account breach rate | 18 / 18.00% |
| Near-breach accounts / active near-breach accounts | 19 / 4 |
| Logged breach events / advisory risk alerts | 866 / 131 |
| Reward cycles / eligible cycles | 500 / 95 |
| Eligibility rate (95 / 486 evaluated) | 19.55% |
| Requested trader reward | $68,935.87 |
| Requested firm share | $37,532.18 |
| Applicable QA instance pass rate | 98.95% |

### What the analysis suggests

- Profitability is positive overall, but monthly realized performance declines from its April high; the latest displayed MTD comparison is −29.85% against the previous full month. Monitor like-for-like periods before drawing conclusions.
- Prioritize the four active near-breach accounts for risk review; compare utilization by stage and account size. This is a modeled control recommendation, not proof that intervention works.
- Master news-rule events dominate the log (751 events); use pre-event warnings and policy-aware reviews to improve monitoring.
- Review the eligibility funnel and requested reward exposure; requests are not confirmed payouts.
- Preserve the distinction between confirmed checks and documented REVIEW limitations.

## Dashboard walkthrough

| Page | Purpose | Preview |
|---|---|---|
| 1. Home | Navigation and headline KPIs | [View](Screenshots/01_Home.png) |
| 2. Executive Overview | Performance, lifecycle, risk, rewards | [View](Screenshots/02_Executive_Overview.png) |
| 3. Accounts & Evaluation | Status, pass rates, progression | [View](Screenshots/03_Accounts_Evaluation.png) |
| 4. Trading & Profitability | Returns, execution cost, instrument mix | [View](Screenshots/04_Trading_Profitability.png) |
| 5. Risk & Drawdown | Utilization, buffer and near-breach exposure | [View](Screenshots/05_Risk_Drawdown.png) |
| 6. Breach & Compliance | Events, severity, rule codes, strikes | [View](Screenshots/06_Breach_Compliance.png) |
| 7. Reward & Payout | Eligibility, requests, allocation | [View](Screenshots/07_Reward_Payout.png) |
| 8. Data Quality | Validation and review limitations | [View](Screenshots/08_Data_Quality.png) |

![Risk and drawdown](Screenshots/05_Risk_Drawdown.png)

## Data and validation

The workbook includes 100 accounts, 20,647 trades, 38,504 account snapshots, 5,025 risk account-days, 997 breach/alert log rows, 500 reward cycles, 300 economic events and 20 policy versions, plus supporting calendar data and QA reporting. These entities have different grains; counts must not be added as if they represent unique traders.

Phase 06 dashboard: 82,844 validation instances, 81,928 PASS, 871 REVIEW, 0 FAIL, 45 N/A. The denominator for the 98.95% PASS result excludes N/A. REVIEW covers documented reconciliation or timestamp limitations, not full confirmation. Phase 11: six of six business UAT scenarios reported PASS by the project owner.

**Metric-version note:** The Phase 10 insights report also discusses a legacy recorded/reconciled Net_PnL basis ($297,431.89; profit factor 1.31). The final dashboard uses the corrected realized basis ($323,298.41; profit factor 1.34) and separately subtracts modeled news deductions ($6,867.62), producing $316,430.79. Do not mix the two bases.

## Repository structure

- `Dashboard/` — Power BI Project source (.pbip, report and semantic model definitions)
- `Dataset/` — corrected synthetic Excel workbook
- `Screenshots/` — all eight dashboard pages
- `Documentation/` — project documentation, insights report and UAT sign-off
- `Case_Study/` — public-facing analytical case study

## Open the report locally

See [setup instructions](Dashboard/SETUP.md). This is a source-project distribution, not a PBIX binary. The packaged source paths were adapted for a reproducible Windows folder; Desktop refresh has not been independently run against this packaged copy. Screenshots show the user's accepted dashboard. No Power BI Service or GitHub deployment is claimed.

## Scope and limitations

Synthetic data and a modeled rule framework; no live trading integrations, actual payouts, production certification or measured post-implementation impact. This project is not affiliated with a proprietary trading firm. No real trader records are intended for distribution. Review the workbook and repository contents before any public upload. 
