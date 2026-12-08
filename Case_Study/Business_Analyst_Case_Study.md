# Business Analyst Case Study
## ApexFund Capital — Risk Intelligence & Analytics

**Problem.** A simulated proprietary trading operation needs an integrated view of evaluation progression, profitability, rule breaches, risk and rewards. Without shared definitions, users can confuse account records with traders, alerts with actual breaches, and requested rewards with payments.

**Objective.** Translate those business questions into defensible KPIs, a usable Power BI decision-support model and clear acceptance evidence.

**Approach.**
1. Define stakeholders, the analytical scope, account lifecycle and modeled risk/reward rules.
2. Structure an Excel synthetic dataset at appropriate grains, prepare data in Power Query and identify reconciliation requirements.
3. Build the semantic model and DAX measures with explicit denominators and the appropriate account/date context.
4. Design eight report pages with filters, navigation, trends and KPI cards.
5. Interpret results, recommend controls, record QA limitations and obtain owner-reported acceptance of six UAT scenarios.

**Results demonstrated.**

- 100 accounts and 45 traders: 55 of 71 completed evaluations passed (77.46%); 25 master accounts.
- 20,647 closed trades, 53.35% win rate, $323,298.41 realized net P&L and $316,430.79 news-adjusted P&L.
- 19 near-breach accounts, four currently active near-breach accounts, and a current account breach rate of 18%.
- 866 breach events and 131 advisory alerts, with 751 master news events.
- 95 of 486 evaluated reward cycles eligible (19.55%); $68,935.87 in requested trader rewards, not confirmed payments.
- 81,928 applicable PASS instances, 871 documented REVIEW instances and zero FAIL; 45 N/A excluded from the 98.95% pass rate denominator.

**Recommended actions.** Prioritize the active near-breach queue, review news-policy exposure, compare profitability on consistent time windows, and root-cause reward ineligibility. Maintain a controlled review backlog instead of suppressing unresolved evidence.

**Value demonstrated.** A consolidated, traceable prototype supports decision conversations with transparent definitions and a clear distinction between business findings and quality limitations. This is a synthetic portfolio case; the proposed interventions were not deployed and no real-world impact is claimed.

**Artifacts:** [Dashboard gallery](../README.md#dashboard-walkthrough), [final documentation](../Documentation/Final_Project_Documentation.md), [insights report](../Documentation/ApexFund_Capital_Business_Insights_Report.pdf), [acceptance sign-off](../Documentation/ApexFund_Capital_Final_UAT_Signoff.pdf).
