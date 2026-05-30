# Data Model Suggestion 1: Normalized Relational (PostgreSQL)

> Agency Profitability Tracker -- Candidate #405
> Generated: 2026-05-25

---

## Summary

A fully normalized relational schema in PostgreSQL, following Third Normal Form (3NF) principles. This approach treats every core domain concept -- organizations, projects, clients, employees, time entries, expenses, invoices, overhead rules, and cost rates -- as a discrete, properly normalized table with explicit foreign key relationships and referential integrity constraints. It is the most conventional and well-understood architecture for financial and project accounting systems.

---

## Key Entities and Relationships

### Entity Relationship Overview

```
Organization (tenant)
  |-- has many --> Client
  |-- has many --> Employee
  |-- has many --> Role
  |-- has many --> Department
  |-- has many --> OverheadCategory
  |-- has many --> ServiceLine
  |
  Client
  |   |-- has many --> Project
  |
  Project
  |   |-- belongs to --> Client
  |   |-- belongs to --> ServiceLine
  |   |-- has many --> ProjectPhase
  |   |-- has many --> ProjectBudget
  |   |-- has many --> TimeEntry
  |   |-- has many --> Expense
  |   |-- has many --> Invoice
  |   |-- has many --> ProjectAssignment (Employee <-> Project)
  |
  Employee
  |   |-- belongs to --> Role
  |   |-- belongs to --> Department
  |   |-- has many --> CostRate (time-versioned)
  |   |-- has many --> BillRate (time-versioned)
  |   |-- has many --> TimeEntry
  |   |-- has many --> ProjectAssignment
  |
  TimeEntry
  |   |-- belongs to --> Employee
  |   |-- belongs to --> Project
  |   |-- belongs to --> ProjectPhase (optional)
  |   |-- has one --> BillableClassification
  |
  Expense
  |   |-- belongs to --> Project
  |   |-- belongs to --> Employee (optional, for reimbursable)
  |   |-- belongs to --> ExpenseCategory
  |
  OverheadCategory
  |   |-- has many --> OverheadAllocation (links to Project or Department)
  |
  Invoice
      |-- belongs to --> Project
      |-- belongs to --> Client
      |-- has many --> InvoiceLineItem
```

### Core Schema Snippets

```sql
-- Multi-tenant root
CREATE TABLE organization (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',
    fiscal_year_start_month SMALLINT NOT NULL DEFAULT 1,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Clients
CREATE TABLE client (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    industry        TEXT,
    status          TEXT NOT NULL DEFAULT 'active',  -- active, archived
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, name)
);

-- Roles define cost and billing rate templates
CREATE TABLE role (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,           -- e.g. "Senior Designer"
    default_cost_rate   NUMERIC(12,2),       -- fully loaded cost/hour
    default_bill_rate   NUMERIC(12,2),       -- standard billing rate/hour
    UNIQUE (organization_id, name)
);

-- Employees / Resources
CREATE TABLE employee (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    role_id         UUID REFERENCES role(id),
    department_id   UUID REFERENCES department(id),
    full_name       TEXT NOT NULL,
    email           TEXT,
    employment_type TEXT NOT NULL DEFAULT 'full_time', -- full_time, part_time, contractor
    annual_salary   NUMERIC(12,2),
    weekly_capacity_hours NUMERIC(5,2) NOT NULL DEFAULT 40.0,
    start_date      DATE NOT NULL,
    end_date        DATE,
    status          TEXT NOT NULL DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Time-versioned cost rates (fully loaded: salary + benefits + overhead)
CREATE TABLE cost_rate (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    effective_from  DATE NOT NULL,
    effective_to    DATE,
    hourly_rate     NUMERIC(12,4) NOT NULL,   -- fully loaded cost per hour
    EXCLUDE USING gist (
        employee_id WITH =,
        daterange(effective_from, effective_to, '[)') WITH &&
    )
);

-- Time-versioned bill rates (can vary by project or client)
CREATE TABLE bill_rate (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID REFERENCES employee(id),
    role_id         UUID REFERENCES role(id),
    project_id      UUID REFERENCES project(id),
    effective_from  DATE NOT NULL,
    effective_to    DATE,
    hourly_rate     NUMERIC(12,4) NOT NULL,
    CONSTRAINT bill_rate_scope CHECK (
        employee_id IS NOT NULL OR role_id IS NOT NULL
    )
);

-- Service lines (e.g. "Brand Strategy", "Web Development")
CREATE TABLE service_line (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    target_margin   NUMERIC(5,2),             -- e.g. 0.25 for 25%
    UNIQUE (organization_id, name)
);

-- Projects
CREATE TABLE project (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    client_id       UUID NOT NULL REFERENCES client(id),
    service_line_id UUID REFERENCES service_line(id),
    name            TEXT NOT NULL,
    code            TEXT,                      -- short project code
    status          TEXT NOT NULL DEFAULT 'active',
    billing_type    TEXT NOT NULL DEFAULT 'time_and_materials',
        -- time_and_materials, fixed_price, retainer, blended
    contract_value  NUMERIC(14,2),
    budget_hours    NUMERIC(10,2),
    budget_amount   NUMERIC(14,2),
    start_date      DATE,
    end_date        DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Project phases / milestones
CREATE TABLE project_phase (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES project(id),
    name            TEXT NOT NULL,
    budget_hours    NUMERIC(10,2),
    budget_amount   NUMERIC(14,2),
    start_date      DATE,
    end_date        DATE,
    sort_order      INTEGER NOT NULL DEFAULT 0
);

-- Resource assignments to projects
CREATE TABLE project_assignment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES project(id),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    role_id         UUID REFERENCES role(id),
    allocated_hours_per_week NUMERIC(5,2),
    start_date      DATE NOT NULL,
    end_date        DATE,
    UNIQUE (project_id, employee_id, start_date)
);

-- Time entries (the core transactional data)
CREATE TABLE time_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    project_id      UUID NOT NULL REFERENCES project(id),
    project_phase_id UUID REFERENCES project_phase(id),
    entry_date      DATE NOT NULL,
    hours           NUMERIC(5,2) NOT NULL CHECK (hours > 0),
    description     TEXT,
    is_billable     BOOLEAN NOT NULL DEFAULT true,
    approval_status TEXT NOT NULL DEFAULT 'pending',
        -- pending, approved, rejected
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_time_entry_project_date ON time_entry(project_id, entry_date);
CREATE INDEX idx_time_entry_employee_date ON time_entry(employee_id, entry_date);

-- Expenses
CREATE TABLE expense (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    project_id      UUID NOT NULL REFERENCES project(id),
    employee_id     UUID REFERENCES employee(id),
    category_id     UUID NOT NULL REFERENCES expense_category(id),
    amount          NUMERIC(14,2) NOT NULL,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',
    expense_date    DATE NOT NULL,
    description     TEXT,
    is_billable     BOOLEAN NOT NULL DEFAULT false,
    receipt_url     TEXT,
    approval_status TEXT NOT NULL DEFAULT 'pending',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Overhead categories (rent, software licences, management time)
CREATE TABLE overhead_category (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    allocation_method TEXT NOT NULL DEFAULT 'revenue_weighted',
        -- equal, revenue_weighted, headcount_weighted, hours_weighted, custom
    monthly_amount  NUMERIC(14,2),
    UNIQUE (organization_id, name)
);

-- Overhead allocations to projects/departments per period
CREATE TABLE overhead_allocation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    overhead_category_id UUID NOT NULL REFERENCES overhead_category(id),
    project_id      UUID REFERENCES project(id),
    department_id   UUID REFERENCES department(id),
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    allocated_amount NUMERIC(14,2) NOT NULL,
    allocation_basis TEXT,           -- explanation of how this was calculated
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Invoices
CREATE TABLE invoice (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    project_id      UUID REFERENCES project(id),
    client_id       UUID NOT NULL REFERENCES client(id),
    invoice_number  TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'draft',
        -- draft, sent, paid, overdue, void
    issue_date      DATE NOT NULL,
    due_date        DATE,
    subtotal        NUMERIC(14,2) NOT NULL,
    tax_amount      NUMERIC(14,2) NOT NULL DEFAULT 0,
    total           NUMERIC(14,2) NOT NULL,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',
    paid_date       DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE invoice_line_item (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id      UUID NOT NULL REFERENCES invoice(id),
    description     TEXT NOT NULL,
    quantity        NUMERIC(10,2) NOT NULL,
    unit_price      NUMERIC(12,4) NOT NULL,
    amount          NUMERIC(14,2) NOT NULL,
    time_entry_id   UUID REFERENCES time_entry(id),
    expense_id      UUID REFERENCES expense(id)
);
```

### Materialized Views for Real-Time Dashboards

```sql
-- Project profitability summary (refreshed periodically or on-demand)
CREATE MATERIALIZED VIEW mv_project_profitability AS
SELECT
    p.id AS project_id,
    p.name AS project_name,
    p.client_id,
    p.service_line_id,
    p.contract_value,
    p.budget_hours,
    p.budget_amount,
    COALESCE(t.total_hours, 0) AS actual_hours,
    COALESCE(t.billable_hours, 0) AS billable_hours,
    COALESCE(t.labour_cost, 0) AS labour_cost,
    COALESCE(e.expense_total, 0) AS expense_total,
    COALESCE(o.overhead_total, 0) AS overhead_total,
    COALESCE(t.labour_cost, 0) + COALESCE(e.expense_total, 0)
        + COALESCE(o.overhead_total, 0) AS total_cost,
    COALESCE(i.invoiced_total, 0) AS revenue,
    COALESCE(i.invoiced_total, 0) - (
        COALESCE(t.labour_cost, 0) + COALESCE(e.expense_total, 0)
        + COALESCE(o.overhead_total, 0)
    ) AS gross_margin,
    CASE WHEN COALESCE(i.invoiced_total, 0) > 0 THEN
        (COALESCE(i.invoiced_total, 0) - (
            COALESCE(t.labour_cost, 0) + COALESCE(e.expense_total, 0)
            + COALESCE(o.overhead_total, 0)
        )) / COALESCE(i.invoiced_total, 0)
    END AS margin_percentage
FROM project p
LEFT JOIN LATERAL (
    SELECT
        SUM(te.hours) AS total_hours,
        SUM(CASE WHEN te.is_billable THEN te.hours ELSE 0 END) AS billable_hours,
        SUM(te.hours * cr.hourly_rate) AS labour_cost
    FROM time_entry te
    JOIN cost_rate cr ON cr.employee_id = te.employee_id
        AND te.entry_date >= cr.effective_from
        AND (cr.effective_to IS NULL OR te.entry_date < cr.effective_to)
    WHERE te.project_id = p.id
      AND te.approval_status = 'approved'
) t ON true
LEFT JOIN LATERAL (
    SELECT SUM(ex.amount) AS expense_total
    FROM expense ex WHERE ex.project_id = p.id
      AND ex.approval_status = 'approved'
) e ON true
LEFT JOIN LATERAL (
    SELECT SUM(oa.allocated_amount) AS overhead_total
    FROM overhead_allocation oa WHERE oa.project_id = p.id
) o ON true
LEFT JOIN LATERAL (
    SELECT SUM(inv.total) AS invoiced_total
    FROM invoice inv WHERE inv.project_id = p.id
      AND inv.status IN ('sent', 'paid')
) i ON true;
```

---

## Pros

- **Strong data integrity.** Foreign keys, constraints, and CHECK rules enforce business rules at the database level. Financial data demands this level of correctness -- incorrect margin calculations due to orphaned records or duplicate entries are unacceptable.

- **Well-understood by development teams.** PostgreSQL with normalized tables is the most commonly understood data architecture. Hiring, onboarding, and long-term maintenance are straightforward.

- **Mature tooling ecosystem.** ORMs (Prisma, Drizzle, SQLAlchemy, TypeORM), migration tools (Flyway, Liquibase, dbmate), monitoring (pganalyze, pgHero), and backup solutions are all battle-tested for PostgreSQL.

- **ACID compliance for financial transactions.** Time entries, invoices, and cost calculations require transactional guarantees. PostgreSQL delivers full ACID compliance without additional infrastructure.

- **Supports ASC 606 / IFRS 15 revenue recognition.** The normalized structure cleanly separates contracts, performance obligations, and revenue events, allowing compliant revenue recognition workflows.

- **Excellent reporting via materialized views.** Materialized views provide near-real-time dashboard performance without denormalization. PostgreSQL's `REFRESH MATERIALIZED VIEW CONCURRENTLY` allows non-blocking updates.

- **Row-level security for multi-tenancy.** PostgreSQL's RLS policies can enforce tenant isolation at the database layer, reducing application-level bugs.

---

## Cons

- **Complex joins for dashboard queries.** A profitability calculation touching time entries, cost rates, expenses, overhead allocations, and invoices requires multi-table joins. Without materialized views or caching, these queries can become slow at scale.

- **Schema rigidity.** Adding new fields (e.g., custom metadata per project, tenant-specific cost categories) requires migrations. This can slow iteration during early development or when supporting diverse agency workflows.

- **Overhead allocation queries are expensive.** Computing period-based allocations across all projects using configurable weighting methods involves complex aggregations that may not perform well in real time.

- **Time-versioned rates add complexity.** The exclusion constraints for non-overlapping date ranges on cost_rate and bill_rate, while correct, make inserts more complex and require careful application logic.

- **Materialized view freshness.** Dashboard data is only as current as the last materialized view refresh. For truly real-time margin visibility, additional mechanisms (triggers, background workers, or incremental refresh) are needed.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Database | PostgreSQL 16+ |
| ORM / Query Builder | Drizzle ORM or Prisma (TypeScript); SQLAlchemy (Python) |
| Migrations | dbmate or Flyway |
| Multi-tenancy | Row-Level Security (RLS) with `organization_id` on all tables |
| Caching | Redis for session/dashboard caching; materialized views for aggregates |
| Background Jobs | pg_cron or application-level scheduler for materialized view refresh |
| Search | PostgreSQL full-text search for project/client lookup |

---

## Migration and Scaling Considerations

- **Horizontal read scaling:** PostgreSQL read replicas can serve dashboard and reporting queries, keeping the primary focused on writes (time entries, approvals).

- **Partitioning for time-series data:** The `time_entry` table will grow fastest. Partition by `entry_date` (monthly or quarterly) using PostgreSQL declarative partitioning to maintain query performance as data accumulates.

- **Tenant isolation scaling path:** Start with shared schema + RLS. If a tenant grows large enough to warrant isolation, migrate their data to a dedicated schema or database instance without changing the application model.

- **Index strategy:** Composite indexes on `(organization_id, project_id, entry_date)` and `(organization_id, employee_id, entry_date)` are critical for the most common query patterns. Use `EXPLAIN ANALYZE` to validate.

- **Data archival:** Projects older than a configurable retention period can be archived to cold storage (S3 + Parquet) and removed from the active database, keeping query performance stable.

- **Migration from existing tools:** Import adapters for Harvest, Toggl, and Jira time entry formats should map to the `time_entry` table schema. Client and project records can be seeded from accounting system exports (QuickBooks, Xero).

---

## Sources

- [Anuko Time Tracker Database Schema](https://www.anuko.com/time-tracker/faq/database-tables.htm)
- [PostgreSQL Row Level Security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [ASC 606 Revenue Recognition Standard](https://storage.fasb.org/ASU%202014-09_Section%20A.pdf)
- [Multi-Tenant Database Design Patterns](https://www.bytebase.com/blog/multi-tenant-database-architecture-patterns-explained/)
- [PostgreSQL Declarative Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
