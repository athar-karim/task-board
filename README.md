# Month-End Task Board

A personal task board for finance month-end work: tasks from email, Teams and calendar sorted into what needs you and what Claude can prepare, with a day plan, recurring close tasks, completed work, holidays and achievements, all on synthetic data held in your browser.

<p align="center">
  <a href="https://athar-karim.github.io/task-board/"><img src="https://img.shields.io/badge/Live%20Demo-Open%20in%20browser-0D9488?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Demo"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0F766E?style=for-the-badge" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Data-Synthetic-115E59?style=for-the-badge" alt="Data: Synthetic">
  <img src="https://img.shields.io/badge/JavaScript-No%20dependencies-134E4A?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript, no dependencies">
  <img src="https://img.shields.io/badge/Decision%20Frameworks-Portfolio-0F766E?style=for-the-badge" alt="Portfolio area: Decision Frameworks">
</p>

<p align="center">
  <a href="https://athar-karim.github.io/task-board/"><img src="https://athar-karim.github.io/img/task-board.png" alt="Month-End Task Board live demo preview" width="100%"></a>
</p>
<p align="center">
  <b><a href="https://athar-karim.github.io/task-board/">Try the Live Demo →</a></b><br>
  <sub>Runs in your browser on synthetic data · no install needed</sub>
</p>

## Why This Exists

Month-end work arrives from many places at once: email, Teams, calendar invites and recurring close duties. This board puts it in one place, sorts each day into what needs you, what to do today and what Claude can prepare, and keeps recurring close tasks, plans and completed work beside it.

## What It Covers

| Module | What It Shows |
| --- | --- |
| **Today** | Your day at a glance: overdue, due today, with Claude and waiting counts, Claude's questions, Needs You, Do Today and Claude Can Take lists, tidy-up suggestions, weekly Improve and Impact hours and a Friday wrap status note. |
| **Task Detail** | Each task with status, priority, due date, workstream, source, stakeholder, size and type, a suggested split between you and Claude, a plan, links and an activity history. |
| **Plan** | This week, next week and the two weeks after, with tasks placed by day against planned and free hours, and a re-plan control. |
| **Recurring** | The recurring work register by cadence (monthly, quarterly, annual), including the Nov-26 month-end sequence of bank reconciliations, close pack, KPI scorecard and receivables ageing review, plus tasks spotted as likely recurring. |
| **Completed** | Done tasks by year, with hours, task counts, busiest month and top workstream, and month-by-month hours by workstream. |
| **Holidays and Achievements** | Office closures from announcements, and an achievements view of work built over the years with a journey by stage. |
| **Sync and Refresh** | A sync panel with a simulated morning refresh; in the demo nothing is sent anywhere. |

**Screens in the Demo:** Today · Tasks · Plan · Recurring · Completed · Holidays · Achievements · About

## KPIs Covered

| KPI | What It Measures |
| --- | --- |
| **Overdue and Due Today** | Counts of tasks that are overdue or due today. |
| **Waiting and Needs You** | Counts of tasks waiting on someone and tasks that need the owner. |
| **Planned and Free Hours** | Hours planned against free hours by day across this week, next week and the two weeks after. |
| **Completed Hours and Task Counts** | Done tasks by year, with hours, task counts, busiest month and top workstream. |
| **Weekly Improve and Impact Hours** | Hours spent each week on improvement and impact work. |

## How It Works

```text
task-board/
├── index.html         # the demo: calculation logic, charts and interface (loads tasks.json)
├── tasks.json         # synthetic task, recurring, achievement and sync data loaded by index.html
├── docs/
│   └── methodology.md # decision supported, walkthrough, data limits and technical notes
├── README.md          # this file
└── LICENSE            # MIT licence
```

- **Small and self-contained.** `index.html` holds the logic, charts and interface, and loads its synthetic dataset from `tasks.json` in the same folder with `fetch()`. There are no packages or build tools.
- **Recalculates in the browser.** Changing an input or filter re-runs the logic on the page, so the method is open to inspection.
- **Built-in explanations.** The demo explains its inputs, rules and how to read each result, and flags exceptions for review. See [docs/methodology.md](docs/methodology.md) for the decision it supports, a walkthrough and its limits.
- **Only external request:** the Google Fonts stylesheet. No data is sent anywhere, and any browser storage stays local to your browser.

## Running Locally

```bash
git clone https://github.com/athar-karim/task-board.git
cd task-board
```

The demo loads `tasks.json` with `fetch()`, so serve the folder over HTTP rather than opening the file directly (browsers block `fetch()` from `file://` pages):

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

There is no install or build step. Keep `tasks.json` beside `index.html`.

## Data, Methodology, and Attribution

- **Synthetic data only.** Every figure is synthetic sample data generated for this demo. The companies, clients, people and amounts are invented, and nothing describes a real employer or real results.
- **How it was built.** My idea and method; an AI coding assistant helped execute, and I refined the result against the checks.
- **Scope.** This is a browser demonstration on synthetic data, not a production application or a release of any private workbook or service. The public fixture is illustrative. Browser changes are local; do not load real payroll or client task exports.
- **Methodology.** The decision this demo supports, a short walkthrough, data limits and technical notes are in [docs/methodology.md](docs/methodology.md).
- **Licence.** MIT. You can use and adapt this freely; please keep the copyright notice, which credits Athar Karim. See [LICENSE](LICENSE).

## More Systems by Athar Karim

| Repository | System | Live Demo |
| --- | --- | --- |
| [revenue-forecasting-engine](https://github.com/athar-karim/revenue-forecasting-engine) | Line-Level Revenue Forecaster | [Open](https://athar-karim.github.io/forecasting-engine/) |
| [revenue-flash-dashboard](https://github.com/athar-karim/revenue-flash-dashboard) | Monthly Revenue Flash | [Open](https://athar-karim.github.io/revenue-flash/) |
| [order-to-billing-revenue-assurance](https://github.com/athar-karim/order-to-billing-revenue-assurance) | Order to Billing Revenue Assurance Check | [Open](https://athar-karim.github.io/order-to-billing-check/) |
| [compensation-review-model](https://github.com/athar-karim/compensation-review-model) | Compensation Review Model (Hand-Built in Excel) | [Open](https://athar-karim.github.io/compensation-review/) |
| [workforce-analytics-dashboard](https://github.com/athar-karim/workforce-analytics-dashboard) | Workforce and Engagement Dashboard (Hand-Built in Excel) | [Open](https://athar-karim.github.io/workforce-dashboard/) |
| [acquisition-payback](https://github.com/athar-karim/acquisition-payback) | Acquisition Cost and Payback by Cohort | [Open](https://athar-karim.github.io/acquisition-payback/) |
| [attrition-cost](https://github.com/athar-karim/attrition-cost) | Attrition and Replacement Cost (Hand-Built in Excel) | [Open](https://athar-karim.github.io/attrition-cost/) |
| [benefits-toolkit](https://github.com/athar-karim/benefits-toolkit) | Benefits Design Toolkit (Hand-Built in Excel) | [Open](https://athar-karim.github.io/benefits-toolkit/) |
| [billing-code-and-uptake-map](https://github.com/athar-karim/billing-code-and-uptake-map) | Billing Code Tree and Uptake Map | [Open](https://athar-karim.github.io/billing-code-and-uptake-map/) |
| [c-steam-delegation](https://github.com/athar-karim/c-steam-delegation) | C-STEAM Task Delegation Kit | [Open](https://athar-karim.github.io/c-steam-delegation/) |
| [decision-split](https://github.com/athar-karim/decision-split) | Decision Split for Reports | [Open](https://athar-karim.github.io/decision-split/) |
| [executive-summary](https://github.com/athar-karim/executive-summary) | Client Revenue Executive Summary | [Open](https://athar-karim.github.io/executive-summary/) |
| [forecast-accuracy-scorecard](https://github.com/athar-karim/forecast-accuracy-scorecard) | Forecast Accuracy Scorecard | [Open](https://athar-karim.github.io/forecast-accuracy-scorecard/) |
| [invoice-variance-commentary](https://github.com/athar-karim/invoice-variance-commentary) | Invoice Variance Commentary | [Open](https://athar-karim.github.io/invoice-variance-commentary/) |
| [key-person-capacity](https://github.com/athar-karim/key-person-capacity) | Key-Person Capacity Check | [Open](https://athar-karim.github.io/key-person-capacity/) |
| [managed-services-revenue-check](https://github.com/athar-karim/managed-services-revenue-check) | Managed-Services Revenue Check | [Open](https://athar-karim.github.io/managed-services-revenue-check/) |
| [nine-box-talent-grid](https://github.com/athar-karim/nine-box-talent-grid) | Nine-Box Talent Grid with Budget Weights | [Open](https://athar-karim.github.io/nine-box-talent-grid/) |
| [position-priority-score](https://github.com/athar-karim/position-priority-score) | Position Priority Score | [Open](https://athar-karim.github.io/position-priority-score/) |
| [price-increase-impact](https://github.com/athar-karim/price-increase-impact) | Price-Increase Impact and Letter Campaign | [Open](https://athar-karim.github.io/price-increase-impact/) |
| [problem-register](https://github.com/athar-karim/problem-register) | Problem Register | [Open](https://athar-karim.github.io/problem-register/) |
| [revenue-ambition-bridge](https://github.com/athar-karim/revenue-ambition-bridge) | Revenue Ambition Planner | [Open](https://athar-karim.github.io/revenue-ambition-bridge/) |
| [athar-karim.github.io](https://github.com/athar-karim/athar-karim.github.io) | Source for the Portfolio Site and All Live Browser Demos | [Open](https://athar-karim.github.io/) |

**Full Portfolio:** [athar-karim.github.io](https://athar-karim.github.io/) (26 systems) · [CV (PDF)](https://athar-karim.github.io/Athar-Karim-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/athar-karim/) · [GitHub Profile](https://github.com/athar-karim)
