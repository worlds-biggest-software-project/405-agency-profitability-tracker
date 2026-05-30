# Agency Profitability Tracker — Phased Development Plan

> Project: 405-agency-profitability-tracker · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the four `data-model-suggestion-*.md` documents into concrete technology decisions, an architecture, and a sequence of additive, independently-testable phases.

The product delivers **real-time project margin visibility** for creative, marketing, and professional-services agencies: as hours are logged, the system recomputes labour cost, allocated overhead, revenue, and margin, surfacing burn-rate alerts mid-project rather than after delivery. The AI-native advantages (margin forecasting, automated overhead calibration, proposal risk scoring) ship in later phases on top of a deterministic financial core.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | TypeScript (Node.js 22 LTS) | The domain is integration-heavy (QuickBooks, Xero, Harvest, Toggl, Jira — all REST/JSON/OAuth2 per `standards.md`) and dashboard-heavy. A single TS stack spans API, workers, and frontend, sharing Zod schemas and types end-to-end. Heavy numeric ML work is isolated in a separate Python service (see below). |
| API framework | Fastify 5 + `@fastify/swagger` | Fast, schema-first. JSON Schema route definitions auto-generate the **OpenAPI 3.1** document required by `standards.md`, satisfying the API-first goal in `README.md`. |
| Validation / schemas | Zod + `zod-to-json-schema` | One source of truth for request/response validation, OpenAPI generation, and TS types. JSON Schema 2020-12 alignment (`standards.md`). |
| Database | PostgreSQL 16 | Financial data demands ACID (`data-model-suggestion-1` rationale). Single engine serves both the relational core and JSONB document edges, avoiding a second datastore. |
| Data model | **Hybrid relational + JSONB** (Suggestion 3) as the OLTP core; **dimensional `fact_*` tables** (Suggestion 4) added in the analytics phase | Strict relational tables for entities involved in money math (FKs, CHECK, NUMERIC); JSONB for tenant-varying billing configs, employee skills, and raw integration payloads. Rates are **snapshotted onto `time_entry`** at log time — the one idea borrowed from event sourcing (Suggestion 2) that guarantees historical margin figures never drift when rates change. Full event sourcing is rejected for MVP as over-engineering (Suggestion 2 "Cons"). |
| ORM / migrations | Drizzle ORM + drizzle-kit | Type-safe SQL close to the metal, first-class JSONB columns, generated migrations checked into git. |
| Task queue | BullMQ on Redis 7 | Async workloads: integration sync (rate-limited external APIs — Toggl 1 req/s, BigTime 30/min per `standards.md`), overhead allocation recompute, snapshot generation, ML inference dispatch. |
| Caching | Redis 7 | Dashboard query cache + BullMQ backing store (same instance in dev, separate logical DBs). |
| ML / forecasting service | Python 3.12 + FastAPI + scikit-learn / statsmodels | Margin forecasting, proposal risk scoring, overhead calibration. Isolated as a stateless HTTP microservice the Node API calls; keeps Python ML libraries out of the main runtime. Ships in Phases 8–10 only. |
| Frontend | Next.js 15 (App Router) + React 19 + TanStack Query + Recharts | Dashboard-first product (`features.md` UX patterns: real-time margin dashboards, heatmaps). Server Components for initial render, client components for live polling. |
| Auth | Lucia-style session auth + RBAC; OAuth2 client for integrations | Tenant users authenticate via email/password + sessions; external integrations use OAuth2 Authorization Code / Bearer tokens per provider (`standards.md`). |
| Multi-tenancy | Shared schema + PostgreSQL Row-Level Security on `organization_id` | Per Suggestion 1/3 recommendation; isolates tenants at the DB layer, fewest app-level bugs. |
| Containerisation | Docker + docker-compose | Self-hosted and cloud deployment modes (`README.md`). Compose wires api + worker + ml + postgres + redis + web. |
| Testing | Vitest (unit/integration, TS), Playwright (e2e web), pytest (ML service) | Standard, fast, TS-native. |
| Code quality | ESLint + Prettier + `tsc --noEmit`; Ruff + mypy (Python) | Enforced in CI and Definition of Done. |
| Package manager | pnpm (workspaces monorepo) | Workspace packages share the schema/types package; fast, disk-efficient. |
| Key libraries | `pg`, `ioredis`, `bullmq`, `zod`, `decimal.js` (exact money math — never float), `date-fns`, `intuit-oauth`/`xero-node`, `@fastify/swagger` | `decimal.js` is load-bearing: all currency arithmetic uses `Decimal`, persisted as `NUMERIC`, never JS `number`. |

### Project Structure

```
agency-profitability-tracker/
├── pnpm-workspace.yaml
├── docker-compose.yml
├── Dockerfile.api
├── Dockerfile.worker
├── Dockerfile.ml
├── .env.example
├── packages/
│   ├── schema/                      # shared Zod schemas + generated TS types + OpenAPI components
│   │   └── src/
│   │       ├── entities.ts          # Project, Client, Employee, TimeEntry, Expense, Invoice ...
│   │       ├── billing-config.ts    # JSONB billing_config Zod variants (T&M, fixed, retainer)
│   │       └── index.ts
│   ├── core/                        # framework-free domain logic (pure functions, fully unit-tested)
│   │   └── src/
│   │       ├── money.ts             # Decimal helpers
│   │       ├── cost.ts              # labour cost, fully-loaded rate computation
│   │       ├── margin.ts            # gross margin, margin %, effective rate, burn ratio
│   │       ├── overhead.ts          # allocation methods (equal, revenue/headcount/hours weighted)
│   │       ├── utilisation.ts       # utilisation, realisation, scheduling rates
│   │       └── forecast.ts          # deterministic burn-rate projection (pre-ML baseline)
│   └── db/                          # Drizzle schema, migrations, RLS policies, repositories
│       └── src/
│           ├── schema/              # one file per table group
│           ├── migrations/
│           ├── rls.sql
│           └── repositories/
├── apps/
│   ├── api/                         # Fastify server (REST + OpenAPI)
│   │   └── src/
│   │       ├── server.ts
│   │       ├── plugins/             # auth, rls-context, swagger, error-handler
│   │       ├── routes/              # projects, clients, employees, time, expenses,
│   │       │                        # invoices, overhead, dashboards, integrations, forecasts
│   │       └── services/            # orchestration over packages/core + packages/db
│   ├── worker/                      # BullMQ processors
│   │   └── src/
│   │       ├── queues.ts
│   │       └── processors/          # integration-sync, overhead-recompute, snapshots, ml-dispatch
│   ├── web/                         # Next.js dashboard
│   │   └── src/app/...
│   └── ml/                          # Python FastAPI ML service
│       └── app/
│           ├── main.py
│           ├── margin_forecast.py
│           ├── proposal_risk.py
│           └── overhead_calibration.py
└── tests/
    ├── fixtures/                    # sample Harvest/Toggl exports, GL data, golden margin results
    └── e2e/
```

---

## Phase 1: Foundation, Schema & Tenancy

### Purpose
Stand up the monorepo, database, and multi-tenant request context so every later phase has a typed schema, migrations, RLS-enforced isolation, and a running (empty) API with auto-generated OpenAPI. Nothing domain-specific computes yet; this phase makes everything else possible.

### Tasks

#### 1.1 — Monorepo & toolchain bootstrap
**What**: pnpm workspace with `packages/{schema,core,db}` and `apps/{api,worker}`, ESLint/Prettier/tsc, Vitest, and docker-compose for postgres + redis.

**Design**:
- `docker-compose.yml` services: `postgres:16`, `redis:7`, `api`, `worker`. Healthchecks gate dependent services.
- `.env.example`: `DATABASE_URL`, `REDIS_URL`, `SESSION_SECRET`, `PORT`, `ML_SERVICE_URL`.
- Root scripts: `pnpm dev`, `pnpm test`, `pnpm lint`, `pnpm typecheck`, `pnpm db:migrate`.

**Testing**:
- `Unit: pnpm typecheck → exit 0 across all packages`
- `Integration: docker compose up postgres redis → both healthy within 30s`
- `Smoke: pnpm db:migrate against empty DB → migrations table created`

#### 1.2 — Core relational schema (Drizzle)
**What**: Implement the hybrid relational core from Suggestion 3 as Drizzle tables with generated SQL migrations.

**Design**: Tables and load-bearing columns (NUMERIC for all money, snapshotted rates on `time_entry`):

```ts
// packages/db/src/schema/core.ts  (abbreviated — full DDL mirrors Suggestion 3)
organization   { id uuid pk, name, currency_code char(3), fiscal_year_start_month smallint,
                 settings jsonb default '{}', created_at, updated_at }
client         { id, organization_id fk, name, status, industry, tier,
                 attributes jsonb default '{}', UNIQUE(organization_id,name) }
role           { id, organization_id fk, name, default_cost_rate numeric(12,2),
                 default_bill_rate numeric(12,2), UNIQUE(organization_id,name) }
department     { id, organization_id fk, name }
employee       { id, organization_id fk, role_id fk, department_id fk, full_name, email,
                 employment_type, status, weekly_capacity_hours numeric(5,2) default 40,
                 start_date, end_date, profile jsonb default '{}' }
cost_rate      { id, employee_id fk, effective_from date, effective_to date,
                 hourly_rate numeric(12,4),  -- fully loaded; non-overlap enforced in app + EXCLUDE constraint }
service_line   { id, organization_id fk, name, target_margin numeric(5,4), UNIQUE(organization_id,name) }
project        { id, organization_id fk, client_id fk, service_line_id fk, name, code, status,
                 billing_type, contract_value numeric(14,2), budget_hours numeric(10,2),
                 budget_amount numeric(14,2), start_date, end_date,
                 billing_config jsonb default '{}', custom_fields jsonb default '{}' }
project_phase  { id, project_id fk, name, budget_hours, budget_amount, start_date, end_date, sort_order }
project_assignment { id, project_id fk, employee_id fk, role_id fk,
                 allocated_hours_per_week numeric(5,2), start_date, end_date,
                 UNIQUE(project_id,employee_id,start_date) }
time_entry     { id, organization_id fk, employee_id fk, project_id fk, project_phase_id fk,
                 entry_date date, hours numeric(5,2) CHECK(hours>0), is_billable bool,
                 approval_status text default 'pending',
                 cost_rate numeric(12,4) NOT NULL,  -- snapshot at log time
                 bill_rate numeric(12,4),           -- snapshot at log time
                 description, metadata jsonb default '{}', created_at, updated_at }
expense        { id, organization_id fk, project_id fk, employee_id fk, category_id fk,
                 amount numeric(14,2), currency_code, expense_date, description,
                 is_billable bool, receipt_url, approval_status, metadata jsonb }
expense_category { id, organization_id fk, name }
overhead_category { id, organization_id fk, name, category_type,
                 allocation_rules jsonb default '{}', UNIQUE(organization_id,name) }
overhead_allocation { id, overhead_category_id fk, project_id fk, department_id fk,
                 period_start, period_end, allocated_amount numeric(14,2), allocation_basis text }
invoice        { id, organization_id fk, project_id fk, client_id fk, invoice_number, status,
                 issue_date, due_date, subtotal numeric(14,2), tax_amount numeric(14,2),
                 total numeric(14,2), currency_code, paid_date }
invoice_line_item { id, invoice_id fk, description, quantity numeric(10,2),
                 unit_price numeric(12,4), amount numeric(14,2), time_entry_id fk, expense_id fk }
```
- Indexes: `time_entry(organization_id,project_id,entry_date)`, `time_entry(employee_id,entry_date)`, GIN on `project.billing_config`, `employee.profile->'skills'`.
- `cost_rate` non-overlap: `EXCLUDE USING gist (employee_id WITH =, daterange(effective_from, effective_to,'[)') WITH &&)`.

**Testing**:
- `Integration: migrate up then down → no errors, schema empty after down`
- `Unit (constraint): insert overlapping cost_rate for same employee → exclusion violation`
- `Unit (constraint): time_entry with hours=0 → CHECK violation`
- `Unit: insert project with invalid billing_type → app-layer Zod rejects before DB`

#### 1.3 — Multi-tenancy via Row-Level Security
**What**: RLS policies keying every tenant table on `organization_id`, plus a Fastify plugin that sets `SET LOCAL app.current_org` per request.

**Design**:
- `rls.sql`: `ALTER TABLE <t> ENABLE ROW LEVEL SECURITY; CREATE POLICY tenant_isolation ON <t> USING (organization_id = current_setting('app.current_org')::uuid);` for every tenant table.
- DB connection runs as a non-superuser role (`app_user`) for which RLS is enforced.
- `rls-context` plugin: opens a transaction-scoped connection, executes `SET LOCAL app.current_org = $orgId` derived from the authenticated session, attaches to `request.db`.

**Testing**:
- `Integration: org A query for org B's projects → 0 rows`
- `Integration: insert with mismatched org_id under org A context → RLS rejects`
- `Integration: superuser bypass disabled → app_user cannot SELECT without app.current_org set`

#### 1.4 — Fastify server + OpenAPI scaffold + auth
**What**: Running API with health route, session auth, RBAC roles (`owner`, `finance`, `manager`, `member`), and `/openapi.json` generated from Zod schemas.

**Design**:
- Roles → permission matrix: `member` (own time entries), `manager` (project read/edit, approvals), `finance` (rates, invoices, overhead), `owner` (all + org settings).
- `POST /auth/login`, `POST /auth/logout`, `GET /me`. Sessions in Redis.
- `requireRole(...roles)` route guard; `requirePermission(resource, action)` for finer control.
- Swagger plugin emits OpenAPI 3.1 at `/openapi.json` and Swagger UI at `/docs`.

**Testing**:
- `E2E: GET /health → 200 {status:'ok'}`
- `Integration: login valid creds → session cookie set; GET /me → user`
- `Integration: member calls finance-only route → 403`
- `Unit: /openapi.json → valid OpenAPI 3.1 (validate with openapi schema)`

---

## Phase 2: Reference Data & Cost Modelling

### Purpose
CRUD for the entities that define an agency's cost structure — clients, employees, roles, rates, service lines, projects — and the **fully-loaded cost rate** engine. After this phase the system knows what everything costs per hour, which is the prerequisite for every margin calculation.

### Tasks

#### 2.1 — Reference entity CRUD
**What**: REST endpoints for client, role, department, service_line, employee, project, project_phase, project_assignment, expense_category, overhead_category.

**Design**: Standard REST per resource (`GET /clients`, `POST /clients`, `GET /clients/:id`, `PATCH`, `DELETE` soft via `status='archived'`). Request/response bodies are Zod schemas in `packages/schema`. Project `billing_config` validated by a discriminated Zod union on `billing_type`:
```ts
const BillingConfig = z.discriminatedUnion('billing_type', [
  z.object({ billing_type: z.literal('time_and_materials'), rate_card_id: z.string().uuid().optional(),
             cap_type: z.enum(['none','soft','hard']).default('none'), cap_amount: z.number().nonnegative().optional() }),
  z.object({ billing_type: z.literal('fixed_price'),
             milestones: z.array(z.object({ name:z.string(), amount:z.number(), due_date:z.string() })) }),
  z.object({ billing_type: z.literal('retainer'), monthly_retainer:z.number(), included_hours:z.number(),
             overage_rate:z.number(), rollover_hours:z.boolean().default(false), billing_day:z.number().int().min(1).max(28) }),
]);
```

**Testing**:
- `Integration: create client → 201, appears in list`
- `Integration: create retainer project missing included_hours → 422 with field path`
- `Integration: archive client → excluded from default list, included with ?status=archived`

#### 2.2 — Fully-loaded cost rate engine
**What**: Compute fully-loaded hourly cost from salary + benefits + payroll tax + overhead share, and resolve the effective `cost_rate` for any employee on any date.

**Design** (`packages/core/cost.ts`, pure functions, `Decimal` throughout):
```ts
interface CostComponents { annualSalary: Decimal; benefitsAnnual: Decimal; payrollTaxRate: Decimal; annualWorkingHours: Decimal; }
function fullyLoadedHourlyCost(c: CostComponents, overheadSharePerHour: Decimal): Decimal
  // = (salary*(1+taxRate) + benefits)/annualWorkingHours + overheadSharePerHour
function resolveCostRate(rates: CostRateRow[], onDate: Date): Decimal  // picks the row whose [from,to) covers onDate
```
- `POST /employees/:id/cost-rates` writes a new time-versioned `cost_rate`, auto-closing the prior open range (`effective_to = newFrom`).

**Testing**:
- `Unit: $120k salary, $18k benefits, 9.75% tax, 1840h/yr, $0 overhead → exact Decimal, no float drift`
- `Unit: resolveCostRate with date inside second range → second range's rate`
- `Unit: resolveCostRate with date before any range → throws NoRateError`
- `Integration: POST new cost-rate → prior open range closed at new effective_from`

#### 2.3 — Bill rate resolution
**What**: Resolve the billing rate for a time entry from the precedence chain: project override → employee → role default.

**Design**: `resolveBillRate(ctx): Decimal` checking `bill_rate` rows scoped to project, then employee, then `role.default_bill_rate`. Returns `null` for non-billable work.

**Testing**:
- `Unit: project-scoped rate present → used over employee + role`
- `Unit: only role default present → role rate returned`
- `Unit: non-billable entry → null`

---

## Phase 3: Time & Expense Capture — the Live Data Spine

### Purpose
The transactional heart. Logging a time entry snapshots the resolved cost and bill rates onto the row, making it the immutable basis for margin math. Expenses follow the same pattern. After this phase real labour and expense costs accumulate against projects.

### Tasks

#### 3.1 — Time entry capture with rate snapshotting
**What**: `POST /time-entries` resolves cost/bill rates *as of `entry_date`* and persists them onto the row.

**Design**:
- Service flow: validate project active → `resolveCostRate(employee, entry_date)` → `resolveBillRate(...)` → insert with snapshotted `cost_rate`, `bill_rate`. Reject if no cost rate exists (cannot compute margin).
- `metadata` JSONB carries import provenance (`source`, `external_id`) for Phase 6.
- Bulk endpoint `POST /time-entries/bulk` for imports (transactional).

**Testing**:
- `Integration: log entry → cost_rate column equals rate effective on entry_date`
- `Integration: log to inactive project → 409`
- `Integration: employee with no cost rate → 422 NoRateError`
- `Integration: backdated entry after a rate change → snapshots the older rate`

#### 3.2 — Approval workflow
**What**: `pending → approved | rejected` state machine for time entries and expenses; only approved records count toward cost/margin.

**Design**: States `pending`, `approved`, `rejected`. Transitions: submit→pending (auto), approve (manager+), reject (manager+, requires reason). `PATCH /time-entries/:id/approve`. Margin views filter `approval_status='approved'` by default with a config flag to include pending.

**Testing**:
- `Unit: approve from rejected → InvalidTransition`
- `Integration: member approves own entry → 403`
- `Integration: reject without reason → 422`

#### 3.3 — Expense capture
**What**: `POST /expenses` with category, billable flag, receipt URL, approval.

**Design**: Mirrors time entry; `amount` NUMERIC, currency carried, approval gates inclusion in cost.

**Testing**:
- `Integration: create + approve expense → counts toward project cost`
- `Integration: unapproved expense → excluded from cost`

---

## Phase 4: The Profitability Engine

### Purpose
The core value proposition: compute real-time project margin from snapshotted costs, expenses, allocated overhead, and recognised revenue. Pure, deterministic, exhaustively tested in `packages/core` — this is where correctness matters most.

### Tasks

#### 4.1 — Project cost & margin computation
**What**: Given a project's approved time entries, expenses, and overhead allocations, compute total cost, revenue, gross margin, margin %, and effective rate.

**Design** (`packages/core/margin.ts`):
```ts
interface ProjectFinancials {
  actualHours: Decimal; billableHours: Decimal;
  labourCost: Decimal;   // Σ hours * cost_rate (snapshot)
  expenseTotal: Decimal; overheadTotal: Decimal;
  totalCost: Decimal;    // labour + expense + overhead
  revenue: Decimal;      // recognised per billing_type (see 4.2)
  grossMargin: Decimal;  // revenue - totalCost
  marginPct: Decimal | null;   // grossMargin / revenue (null if revenue 0)
  effectiveRate: Decimal | null; // revenue / billableHours
}
function computeProjectFinancials(inputs: ProjectInputs): ProjectFinancials
```
- A SQL repository aggregates the inputs (joins approved `time_entry`, `expense`, `overhead_allocation`, `invoice`); the pure function does the arithmetic so it is unit-testable without a DB.

**Testing**:
- `Unit: golden fixture project → matches hand-computed margin to the cent`
- `Unit: zero revenue → marginPct null, no divide-by-zero`
- `Unit: only non-billable hours → effectiveRate null, labourCost still counted`
- `Integration: against seeded DB → repository totals equal pure-function result`

#### 4.2 — Revenue recognition by billing type
**What**: Recognise revenue per `billing_type`, aligned with **ASC 606 / IFRS 15** (`standards.md`).

**Design**:
- `time_and_materials`: revenue = Σ billable_hours × bill_rate (or invoiced amount if invoices exist).
- `fixed_price`: percentage-of-completion = (actualHours / budgetHours) × contractValue, or milestone-based when milestones defined.
- `retainer`: monthly_retainer recognised per elapsed period; overage = max(0, hours−included)×overage_rate.
- Strategy pattern: `RevenueRecogniser` interface, one impl per billing type, selected from `billing_config`.

**Testing**:
- `Unit: T&M 100 billable hrs @ $150 → $15,000`
- `Unit: fixed-price 50% hours of $100k contract → $50,000 recognised`
- `Unit: retainer $15k incl 80h, 95h logged @ $200 overage → 15000 + 3000`
- `Unit: milestone fixed-price, 2 of 4 milestones complete → sum of completed amounts`

#### 4.3 — Overhead allocation engine
**What**: Distribute overhead category pools across projects by the configured method for a period.

**Design** (`packages/core/overhead.ts`):
```ts
type Method = 'equal'|'revenue_weighted'|'headcount_weighted'|'hours_weighted';
function allocate(pool: Decimal, method: Method, projects: ProjectBasis[]): Map<projectId, Decimal>
// Σ allocations === pool exactly (largest-remainder rounding to avoid lost cents)
```
- A worker job recomputes `overhead_allocation` rows when entries/expenses change within an open period (debounced).

**Testing**:
- `Unit: equal split $12,000 / 3 projects → 4000 each, sums to 12000`
- `Unit: revenue_weighted with rev [60k,40k] → [7200,4800]`
- `Unit: rounding case $100/3 → 33.34+33.33+33.33 = 100.00 (no lost cent)`
- `Unit: zero basis (no revenue) under revenue_weighted → falls back to equal`

#### 4.4 — Burn rate & deterministic projection
**What**: Compute budget burn (% hours used, % budget used, burn ratio) and a naive linear projected final margin — the pre-ML baseline.

**Design** (`packages/core/forecast.ts`): `burnRatio = pctBudgetUsed / pctComplete`; `projectedFinalCost = totalCost / pctComplete`. `pctComplete` from manual input or hours ratio.

**Testing**:
- `Unit: 60% budget used at 40% complete → burnRatio 1.5 (over-pacing)`
- `Unit: pctComplete 0 → projection null, no divide-by-zero`

---

## Phase 5: Dashboards, Reporting & Alerts

### Purpose
Surface the engine's output: the live margin dashboard, budget-vs-actual indicators, burn-rate alerts, and XLSX/CSV export. This is what users see daily (`features.md` UX: dashboard-first, real-time).

### Tasks

#### 5.1 — Dashboard & reporting endpoints
**What**: Read endpoints powering the dashboard.

**Design**:
- `GET /dashboards/projects` → array of `ProjectFinancials` + budget/burn, filterable by client, service_line, status, date range.
- `GET /dashboards/projects/:id` → detailed breakdown (labour/expense/overhead, effective rate, burn trend).
- `GET /reports/profitability?group_by=client|service_line|project` → aggregated.
- Redis-cached with 30s TTL, invalidated on relevant writes.

**Testing**:
- `Integration: seeded org → dashboard totals match engine output`
- `Integration: filter by service_line → only matching projects`
- `Integration: write a time entry → cache invalidated, next read reflects it`

#### 5.2 — Burn-rate & margin-threshold alerts
**What**: Detect projects breaching margin/burn thresholds and raise alerts.

**Design**: `alert` table (`project_id, type, severity, triggered_at, resolved_at, payload jsonb`). A worker evaluates after each profitability recompute against `service_line.target_margin` and org `margin_alert_threshold`. Severities `warning|critical`. `GET /alerts`, `PATCH /alerts/:id/resolve`.

**Testing**:
- `Integration: project margin drops below target → warning alert created once (not duplicated)`
- `Integration: margin recovers → alert auto-resolves`
- `Unit: severity = critical when below critical threshold`

#### 5.3 — Export (XLSX / CSV)
**What**: `GET /reports/profitability/export?format=xlsx|csv`.

**Design**: `exceljs` for XLSX (matches Odoo's XLSX export parity from `features.md`), streamed CSV for large sets.

**Testing**:
- `Integration: export xlsx → parseable workbook, row count = project count`
- `Integration: export csv → header + N rows, numeric columns unquoted`

#### 5.4 — Web dashboard (Next.js)
**What**: The dashboard UI: project margin table with visual budget indicators, project detail with charts, alerts panel.

**Design**: App Router pages `/`, `/projects/[id]`, `/reports`, `/alerts`. TanStack Query polls dashboard endpoints every 30s for "live" feel. Recharts for burn-trend and cost-breakdown. Colour-coded margin bands (green/amber/red) per thresholds.

**Testing**:
- `E2E (Playwright): login → dashboard renders project rows with margin %`
- `E2E: project below threshold shows red indicator + alert badge`
- `E2E: log time via UI → margin updates within one poll cycle`

---

## Phase 6: Time-Tracking Integrations (Import)

### Purpose
Make margins run on real delivery data, not manual entry. Adapter-pattern importers for Harvest and Toggl (the lightweight trackers `README.md` targets), normalising heterogeneous payloads into `time_entry` with provenance in `metadata`.

### Tasks

#### 6.1 — Integration framework & sync log
**What**: OAuth2/token connection storage, an `Importer` interface, and the `integration_sync` audit table (Suggestion 3).

**Design**:
```ts
interface Importer {
  provider: 'harvest'|'toggl';
  authenticate(creds): Promise<Connection>;
  fetchTimeEntries(conn, since: Date): AsyncIterable<RawEntry>;
  normalise(raw: RawEntry, mapping: EntityMapping): NormalisedTimeEntry;
}
```
- `integration_connection` table stores tokens (encrypted at rest). `integration_sync` records each attempt with raw `request_payload`/`response_payload`/`error_details` JSONB.
- BullMQ rate-limited per provider (Toggl ≤1 req/s, configurable).

**Testing**:
- `Integration (mocked): sync run logs one integration_sync row per batch`
- `Unit: token encryption round-trips`

#### 6.2 — Harvest & Toggl importers
**What**: Concrete importers mapping external projects/people to local entities, snapshotting rates on import.

**Design**: Entity mapping table links external IDs → local `project_id`/`employee_id`. Idempotency: dedupe on `(provider, external_id)` stored in `time_entry.metadata.external_id`; re-import updates rather than duplicates. Imported entries pass through the **same rate-snapshotting path** as manual entry (Phase 3.1).

**Testing**:
- `Integration (fixture): import Harvest sample JSON → N entries, rates snapshotted`
- `Integration: re-run same import → 0 duplicates (upsert on external_id)`
- `Integration: unmapped external project → entry parked in needs_mapping state, not dropped`
- `Integration (mocked, rate limit): 200 Toggl entries → requests throttled to ≤1/s`

---

## Phase 7: Accounting Integration & Invoicing (Revenue + Export)

### Purpose
Close the revenue loop. Generate invoices from approved time/expenses and sync them (and clients) to **QuickBooks Online** and **Xero** via OAuth2 (`standards.md`), so recognised revenue in dashboards reconciles with the books.

### Tasks

#### 7.1 — Invoice generation
**What**: Build draft invoices from unbilled approved time entries and billable expenses.

**Design**: `POST /projects/:id/invoices/generate?through=<date>` → draft `invoice` + `invoice_line_item`s (one per role/rate group + each billable expense), linking `time_entry_id`/`expense_id`. State machine `draft→sent→paid|overdue|void`. Marks source records billed to prevent double-billing.

**Testing**:
- `Integration: generate invoice → line items sum to subtotal; entries flagged billed`
- `Integration: regenerate → already-billed entries excluded`
- `Unit: void invoice → linked entries returned to unbilled`

#### 7.2 — QuickBooks & Xero sync (outbound)
**What**: Push clients and invoices to QBO/Xero; pull payment status.

**Design**: Reuse Phase 6 OAuth2 framework. `xero-node` and `intuit-oauth` SDKs. Outbound worker maps local invoice → provider invoice, stores external ID in `integration_sync`. Inbound poll updates `invoice.status`/`paid_date` on `PaymentReceived`. Refresh-token lifecycle handled (QBO refresh valid 101 days per `standards.md`).

**Testing**:
- `Integration (mocked QBO): sync invoice → external_id stored, status synced`
- `Integration (mocked): expired token → auto-refresh, retry succeeds`
- `Integration (mocked): provider 429 → backoff + retry, no duplicate invoice`

---

## Phase 8: Utilisation, Capacity & Analytics Layer

### Purpose
Add the resource-side analytics (`features.md` v1.1): utilisation/realisation/scheduling rates, capacity heatmaps, and the dimensional `fact_*` layer (Suggestion 4) that makes segmented analytical queries fast.

### Tasks

#### 8.1 — Utilisation computation & weekly snapshots
**What**: Per-employee weekly utilisation, billable %, realisation; `fact_capacity_snapshot` generated by a scheduled worker.

**Design** (`packages/core/utilisation.ts`): `utilisation = billable/capacity`, `realisation = logged/scheduled`, `scheduling = scheduled/capacity`. `pg_cron`/BullMQ weekly job writes `fact_capacity_snapshot` rows.

**Testing**:
- `Unit: 32 billable of 40 capacity → 0.80`
- `Integration: weekly job → one snapshot row per active employee per week`

#### 8.2 — Dimensional analytics tables & fact loading
**What**: `dim_date`, `dim_employee` (SCD2), `dim_project`, `dim_client`, `dim_service_line`, `dim_role`, `dim_cost_category`; `fact_time_entry`, `fact_budget_snapshot` loaded by trigger/job (Suggestion 4).

**Design**: Trigger `load_fact_time_entry` populates pre-computed measures (labour_cost, billable_value, margin_amount) on approved entries. Monthly `fact_budget_snapshot` job captures cumulative burn for trend analysis. Analytics live in a separate `analytics` schema, same DB.

**Testing**:
- `Integration: approve entry → matching fact_time_entry row with correct margin_amount`
- `Integration: employee role change → new SCD2 dim_employee row, old closed`
- `Integration: monthly snapshot job → fact_budget_snapshot per active project`
- `Integration: analytical query (margin by service_line/quarter) → matches OLTP aggregate`

#### 8.3 — Capacity heatmap & utilisation reports
**What**: `GET /reports/utilisation` + heatmap endpoint; web heatmap view.

**Design**: Banded utilisation (over/optimal/under/critical) per Suggestion 4 query. Recharts heatmap in `/reports/utilisation`.

**Testing**:
- `Integration: utilisation report bands correct for seeded data`
- `E2E: heatmap renders colour bands per employee/week`

---

## Phase 9: ML Service — Margin Forecasting & Burn Prediction

### Purpose
The first AI-native differentiator (`features.md`): detect emerging overruns weeks earlier than manual trend analysis, using the dimensional snapshots as training features. Isolated in the Python FastAPI service.

### Tasks

#### 9.1 — ML service scaffold & contract
**What**: FastAPI service with a typed contract the Node API calls; deterministic fallback when unavailable.

**Design**: `POST /forecast/margin` ← `{projectId, snapshots:[{date, pctComplete, pctBudgetUsed, marginToDate}...]}` → `{projectedFinalMargin, confidence, riskBand}`. Node calls via `ML_SERVICE_URL`; on timeout/5xx falls back to the deterministic projection from Phase 4.4.

**Testing**:
- `Unit (pytest): endpoint returns schema-valid response for sample input`
- `Integration: Node with ML down → deterministic fallback used, request still 200`

#### 9.2 — Margin forecasting model
**What**: Regression on historical `fact_budget_snapshot` trajectories predicting final margin from early signals.

**Design**: Gradient-boosted regressor (features: pctComplete, burn_ratio, billing_type, service_line, weeks_elapsed). Trained per-tenant when ≥N completed projects exist; global cold-start model otherwise. Training job in worker, model artefacts versioned.

**Testing**:
- `pytest: model trains on fixture history, MAE below baseline (naive linear)`
- `pytest: cold-start (no tenant history) → global model used`
- `Integration: forecast surfaces in dashboard + early-warning alert when projectedFinalMargin < target`

---

## Phase 10: Proposal Risk Scoring & Overhead Auto-Calibration

### Purpose
The remaining AI-native differentiators (`features.md` underserved areas): score new proposals before kickoff and auto-calibrate overhead burden rates from historical data — replacing gut-feel estimation and manual overhead config.

### Tasks

#### 10.1 — Proposal risk scoring
**What**: `POST /proposals/score` returns a risk band from scope, team skill match, and historical estimation error on similar projects.

**Design**: ML endpoint features: estimated hours/budget, service_line, required skills vs. assigned-team skills (from `employee.profile.skills` JSONB), similarity to past projects (same client/service_line/size). Output `{riskScore 0–1, band: low|medium|high, drivers:[...]}`. Similarity via nearest-neighbour over completed `dim_project` + outcome margin.

**Testing**:
- `pytest: proposal resembling past over-budget projects → high risk + drivers`
- `Integration: score persisted to project.custom_fields.risk_score`
- `Unit: skill gap (required skill absent on team) → listed as a driver`

#### 10.2 — Overhead auto-calibration
**What**: Learn allocation bases from rolling historical GL/overhead data and recommend per-category rates, replacing manual config (`features.md` top underserved opportunity).

**Design**: `overhead_category.allocation_rules.learning` toggles it. Worker computes rolling-12-month allocation patterns, proposes updated `allocation_rules`; finance approves before they take effect (no silent changes to financial config). Recommendation stored with `last_calibrated`.

**Testing**:
- `pytest: rolling average over fixture GL → expected per-project basis`
- `Integration: calibration proposes change → requires finance approval before active`
- `Integration: declined recommendation → existing rules unchanged`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation, Schema & Tenancy         ─── required by everything
   │
Phase 2: Reference Data & Cost Modelling      ─── requires 1
   │
Phase 3: Time & Expense Capture               ─── requires 2
   │
Phase 4: Profitability Engine                 ─── requires 3   ◀ core value proposition
   │
   ├── Phase 5: Dashboards, Reporting & Alerts ─── requires 4
   ├── Phase 6: Time-Tracking Integrations     ─── requires 3 (can parallel with 5)
   └── Phase 7: Accounting & Invoicing         ─── requires 4 (can parallel with 5, 6)
        │
Phase 8: Utilisation, Capacity & Analytics    ─── requires 4 (benefits from 5)
   │
Phase 9: ML — Margin Forecasting              ─── requires 8 (needs fact snapshots)
   │
Phase 10: Proposal Risk & Overhead Calibration ─── requires 8, 9 (shares ML service)
```

**Parallelism opportunities:**
- After Phase 4: Phases **5, 6, 7** can be developed concurrently (UI, import, accounting are independent slices over the same engine).
- After Phase 8: Phases **9 and 10** share the ML service scaffold; 10.1 (proposal risk) and 10.2 (overhead calibration) are independent and can parallelise once 9.1 exists.

**Scope:** MVP = Phases 1–5 (matches `features.md` Must-have). v1.1 = Phases 6–8 (Should-have: integrations, utilisation, scenario data). AI backlog = Phases 9–10 (Nice-to-have: forecasting, proposal scoring, auto overhead).

---

## Definition of Done (per phase)

A phase is complete only when:

1. All tasks implemented.
2. All unit and integration tests pass (`pnpm test`; `pytest` for ML phases).
3. Linting and formatting pass (`pnpm lint`; `ruff` for Python).
4. Type checking passes (`pnpm typecheck`; `mypy` for Python).
5. `docker compose build` succeeds for affected services.
6. The phase's feature works end-to-end against a seeded tenant (Playwright e2e for UI phases).
7. New config options documented in `.env.example` and README.
8. New/changed API endpoints appear in the generated `/openapi.json` (OpenAPI 3.1) and validate.
9. New Drizzle migrations are generated, reversible, and committed.
10. RLS verified: no cross-tenant data leakage for any new table.
11. All money arithmetic uses `Decimal`/`NUMERIC` — no JS `number` in financial paths (enforced by lint rule + review).
```
