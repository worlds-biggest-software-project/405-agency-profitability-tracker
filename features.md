# Agency Profitability Tracker — Feature & Functionality Survey

> Candidate #405 · Researched: 2026-05-03

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| Productive | PSA / Project Management | SaaS (subscription) | https://productive.io |
| Kantata | Enterprise PSA | SaaS (subscription) | https://www.kantata.com/psa |
| Scoro | All-in-one PSA + CRM | SaaS (per-user/month, ~$19.90–$50+) | https://www.scoro.com |
| Accelo | PSA / Quote-to-Cash | SaaS (per-user, $20–$90+; min 5–10 seats) | https://www.accelo.com |
| Float | Resource Management + Profitability | SaaS (subscription) | https://www.float.com |
| Runn | Real-time Resource Planning | SaaS (subscription) | https://www.runn.io |
| BigTime | Time Tracking + Project Financials | SaaS (subscription) | https://www.bigtime.net |
| Resource Guru | Scheduling + Utilization Tracking | SaaS ($2.50–$6.65/user/month, annual billing) | https://resourceguruapp.com |
| Wrike | Enterprise Project Management + PS | SaaS (per-user subscription) | https://www.wrike.com/professional-services-management |
| Tempo Timesheets | Jira-native Time Tracking | SaaS plug-in / Marketplace | https://www.tempo.io |
| ProWorkflow | Project Management + Profitability | SaaS (subscription) | https://proworkflow.com |
| Odoo | Open-source ERP + Project Module | Open-source (LGPL); SaaS available | https://www.odoo.com |
| Teamwork | Project + Resource Management | SaaS (per-project subscription) | https://www.teamwork.com |
| Harvest | Time Tracking + Invoicing | SaaS (subscription) | https://www.getharvest.com |
| Toggl Track | Time Tracking + Reporting | SaaS (per-workspace subscription) | https://toggl.com/track |
| Monday.com | Work OS (customizable for PSA) | SaaS (per-user/board) | https://monday.com |
| Kimble PSA | Cloud PSA | SaaS (subscription) | https://www.kimble.com |

## Feature Analysis by Solution

### Productive

**Core features**
- Real-time profit margin monitoring for each tracked hour
- Budget overrun forecasting and custom alerts
- Resource grouping by skills, teams, and departments
- Overhead cost allocation across projects/clients/services
- Interactive profitability dashboards by profit center

**Differentiating features**
- Built by former agency operators; strong focus on utilization patterns
- Overhead spread across budgets (facility costs, non-billable time)
- Freelancer and expense reimbursement tracking within profitability calcs
- Utilization forecasting to guide hiring decisions

**UX patterns**
- Dashboard-first interface; visual profit center breakdowns
- Real-time budget monitoring surfaces margin risk
- Filters by project, client, or custom parameters
- Free 14-day trial (no credit card)

**Integration points**
- Custom fields for team/skill grouping
- (Specific API/webhook documentation not available in sources)

**Known gaps**
- Documentation of API capabilities not publicly detailed
- Integration ecosystem not extensively documented

**Licence / IP notes**
- SaaS subscription model; no licensing restrictions specified
- No patented features identified

---

### Kantata (formerly Mavenlink)

**Core features**
- AI-powered resource scheduling and forecasting
- Real-time profitability visibility at role, service, and project level
- Project accounting linked to delivery and revenue recognition
- Proposal modeler for margin-aware quoting
- Budget vs. actuals tracking with cost/margin insights
- Two product variants: Kantata OX (standalone) and Kantata SX (Salesforce-native)

**Differentiating features**
- Native Salesforce integration (Kantata SX)
- AI-driven insights and real-time performance visibility
- Unified "single source of truth" combining delivery, resources, and financials
- Role and service-level margin granularity

**UX patterns**
- Real-time dashboards with KPI-focused displays
- Scenario planning for resource allocation
- Integrated proposal/estimating workflows

**Integration points**
- Salesforce native (Kantata SX)
- Kantata OX: standard SaaS integrations (not fully documented)
- API-driven architecture mentioned but details not publicly disclosed

**Known gaps**
- Pricing and licensing terms require sales contact
- Customization capabilities vary by product tier
- Feature depth not explicitly detailed on public pages

**Licence / IP notes**
- SaaS subscription model; custom deployment options available
- Merger of Mavenlink + Kimble PSA (2021) for scale
- No known patented features; standard PSA IP model

---

### Scoro

**Core features**
- Budget burn and profitability forecasting in real-time
- Margin tracking at role, service, and project level
- Role-level cost tracking and deliverable breakdowns
- Invoice generation and revenue recognition
- Integrated CRM alongside project management
- Financial forecasting based on committed work and sales pipeline

**Differentiating features**
- Role-level cost tracking enables margin-aware quoting
- Native forecasting of revenue, cost burn, and project profit
- Integrated CRM reduces tool sprawl
- Links operational activity to financial outcomes for pricing decisions

**UX patterns**
- All-in-one dashboard; cost, revenue, and profit visible together
- Drag-and-drop task/role assignment with instant margin impact
- Role-based filtering for margin analysis
- Per-user/month pricing ($19.90+) enables flexible scaling

**Integration points**
- QuickBooks, Xero integrations for accounting sync
- Jira, GitHub integrations for task tracking
- Slack, Microsoft Teams for notifications
- API available for custom integrations

**Known gaps**
- Profitability workflows may require custom fields
- Setup and customization require guidance for non-technical teams

**Licence / IP notes**
- SaaS subscription; per-user/month model ($19.90–$50+)
- No licensing exclusivity or patent concerns identified
- Includes CRM, time tracking, and invoicing in unified platform

---

### Accelo

**Core features**
- Real-time profitability tracking with task-level granularity
- Project/task financial data tied to resource costs and margins
- Dashboard visualization for multi-project margin monitoring
- Full project lifecycle: quoting, delivery, invoicing
- Financial forecasting tied to resource allocation

**Differentiating features**
- Granular profitability (task + resource cost + margin) in one view
- Action-oriented warnings when margins erode
- Full quote-to-cash workflow
- Early intervention capabilities (unlike competitors that show data only post-project)

**UX patterns**
- Visual dashboards with profitability trends
- Task-level cost and margin attribution
- Integration of delivery performance with revenue recognition
- Upcoming: financial forecasting based on resource assignments

**Integration points**
- Quote-to-cash pipeline
- Custom project/contract types (one-time, recurring, retainer, ad-hoc)
- Integration ecosystem not fully documented in public materials

**Known gaps**
- Complex customization requires external consulting (cost: $2K–$10K)
- Setup overhead limits self-serve adoption
- Integration depth not transparently documented

**Licence / IP notes**
- SaaS subscription; hidden pricing (requires sales contact)
- Estimated $20–$90/user/month with 5–10 seat minimums
- 7-day trial available; no credit card required
- Custom deployment and implementation costs apply

---

### Float

**Core features**
- Cost and bill rate tracking with real-time margin calculation
- Profitability tracking during project execution (not retroactive)
- Estimate vs. actuals comparison (baseline, scheduled, logged hours)
- Skills-based resource allocation
- Resource capacity visualization against project demand
- Integrated time tracking with pre-filled timesheets

**Differentiating features**
- Cost and bill rates assigned to every role; margins visible in real-time
- Estimate anchoring: lock baseline estimates to measure plan vs. reality
- Expense integration upfront (reduces hidden margin erosion)
- Designed for creative/design agencies; strong for margin-aware scheduling

**UX patterns**
- Drag-and-drop resource scheduling with margin impact visualization
- Simple rate assignment UI (no complex multi-level rate hierarchies)
- Real-time margin trending (scheduled vs. logged hours)
- Course-correction during execution, not post-mortem analysis

**Integration points**
- Time tracking integrations
- Basic reporting and export capabilities
- API not prominently documented

**Known gaps**
- Limited to resource scheduling + profitability; lacks billing/invoicing
- PSA depth not as comprehensive as Kantata, Scoro

**Licence / IP notes**
- SaaS subscription model
- No licensing restrictions or patent concerns identified
- Freemium option available

---

### Runn

**Core features**
- Real-time utilization tracking (individual and team level)
- Capacity vs. utilization metrics by week, month, quarter
- Skills-based resource filtering and assignment
- Leadership dashboards (Capacity, Workforce, Utilization, Performance)
- Scenario planning: model different staffing/allocation scenarios
- Heatmaps for spotting over- and under-utilization

**Differentiating features**
- Specialized for IT Services; particularly strong on skills-based planning
- Scenario planning enables "what-if" analysis for staffing
- Real-time capacity visibility (60,000+ users at major enterprises)
- Visual heatmaps reduce cognitive load vs. tabular reports

**UX patterns**
- Dashboard-centric; four pre-built real-time dashboards
- Scenario side-by-side comparison
- Filter by org level, team, individual resource
- Customizable reporting (show metrics that matter to your business)

**Integration points**
- Time tracking integrations
- Reporting and export
- API available for custom scenarios

**Known gaps**
- Focuses on utilization; less integrated with billing/profitability reporting
- Margin analysis requires separate time/cost data integration
- Not a full PSA platform

**Licence / IP notes**
- SaaS subscription model
- No licensing restrictions identified
- SOC 2 Type II compliant

---

### BigTime

**Core features**
- Automated margin calculation (gross, net, operating profit)
- Time and expense entry with autofill and smart presets
- Project Finances: unified costs, revenue, and profit visibility
- AI-powered financial forecasting (revenue, margin risk, staffing needs)
- Real-time overhead tracking across all revenue streams
- Profitability analysis at client, project, and service level

**Differentiating features**
- Integrated AI for predictive margin and staffing insights
- Automatic association of time/expense entries to live projects
- Historical data powering forecasting (15+ years of PSA maturity)
- Eliminates reconciliation delays through real-time linkage

**UX patterns**
- Fast time entry (seconds to capture hours/expenses)
- Real-time financial dashboards
- Historical performance comparison
- AI-driven recommendations for staffing/pricing

**Integration points**
- Jira integration for development teams
- QuickBooks, Xero for accounting
- Custom integrations via API
- Expense management built-in

**Known gaps**
- Resource scheduling/capacity management limited
- Heavy emphasis on financials may complicate non-financial workflows

**Licence / IP notes**
- SaaS subscription model
- Long-established player (15+ years); no patent concerns identified
- Enterprise-grade with scalable architecture

---

### Resource Guru

**Core features**
- Drag-and-drop resource scheduling
- Utilization rate tracking (billable vs. non-billable; overtime; time off)
- Color-coded project and activity filtering
- Heatmaps for over/under-utilization visualization
- Timesheet module for tracking actual vs. scheduled
- Flexible reporting by week, month, quarter

**Differentiating features**
- Ultra-lightweight scheduling compared to full PSA platforms
- Trusted by 60,000+ at NASA, Accenture, CNN
- Heatmaps as visual pattern detection (vs. tabular dashboards)
- Minimal training overhead

**UX patterns**
- Simple drag-and-drop interface
- Color-coding for quick visual scanning
- Heatmaps surface capacity issues at a glance
- Reporting personalization by role/stakeholder

**Integration points**
- Timesheet module integrations
- Time tracking integrations
- Basic export capabilities
- API not prominently featured

**Known gaps**
- No built-in profitability calculation
- No billing or invoicing
- Limited project management features
- Designed for scheduling, not financial analysis

**Licence / IP notes**
- SaaS subscription; three tiers ($2.50–$6.65/user/month, annual billing)
- Grasshopper (basic), Blackbelt (advanced), Master (full access)
- Enterprise custom pricing available
- No licensing exclusivity identified

---

### Wrike

**Core features**
- Bill, cost, and financial rates for projects
- Time tracking with timesheet approvals
- Workload charts for capacity planning and margin optimization
- Budget vs. actual tracking with custom calculated fields
- Pre-configured dashboard templates (utilization, profitability, productivity)
- Integration with QuickBooks for automated invoicing

**Differentiating features**
- Enterprise-grade resource management
- QuickBooks integration reduces accounting cycle
- Timesheet approval workflow ensures accuracy
- Pre-built templates for PS use cases (new in recent releases)

**UX patterns**
- Workload charts show utilization trends
- Financial fields embedded in project plan
- Dashboard templates reduce setup friction
- Approval workflows for governance

**Integration points**
- QuickBooks integrations (invoicing sync)
- Task tracking (Jira, GitHub)
- API for custom integrations
- Zapier and other workflow automation

**Known gaps**
- Financial depth not as sophisticated as Kantata/Scoro
- Margin forecasting requires custom setup
- Resource scheduling capabilities less advanced than Float/Runn

**Licence / IP notes**
- SaaS subscription; per-user pricing model
- Designed for enterprises (50+ seats typical)
- No licensing restrictions identified

---

### Tempo Timesheets (Jira add-on)

**Core features**
- Jira-native time tracking (seamless with sprints, epics, issues)
- Billable vs. non-billable hour classification
- Cost management: compare hours billed to expenses incurred
- Resource planning (Capacity Planner integration)
- Logged Time reports for utilization measurement
- Client, project, and team member profitability comparisons

**Differentiating features**
- Jira-native: no context switching for development teams
- Capacity Planner pairing aligns time tracking with resource planning
- Seamless cost management (billable hours vs. delivery costs)
- Development/engineering team focus

**UX patterns**
- Log time directly in Jira tickets
- Sprint-based forecasting
- Capacity Planner workload visualization
- Reports by client/project/team

**Integration points**
- Jira native
- Capacity Planner (Tempo product family)
- Standard time-tracking plugins

**Known gaps**
- Jira dependency may limit adoption outside development teams
- Margin forecasting not native; requires external cost data
- Limited to Atlassian ecosystem

**Licence / IP notes**
- SaaS plug-in; Atlassian Marketplace
- Per-user or workspace subscription model
- No patented features; standard Jira plugin architecture

---

### ProWorkflow

**Core features**
- Live profitability tracking (assign rates, set budgets/expenses, track time)
- Live stopwatch, drag-and-drop time blocks, manual time entries
- Expense tracking with categorization and rate libraries
- Quote generation and invoice creation from actuals
- Material and labor cost tracking
- Live project cost reports embedded on project pages

**Differentiating features**
- Ultra-lightweight financial tracking compared to enterprise PSA
- Rate libraries for standardized cost/labor/material rates
- Quotes-to-invoicing workflow integrated
- Built for architecture, engineering, professional services SMBs

**UX patterns**
- Live stopwatch reduces friction for time entry
- Drag-and-drop time blocks for batch entry
- Cost/budget visibility on project page (not dashboard-only)
- Rate libraries pre-populate estimates

**Integration points**
- Xero, QuickBooks integration for accounting sync
- Time tracking integrations
- Basic API

**Known gaps**
- Less sophisticated than PSA platforms (Kantata, Scoro)
- Resource scheduling limited
- Overhead allocation not explicitly detailed

**Licence / IP notes**
- SaaS subscription model
- SMB-focused pricing (lower cost than enterprise PSA)
- No patent concerns identified

---

### Odoo

**Core features**
- Native project profitability module (core feature)
- Interactive dashboard: margins, cost performance, revenue trends
- Cost breakdown: Team work cost, employee expenses, vendor costs, other
- Refresh-on-demand profitability reports
- Revenue and cost section comparison (same cost object both sides)
- Download reports in XLSX format
- Fully open-source; deploy on-premise or cloud

**Differentiating features**
- Open-source (LGPL); no vendor lock-in
- Fully integrated ERP (accounting, HR, inventory, CRM all native)
- Customizable cost categories
- On-premise deployment option
- Community-driven extensions

**UX patterns**
- Dashboard-centric KPI view
- Drill-down into cost categories
- Side-by-side revenue/cost comparison
- Export for external analysis

**Integration points**
- Native: accounting, HR, inventory, CRM, sales
- API for custom extensions
- Community marketplace for add-ons
- On-premise deployment options

**Known gaps**
- Resource scheduling/capacity planning not as mature as Float/Runn
- Profitability module requires Odoo subscription or self-hosting setup
- Community support vs. commercial SaaS support model

**Licence / IP notes**
- Open-source LGPL licence (free to use, modify, distribute)
- Commercial SaaS available through Odoo
- Community edition free; Enterprise paid
- No patent concerns; open-source IP model

---

### Teamwork

**Core features**
- Real-time Profitability Report (project, user, customizable)
- AI Forecaster: instant profitability predictions
- Resource Scheduler: month/quarter/year planning
- Custom rate, profit margin, and billable time benchmarks
- Cost and billable rate tracking per user
- Profitability analysis at client, project, service level

**Differentiating features**
- AI Forecaster for instant profitability predictions (based on historical data)
- Resource Scheduler with tentative scenarios and placeholder resources
- Integrated profitability reporting (not an add-on)
- Strong for mid-market PS firms

**UX patterns**
- Profitability Report: real-time, at-a-glance, customizable
- AI-driven forecasting reduces manual analysis
- Scenario planning for resource allocation
- Capacity risk identification (visual indicators)

**Integration points**
- Time tracking integrations
- Accounting integrations
- API for custom workflows
- Zapier and other automation

**Known gaps**
- User reports indicate profitability reporting setup can be complex
- Resource scheduling less visual than Float/Runn
- Margin forecasting requires accurate historical cost data

**Licence / IP notes**
- SaaS subscription; per-project and per-user models
- Mid-market pricing (less expensive than enterprise PSA)
- No licensing restrictions identified

---

### Harvest

**Core features**
- Profitability Report (by client, project, team member)
- Revenue, cost, profit, profit margin visibility
- Time tracking with pre-filled timesheets
- Budget monitoring (real-time updates)
- Billable hours tracker
- Visual reports: spend breakdown, costs by project

**Differentiating features**
- Simple, lightweight profitability reporting
- Time tracking deeply integrated with profitability data
- Premium Plan includes profitability reporting
- Designed for small-to-medium teams

**UX patterns**
- Time tracking built-in (no separate tool)
- Profitability Report shows ROI by team member
- Budget vs. actuals in real-time
- Visual spend breakdown

**Integration points**
- Time tracking native
- Invoicing integration
- Basic API
- Zapier and automation

**Known gaps**
- Resource scheduling not native
- Profitability forecasting limited
- Best for T&M projects; less sophisticated for fixed-price work

**Licence / IP notes**
- SaaS subscription; Free, Standard, Premium plans
- Premium includes profitability reporting
- No licensing restrictions identified

---

### Toggl Track

**Core features**
- Time tracking (web, desktop, mobile, browser extension)
- Profitability reports at project, task, client, member, team level
- Customizable Profitability Report with labor costs
- Scheduled reporting (auto-delivery)
- Invoice generation from Toggl
- Billable rate assignment (workspace, team, project, task level)

**Differentiating features**
- Multi-platform time tracking (desktop, mobile, web, browser)
- Offline tracking with sync
- Customizable reporting (build reports in clicks)
- Labor cost configuration at granular levels

**UX patterns**
- Simple timer or manual mode
- Real-time sync across devices
- Profitability Report evolution (former Insights view)
- Scheduled report delivery

**Integration points**
- Invoice generation
- Time tracking across devices
- Jira, Asana, GitHub integrations
- API for custom workflows

**Known gaps**
- Resource scheduling not included
- Overhead allocation not native
- Designed for time tracking; PSA functionality limited

**Licence / IP notes**
- SaaS subscription; per-workspace model
- Free, Standard, Premium plans
- No licensing restrictions identified

---

### Monday.com

**Core features**
- Budget vs. actual tracking for projects
- Revenue forecasting based on project timelines and resource effort
- Billable hours tracking and utilization monitoring
- Custom dashboards (KPIs, utilization, revenue, costs)
- Work-OS enables customization (project management + financial fields)
- Real-time margin and burn rate dashboards

**Differentiating features**
- Flexible customization via Work-OS platform
- Timeline-based revenue forecasting (months in advance)
- Integrated CRM for deal tracking
- Visual workflow builder for custom processes

**UX patterns**
- Customizable cards and boards
- Budget columns directly in project plan
- Cost per task visualization
- Custom dashboard builder

**Integration points**
- CRM features for deal tracking
- Time tracking integrations (via apps)
- Zapier and workflow automation
- API for custom integrations

**Known gaps**
- Profitability less sophisticated than Kantata/Scoro
- Overhead allocation not built-in
- Requires customization for full PSA workflow

**Licence / IP notes**
- SaaS subscription; per-user/board model
- Freemium option available
- Work-OS platform proprietary to Monday

---

### Kimble PSA

**Core features**
- Resource scheduling and planning
- Skills-based resource matching
- Project financial transparency (profitability, cash flow)
- Billable utilization optimization
- Resource demand/supply forecasting
- Comprehensive financial tools (project P&L visibility)

**Differentiating features**
- Built for resource-intensive services (consulting, engineering)
- Skills-based matching reduces staffing friction
- Demand/supply forecasting guides hiring
- Integrated with project financials

**UX patterns**
- Resource scheduling interface
- Skills-based filtering
- Project P&L dashboard
- Capacity forecasting

**Integration points**
- Standard PSA integrations (not fully documented)
- Azure Marketplace available
- API likely available (not prominently featured)

**Known gaps**
- Pricing and licensing not transparently published
- Feature detail not as clear as competitors
- Merged into Kantata (2021); unclear if standalone development continues

**Licence / IP notes**
- SaaS subscription (merged into Kantata platform)
- Likely no patent concerns; standard PSA model
- Azure Marketplace availability

---

## Cross-Cutting Feature Themes

### Table-Stakes Features

- **Real-time profitability tracking**: All modern PSA/profitability tools offer dashboard visibility into margins during project execution
- **Time and expense tracking**: Core data input; nearly universal
- **Budget vs. actuals comparison**: Standard for identifying overruns
- **Project-level cost and revenue visibility**: Minimum viable PSA feature
- **Billable vs. non-billable time classification**: Required for accurate margin calculation
- **User/role-level cost rates**: Enables granular margin tracking
- **Basic reporting and export**: Dashboards, charts, XLSX export
- **Integration with accounting tools**: QuickBooks, Xero sync for invoicing
- **Resource utilization metrics**: Individual and team-level visibility

### Differentiating Features

- **Margin forecasting with AI/ML**: BigTime, Teamwork (AI Forecaster), Kantata (AI-powered insights)
- **Real-time margin trending during execution**: Float, Scoro, Productive (during, not post-project)
- **Role-level cost and margin tracking**: Scoro, Wrike, BigTime (fine-grained visibility)
- **Scenario planning and what-if analysis**: Runn, Teamwork, Kantata (model staffing changes)
- **Overhead and burden rate allocation**: Productive, Accelo (spread indirect costs across projects)
- **Quote-to-cash integrated workflow**: Accelo, ProWorkflow (full pipeline)
- **Skills-based resource matching**: Runn, Kimble (reduce manual scheduling)
- **Native Salesforce integration**: Kantata SX (vs. API-based competitors)
- **Visual heatmaps for capacity**: Resource Guru, Runn (vs. tabular dashboards)
- **Granular task + resource cost linkage**: Accelo (task-level profitability)
- **Integrated CRM**: Scoro, Monday.com (deal tracking + project delivery)
- **Open-source with on-premise option**: Odoo (vs. pure SaaS)
- **Jira-native integration**: Tempo (seamless for dev teams)

### Underserved Areas / Opportunities

- **Automated overhead and burden rate calculation**: Most tools require manual configuration; few auto-calculate based on facility costs, benefits, taxes
  - Opportunity: Smart overhead engine that learns allocation patterns from historical data
  
- **Margin targeting and variance analysis**: Limited guidance on "what should margins be?" and "why did we miss targets?"
  - Opportunity: Industry benchmarking, margin targets by service line, automatic variance alerts
  
- **Proposal risk assessment**: Tools estimate margins but don't assess estimation accuracy or project risk in advance
  - Opportunity: ML-powered proposal scoring based on scope, team skill match, historical estimation errors
  
- **Pricing intelligence and rate optimization**: Most tools show "what happened" but not "what to charge next time"
  - Opportunity: Dynamic rate recommendations based on demand, utilization, margin targets
  
- **Subcontracting and vendor cost tracking**: Freelancers and subcontractors mentioned but not deeply integrated
  - Opportunity: Unified cost tracking for internal, freelance, and vendor resources
  
- **Client profitability segmentation**: Tools track by client but don't segment by size, complexity, retention value
  - Opportunity: Client lifetime value + profitability correlation; churn risk scoring
  
- **Utilization forecasting and hiring recommendations**: Resource Guru, Runn show capacity; few recommend "hire 2 engineers in Q3"
  - Opportunity: Capacity forecasting tied to hiring timeline, training ramp, and margin impact
  
- **Estimation accuracy tracking and learning**: Tools track actuals but don't systematically improve estimates
  - Opportunity: ML-powered estimation based on scope similarity, team skill match, delivery method
  
- **Integration of delivery quality/scope creep with margins**: Tools don't link change orders, scope creep, or rework to profitability
  - Opportunity: Scope change tracking, change order automation, profitability impact quantification
  
- **Role-based margin targets and accountability**: Few tools assign margin responsibility to specific team members/managers
  - Opportunity: Role-level margin targets, accountability dashboards, bonus/incentive tracking

### AI-Augmentation Candidates

- **Automated overhead allocation and burden rate calculation**: ML models learn facility costs, benefits, allocations from historical GL data → auto-allocate to projects
  - Manual today; AI can systematize and improve allocation accuracy
  
- **Profitability forecasting and margin risk scoring**: Predict project margin trajectory from early execution signals (% complete vs. % budget burned)
  - Manual trend analysis today; AI can surface emerging risks weeks earlier
  
- **Proposal risk assessment and estimation accuracy**: Score proposals before kickoff based on scope, team skill match, similar past projects
  - Gut feel/senior review today; AI can systematize and improve estimation quality
  
- **Dynamic rate optimization and pricing intelligence**: Recommend billing rates based on demand, utilization, margin targets, competitive rates
  - Manual rate review today; AI can optimize for both profitability and market competitiveness
  
- **Automated change order detection and scope creep flagging**: Analyze timesheet entries, task descriptions, change logs to detect undocumented scope
  - Manual monitoring today; AI can flag patterns suggesting scope creep early
  
- **Resource-to-project matching and skill gap identification**: Match available resources to project requirements; flag skill gaps before assignment
  - Manual scheduling today; AI can systematize based on skills, availability, historical performance
  
- **Utilization forecasting and hiring recommendations**: Predict capacity gaps 6-12 months out; recommend hiring timing, role, skill levels
  - Basic capacity trending today; AI can model hiring impact on margin, growth, and retention
  
- **Margin target setting and benchmarking**: Recommend margin targets by service line, project type, client segment based on industry benchmarks, historical performance
  - Historical analysis today; AI can incorporate market data, peer benchmarks, growth strategy
  
- **Invoice optimization and revenue realization**: Identify unbilled hours, disputed invoices, and payment delays; recommend invoice timing and language
  - Manual finance review today; AI can proactively flag realization risks

## Legal & IP Summary

No significant intellectual property, patent, or licensing conflicts were identified across the solutions analysed. All major commercial platforms operate under standard SaaS subscription models with no disclosed patent infringement risks. Open-source options (Odoo, community-driven PSA tools) operate under permissive or copyleft licences (LGPL) with no restrictions on derivative works or commercial use. No solution claimed unique patented methodologies for profitability tracking, margin forecasting, or overhead allocation—these capabilities are industry-standard, implemented through business logic rather than protected algorithms. Integration ecosystems (Jira, Salesforce, QuickBooks) are governed by established integration agreements; no exclusive IP concerns identified.

---

## Recommended Feature Scope

### Must-have (MVP)

- Real-time project profitability dashboard (margin, cost, revenue at a glance)
- Time and expense tracking with billable/non-billable classification
- User/role cost rate assignment and management
- Budget vs. actuals comparison with visual indicators
- Overhead allocation (facility costs, non-billable time) spread across projects
- Integration with accounting tools (QuickBooks, Xero export)
- Basic profitability reporting (by project, client, service line)

### Should-have (v1.1)

- Margin forecasting: predict project margin trajectory from early execution signals
- Utilization metrics: individual and team-level capacity vs. scheduled work
- Scenario planning: model staffing changes and cost impact on margins
- Role-level margin targets and variance tracking
- Proposal risk scoring: estimate accuracy prediction before project kickoff
- Client profitability segmentation (by size, complexity, retention risk)
- Visual heatmaps for capacity over/under-utilization

### Nice-to-have (Backlog)

- AI-powered overhead allocation learning (auto-calibrate allocation rates)
- Dynamic rate optimization based on demand and margin targets
- Integrated subcontracting and vendor cost tracking
- Estimation accuracy feedback loop (improve future estimates based on historical data)
- Change order automation and scope creep detection
- Utilization forecasting with hiring recommendations
- Integration with project management tools (Jira, Monday.com, Asana)
- Client portal for project/budget visibility

---

## Sources

- [Productive.io Profitability Features](https://productive.io/profitability/)
- [Kantata PSA — Professional Services Automation](https://www.kantata.com/psa)
- [Scoro Professional Services Automation](https://www.scoro.com)
- [Scoro Project Cost Management](https://www.scoro.com/features/cost-management/)
- [Scoro Resource Management](https://www.scoro.com/features/planning-resources/)
- [Scoro Margin and Markup Help](https://support.scoro.com/hc/en-us/articles/12851743097101-Margin-and-markup)
- [Accelo Project Profitability Analysis](https://www.accelo.com/project-management/project-profitability-analysis)
- [Float.com Finance & Estimates](https://www.float.com/finance-estimates)
- [Float Track Project Profitability](https://www.float.com/whats-new/track-project-profitability-using-cost-bill-rates)
- [Runn Resource Management Software](https://www.runn.io/resource-management)
- [Runn 7 Best Resource Utilization Tools](https://www.runn.io/blog/best-resource-utilization-tools)
- [BigTime Professional Services Software](https://www.bigtime.net/)
- [BigTime Profitability Analysis Playbook](https://www.bigtime.net/blogs/profitability-analysis-playbook)
- [Resource Guru Pricing & Features](https://resourceguruapp.com/pricing)
- [Wrike Professional Services Management](https://www.wrike.com/professional-services-management/)
- [Wrike Project Budget Management](https://www.wrike.com/blog/project-budget-management-with-wrike-professional-services-performance/)
- [Tempo Timesheets for Jira](https://www.tempo.io/products/jira-time-tracking)
- [ProWorkflow Project Profitability & Cost Tracking](https://proworkflow.com/features/project-profitability-cost-tracking/)
- [Odoo Project Profitability Module](https://www.odoo.com/documentation/19.0/applications/services/project/project_management/project_profitability.html)
- [Teamwork.com Cost & Profitability Management](https://www.teamwork.com/product/cost-profitability-management/)
- [Teamwork Scale: Budgets, Profitability, Resources](https://www.teamwork.com/blog/introducing-scale/)
- [Harvest Profitability Report](https://support.getharvest.com/hc/en-us/articles/25342727197581-Profitability-report)
- [Toggl Track Profitability Reports](https://toggl.com/track/reporting/)
- [Monday.com Professional Services](https://monday.com/blog/project-management/creative-agency-project-management-software/)
- [Kimble PSA Resource Management](https://www.kantata.com/blog/article/kimble-summer-20-release)
- [Measuring Project Profitability for Professional Services — Wrike](https://www.wrike.com/professional-services-guide/project-profitability/)
- [Top Project Management Software for Digital Agencies 2026 — Ravetree](https://www.ravetree.com/blog/top-project-management-software-for-digital-agencies)
- [PSA Software: Top Tools & Features 2025 — CMAP](https://www.cmap.io/guides/what-is-professional-services-automation-psa-software)
- [What Is PSA Software? — SAP](https://www.sap.com/resources/what-is-psa-software)
- [Why MSPs Are Quietly Rage-Quitting PSA Platforms in 2026 — DeskDay](https://deskday.com/why-msps-quietly-rage-quitting-psa-platforms-in-2026/)
- [AI in Forecasting 2026 — Cube Software](https://www.cubesoftware.com/blog/ai-forecasting)
- [Forecast PSA: AI Project & Resource Management](https://www.forecast.app/)
- [Machine Learning for Resource Allocation — Pecan AI](https://www.pecan.ai/blog/machine-learning-for-resource-allocation/)
- [Burden Rate Definition — AccountingTools](https://www.accountingtools.com/articles/what-is-a-burden-rate.html)
- [What Is Overhead Allocation? — Senator Browne](https://www.senatorbrowne.com/what-is-burden-rate/)
- [Professional Services Benchmarks 2025 — Deltek](https://www.deltek.com/en/blog/professional-services-benchmarks)
- [Consulting Firm Profitability Benchmarks — Mosaic App](https://www.mosaicapp.com/post/consulting-firm-profitability-benchmarks-you-need-to-know)
- [Progressive Disclosure in UX Design — IxDF](https://ixdf.org/literature/topics/progressive-disclosure)
- [Progressive Disclosure Examples for SaaS — UserPilot](https://userpilot.com/blog/progressive-disclosure-examples/)
