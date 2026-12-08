# Final Project Documentation
**ApexFund Capital — Risk Intelligence & Analytics | AFC-RA-001**  
Portfolio edition · 8 December 2026 · Synthetic data

## 1. Purpose and scope
The problem is fragmented reporting across accounts, trades, risk events and reward cycles. Build a decision-support report that provides management with consolidated performance, operations with funnel metrics, and risk/compliance with event and utilization evidence. The report is analytical and read-only, not a trading, payment or enforcement system.

## 2. Stakeholders and business requirements

| Stakeholder | Decision | Requirement | Evidence |
|---|---|---|---|
| Executive management | Assess performance and exposure | Consolidate headline KPIs and trends | Executive Overview |
| Evaluation operations | Locate progression and failure points | Distinguish account counts, unique traders, completed evaluations and progression | Accounts & Evaluation |
| Trading analytics | Assess profitability and execution drag | Show wins, losses, realized P&L, costs and adjusted returns | Trading & Profitability |
| Risk management | Prioritize monitoring | Show active near-breach exposure, peak loss utilization and buffer | Risk & Drawdown |
| Compliance | Triage events | Separate hard and soft breaches from alerts; retain rule codes and review status | Breach & Compliance |
| Reward operations | Assess readiness and allocation | Distinguish eligible, requested, pending and superseded cycles; avoid payment claims | Reward & Payout |
| Data steward | Assess evidence quality | Surface validation totals and documented limitations | Data Quality |

Nonfunctional goals: consistent labels and navigation, visible filter context, clearly described denominators, traceability to source tables, transparent synthetic-data limitations and a reproducible local source package.

## 3. Data model and processing
Excel synthetic source → Power Query ingestion/typing → Power BI semantic model (accounts, trades, risk, snapshots, breach log, reward cycles, policy versions, economic events and supporting date/news/QA tables) → DAX measures → eight-page report → business insights and UAT.

| Entity | Grain / coverage |
|---|---|
| Accounts | 100 account records; 45 distinct traders |
| Trades | 20,647 closed trade records |
| Account snapshots | 38,504 snapshot records |
| Daily risk | 5,025 account-day rows |
| Breach log | 997 logged event rows |
| Reward cycles | 500 cycle rows |
| Economic events | 300 event records |
| Policy versions | 20 version records |

The report uses account current state, closed-trade date, event date, and cycle-end date as distinct contexts. Account and event counts are not interchangeable. Policy logic represents the synthetic scenario, not current official firm rules.

## 4. KPI dictionary and unfiltered baseline

| Metric | Definition / context | Value |
|---|---|---:|
| Total accounts | Account rows | 100 |
| Total traders | Distinct traders | 45 |
| Evaluation pass rate | Passed / completed evaluations | 55/71 = 77.46% |
| Phase 1 → Phase 2 | Linked progression / starts | 30/45 = 66.67% |
| Phase 2 → Master | Linked progression / Phase 2 starts | 25/30 = 83.33% |
| Lifecycle conversion | Master / Phase 1 starts | 25/45 = 55.56% |
| Win rate | Winning / closed trades | 11,015/20,647 = 53.35% |
| Realized net P&L | Corrected realized measure including signed commission and swap | $323,298.41 |
| News-adjusted P&L | Realized P&L less modeled news deduction | $316,430.79 |
| Profit factor | Gross winning / absolute gross losing realized P&L | 1.34 |
| Expectancy | Realized P&L / closed trades | $15.66 |
| Account breach rate | Current breached account count / all accounts | 18/100 = 18% |
| Near-breach rate | Near-breach accounts / all accounts | 19/100 = 19% |
| Active near-breach rate | Active near-breach / active accounts | 4/18 = 22.22% |
| Average peak daily-loss use | Average account peak relative to daily allowance | 41.51% |
| Average peak max-loss use | Average account peak relative to overall allowance | 18.14% |
| Hard event share | Hard events / hard and soft breach events | 18/866 = 2.08% |
| Reward eligibility | Eligible / evaluated cycles | 95/486 = 19.55% |
| Requested trader reward | Requested, not confirmed paid; excludes superseded cycles | $68,935.87 |
| QA instance PASS rate | PASS / applicable instances | 81,928/82,799 = 98.95% |

Note: the insights report's $297,431.89 legacy Net_PnL differs from the final dashboard corrected realized measure. The final report additionally presents the modeled news-adjusted basis. Each must retain its own definition.

## 5. Business insights and recommended controls

| Observation | Proposed action | Monitor |
|---|---|---|
| Realized returns positive; monthly trend declined after April | Review instrument mix, execution costs and comparable time windows | Net P&L, profit factor, expectancy |
| Four active near-breach accounts | Define an escalation queue, review exposures and verify risk-rule thresholds | Active near-breach count and loss buffer |
| 751 master news events | Introduce policy-aware pre-event reminders and event review | News-rule events per relevant activity |
| 95 of 486 evaluated cycles eligible | Review eligibility reasons before requests are submitted | Eligibility and request-to-resolution workflow |
| Documented QA review items | Assign review ownership and capture reconciliation evidence | REVIEW backlog by check, new FAIL counts |

Suggested sequence: first 30 days baseline and ownership; days 31–60 pilot controls and review evidence; days 61–90 evaluate results and refine controls. No outcome or realized improvements are claimed.

## 6. Acceptance and limitations
Phase 09: owner reported all eight dashboard pages reviewed, eight final acceptance checks passed, PBIX saved and backup retained. Phase 10: business insights report completed by the owner. Phase 11: six UAT scenarios (executive, lifecycle, trading, risk/compliance, rewards, recommendations) reported PASS. The consolidated sign-off records this user-confirmed outcome, not an independent audit.

Phase 06 consolidated results comprise 10 check groups: 7 PASS and 3 PASS WITH REVIEW. 82,844 validation instances include 81,928 PASS, 871 REVIEW, 0 FAIL and 45 N/A. Review counts include reward deduction reconciliation (433), news deduction reconciliation (430) and trade timestamp consistency (8). These are not unique records; REVIEW does not become PASS by virtue of UAT approval.

Account-level peaks are measured relative to risk allowances, not account-equity drawdown percentages. Latest equity sums per-account latest snapshots, not a single synchronized point. Reward requests are not payments. Data is synthetic and cutoff coverage varies by entity. No causal effects, live integration, actual firm outcomes or production readiness are asserted.

## 7. Portfolio closure
Phase 12 deliverables include these documents, README, eight screenshots, case study, career drafts and an adapted source package. The owner retains the accepted original PBIX and backup. The packaged PBIP source uses adapted workbook paths and excludes local caches; it has not been independently opened/refreshed in Desktop. Public repository publication is optional and outside this prepared package until the owner elects to publish.
