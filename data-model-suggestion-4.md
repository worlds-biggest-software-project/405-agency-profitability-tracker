# Data Model Suggestion 4: Dimensional Model (Star Schema) for Analytics-First Profitability

> Agency Profitability Tracker -- Candidate #405
> Generated: 2026-05-25

---

## Summary

A dimensional modeling approach using star schemas, purpose-built for the analytics-heavy nature of an agency profitability tracker. This design recognizes that the primary value proposition of the product is not data entry -- it is insight: real-time margin dashboards, utilization heatmaps, trend analysis, forecasting, and segmented profitability reporting. The data model uses a lightweight OLTP layer for transactional operations (time entry, expense submission, invoicing) and a co-located analytical layer organized around fact tables and dimension tables. The analytical layer is designed so that every profitability question an agency leader asks can be answered with a single scan of the appropriate fact table joined to its dimensions, without complex multi-table joins.

This approach is the specialty recommendation because the agency profitability domain is fundamentally an analytics problem: the product's competitive advantage lies in the speed, richness, and granularity of its financial reporting, not in its data entry forms.

---

## Key Entities and Relationships

### Architecture Overview

```
OLTP Layer (transactional, normalized)
  |-- Captures raw events: time entries, expenses, invoices, rate changes
  |-- Minimal schema: enough for data entry, validation, and workflow
  |-- Feeds the analytical layer via ETL/ELT or real-time triggers

Analytical Layer (dimensional, denormalized)
  |-- Star schemas organized around business processes:
  |
  |-- Star 1: Time & Labour Profitability
  |   |-- fact_time_entry (grain: one row per time entry)
  |   |-- dim_date, dim_employee, dim_project, dim_client,
  |   |   dim_service_line, dim_role, dim_department
  |
  |-- Star 2: Financial Transactions
  |   |-- fact_financial_transaction (grain: one row per cost/revenue event)
  |   |-- dim_date, dim_project, dim_client, dim_cost_category,
  |   |   dim_transaction_type
  |
  |-- Star 3: Resource Capacity
  |   |-- fact_capacity_snapshot (grain: one row per employee per week)
  |   |-- dim_date, dim_employee, dim_department, dim_role
  |
  |-- Star 4: Budget Performance
  |   |-- fact_budget_snapshot (grain: one row per project per period)
  |   |-- dim_date, dim_project, dim_client, dim_service_line
```

### Dimension Tables

```sql
-- Date dimension (pre-populated, covers full business date range)
CREATE TABLE dim_date (
    date_key        INTEGER PRIMARY KEY,     -- YYYYMMDD format
    full_date       DATE NOT NULL UNIQUE,
    day_of_week     SMALLINT NOT NULL,       -- 1=Monday, 7=Sunday
    day_name        TEXT NOT NULL,
    is_weekday      BOOLEAN NOT NULL,
    week_of_year    SMALLINT NOT NULL,
    iso_week        TEXT NOT NULL,            -- e.g. '2026-W21'
    month_number    SMALLINT NOT NULL,
    month_name      TEXT NOT NULL,
    quarter         SMALLINT NOT NULL,
    quarter_name    TEXT NOT NULL,            -- e.g. 'Q2 2026'
    year            SMALLINT NOT NULL,
    fiscal_month    SMALLINT,                -- tenant-specific fiscal calendar
    fiscal_quarter  SMALLINT,
    fiscal_year     SMALLINT,
    is_month_end    BOOLEAN NOT NULL,
    is_quarter_end  BOOLEAN NOT NULL,
    is_year_end     BOOLEAN NOT NULL
);

-- Employee dimension (slowly changing dimension - Type 2)
CREATE TABLE dim_employee (
    employee_key    SERIAL PRIMARY KEY,      -- surrogate key
    employee_id     UUID NOT NULL,           -- natural key
    tenant_id       UUID NOT NULL,
    full_name       TEXT NOT NULL,
    email           TEXT,
    role_name       TEXT NOT NULL,
    department_name TEXT,
    employment_type TEXT NOT NULL,            -- full_time, part_time, contractor
    seniority_level TEXT,
    location        TEXT,
    weekly_capacity_hours NUMERIC(5,2) NOT NULL,
    hourly_cost_rate NUMERIC(12,4) NOT NULL,  -- fully loaded cost at this point in time
    default_bill_rate NUMERIC(12,4),
    -- SCD Type 2 tracking
    effective_from  DATE NOT NULL,
    effective_to    DATE,                    -- NULL = current record
    is_current      BOOLEAN NOT NULL DEFAULT true,
    UNIQUE (employee_id, effective_from)
);

-- Project dimension
CREATE TABLE dim_project (
    project_key     SERIAL PRIMARY KEY,      -- surrogate key
    project_id      UUID NOT NULL,           -- natural key
    tenant_id       UUID NOT NULL,
    project_name    TEXT NOT NULL,
    project_code    TEXT,
    client_name     TEXT NOT NULL,            -- denormalized from client
    client_id       UUID NOT NULL,
    service_line    TEXT,
    billing_type    TEXT NOT NULL,
    contract_value  NUMERIC(14,2),
    budget_hours    NUMERIC(10,2),
    budget_amount   NUMERIC(14,2),
    target_margin   NUMERIC(5,4),
    project_status  TEXT NOT NULL,
    start_date      DATE,
    end_date        DATE,
    -- Segmentation attributes
    project_size    TEXT,                     -- 'small', 'medium', 'large', 'enterprise'
    complexity      TEXT,                     -- 'low', 'medium', 'high'
    -- SCD Type 1 (overwrite) for most fields; budget changes tracked separately
    last_updated    TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Client dimension
CREATE TABLE dim_client (
    client_key      SERIAL PRIMARY KEY,
    client_id       UUID NOT NULL UNIQUE,
    tenant_id       UUID NOT NULL,
    client_name     TEXT NOT NULL,
    industry        TEXT,
    tier            TEXT,                     -- 'enterprise', 'mid_market', 'smb'
    region          TEXT,
    account_manager TEXT,
    client_since    DATE,
    status          TEXT NOT NULL
);

-- Service line dimension
CREATE TABLE dim_service_line (
    service_line_key SERIAL PRIMARY KEY,
    service_line_id UUID NOT NULL UNIQUE,
    tenant_id       UUID NOT NULL,
    name            TEXT NOT NULL,
    target_margin   NUMERIC(5,4),
    category        TEXT                     -- 'creative', 'strategy', 'technology', 'media'
);

-- Cost category dimension
CREATE TABLE dim_cost_category (
    cost_category_key SERIAL PRIMARY KEY,
    category_name   TEXT NOT NULL,
    category_type   TEXT NOT NULL,            -- 'labour', 'expense', 'overhead', 'subcontractor'
    is_direct       BOOLEAN NOT NULL,        -- direct cost vs. indirect/allocated
    is_billable     BOOLEAN                  -- NULL for categories where it varies
);

-- Role dimension
CREATE TABLE dim_role (
    role_key        SERIAL PRIMARY KEY,
    role_id         UUID NOT NULL UNIQUE,
    tenant_id       UUID NOT NULL,
    role_name       TEXT NOT NULL,
    default_cost_rate NUMERIC(12,4),
    default_bill_rate NUMERIC(12,4)
);
```

### Fact Tables

```sql
-- Fact: Time entries (grain = one time entry)
-- This is the primary fact table for labour profitability analysis
CREATE TABLE fact_time_entry (
    time_entry_key  BIGSERIAL PRIMARY KEY,
    -- Foreign keys to dimensions
    date_key        INTEGER NOT NULL REFERENCES dim_date(date_key),
    employee_key    INTEGER NOT NULL REFERENCES dim_employee(employee_key),
    project_key     INTEGER NOT NULL REFERENCES dim_project(project_key),
    -- Degenerate dimensions (no separate table needed)
    tenant_id       UUID NOT NULL,
    time_entry_id   UUID NOT NULL,            -- source system ID
    phase_name      TEXT,
    approval_status TEXT NOT NULL,
    -- Measures (the numbers we aggregate)
    hours           NUMERIC(5,2) NOT NULL,
    is_billable     BOOLEAN NOT NULL,
    billable_hours  NUMERIC(5,2) NOT NULL,    -- hours if billable, 0 if not
    non_billable_hours NUMERIC(5,2) NOT NULL, -- hours if not billable, 0 if yes
    cost_rate       NUMERIC(12,4) NOT NULL,   -- fully loaded cost/hour
    bill_rate       NUMERIC(12,4),            -- billing rate/hour
    labour_cost     NUMERIC(14,2) NOT NULL,   -- hours * cost_rate
    billable_value  NUMERIC(14,2) NOT NULL,   -- billable_hours * bill_rate
    margin_amount   NUMERIC(14,2) NOT NULL,   -- billable_value - labour_cost
    effective_rate  NUMERIC(12,4)             -- billable_value / hours (if billable)
);
CREATE INDEX idx_fact_time_tenant_date ON fact_time_entry(tenant_id, date_key);
CREATE INDEX idx_fact_time_project ON fact_time_entry(project_key, date_key);
CREATE INDEX idx_fact_time_employee ON fact_time_entry(employee_key, date_key);

-- Fact: Financial transactions (grain = one cost or revenue event)
-- Unifies labour costs, expenses, overhead allocations, and invoice revenue
CREATE TABLE fact_financial_transaction (
    transaction_key BIGSERIAL PRIMARY KEY,
    -- Foreign keys to dimensions
    date_key        INTEGER NOT NULL REFERENCES dim_date(date_key),
    project_key     INTEGER NOT NULL REFERENCES dim_project(project_key),
    cost_category_key INTEGER NOT NULL REFERENCES dim_cost_category(cost_category_key),
    -- Degenerate dimensions
    tenant_id       UUID NOT NULL,
    source_id       UUID NOT NULL,            -- time_entry_id, expense_id, invoice_id, etc.
    source_type     TEXT NOT NULL,            -- 'time_entry', 'expense', 'overhead', 'invoice'
    -- Measures
    debit_amount    NUMERIC(14,2) NOT NULL DEFAULT 0,  -- costs
    credit_amount   NUMERIC(14,2) NOT NULL DEFAULT 0,  -- revenue
    net_amount      NUMERIC(14,2) NOT NULL,            -- credit - debit
    quantity        NUMERIC(10,2),                      -- hours or units
    unit_rate       NUMERIC(12,4),
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD'
);
CREATE INDEX idx_fact_financial_tenant ON fact_financial_transaction(tenant_id, date_key);
CREATE INDEX idx_fact_financial_project ON fact_financial_transaction(project_key, date_key);

-- Fact: Resource capacity snapshots (grain = one employee per week)
-- Pre-aggregated for utilization reporting
CREATE TABLE fact_capacity_snapshot (
    capacity_key    BIGSERIAL PRIMARY KEY,
    -- Foreign keys to dimensions
    week_start_date_key INTEGER NOT NULL REFERENCES dim_date(date_key),
    employee_key    INTEGER NOT NULL REFERENCES dim_employee(employee_key),
    -- Degenerate dimensions
    tenant_id       UUID NOT NULL,
    -- Measures
    capacity_hours  NUMERIC(5,2) NOT NULL,    -- available hours that week
    scheduled_hours NUMERIC(5,2) NOT NULL,    -- allocated to projects
    logged_hours    NUMERIC(5,2) NOT NULL,    -- actually logged
    billable_hours  NUMERIC(5,2) NOT NULL,
    non_billable_hours NUMERIC(5,2) NOT NULL,
    overtime_hours  NUMERIC(5,2) NOT NULL DEFAULT 0,
    pto_hours       NUMERIC(5,2) NOT NULL DEFAULT 0,
    -- Derived utilization metrics
    utilization_rate NUMERIC(5,4),            -- billable / capacity
    scheduling_rate NUMERIC(5,4),             -- scheduled / capacity
    realization_rate NUMERIC(5,4),            -- logged / scheduled
    UNIQUE (employee_key, week_start_date_key)
);

-- Fact: Budget performance snapshots (grain = one project per month)
-- Periodic snapshot fact for tracking budget burn over time
CREATE TABLE fact_budget_snapshot (
    budget_key      BIGSERIAL PRIMARY KEY,
    -- Foreign keys to dimensions
    month_date_key  INTEGER NOT NULL REFERENCES dim_date(date_key),
    project_key     INTEGER NOT NULL REFERENCES dim_project(project_key),
    -- Degenerate dimensions
    tenant_id       UUID NOT NULL,
    snapshot_date   DATE NOT NULL,
    -- Budget measures
    budget_hours    NUMERIC(10,2),
    budget_amount   NUMERIC(14,2),
    contract_value  NUMERIC(14,2),
    -- Cumulative actuals as of snapshot date
    cum_hours       NUMERIC(10,2) NOT NULL,
    cum_billable_hours NUMERIC(10,2) NOT NULL,
    cum_labour_cost NUMERIC(14,2) NOT NULL,
    cum_expense     NUMERIC(14,2) NOT NULL,
    cum_overhead    NUMERIC(14,2) NOT NULL,
    cum_total_cost  NUMERIC(14,2) NOT NULL,
    cum_revenue     NUMERIC(14,2) NOT NULL,
    cum_margin      NUMERIC(14,2) NOT NULL,
    -- Burn metrics
    pct_hours_used  NUMERIC(5,4),
    pct_budget_used NUMERIC(5,4),
    pct_complete    NUMERIC(5,4),             -- estimated completion percentage
    burn_ratio      NUMERIC(5,4),             -- pct_budget_used / pct_complete
    projected_final_cost NUMERIC(14,2),
    projected_final_margin NUMERIC(14,2),
    margin_percentage NUMERIC(5,4),
    -- Status indicators
    is_over_budget  BOOLEAN NOT NULL DEFAULT false,
    margin_alert    TEXT,                      -- 'on_track', 'warning', 'critical'
    UNIQUE (project_key, month_date_key)
);
```

### Analytical Queries (The Payoff)

```sql
-- 1. Project profitability by service line and quarter
-- Single fact table scan, no complex joins
SELECT
    dp.service_line,
    dd.quarter_name,
    COUNT(DISTINCT dp.project_id) AS project_count,
    SUM(ft.hours) AS total_hours,
    SUM(ft.billable_hours) AS billable_hours,
    SUM(ft.labour_cost) AS labour_cost,
    SUM(ft.billable_value) AS revenue,
    SUM(ft.margin_amount) AS margin,
    SUM(ft.margin_amount) / NULLIF(SUM(ft.billable_value), 0) AS margin_pct,
    SUM(ft.billable_value) / NULLIF(SUM(ft.billable_hours), 0) AS avg_effective_rate
FROM fact_time_entry ft
JOIN dim_project dp ON ft.project_key = dp.project_key
JOIN dim_date dd ON ft.date_key = dd.date_key
WHERE ft.tenant_id = $1
  AND dd.year = 2026
  AND ft.approval_status = 'approved'
GROUP BY dp.service_line, dd.quarter_name
ORDER BY dp.service_line, dd.quarter_name;

-- 2. Employee utilization heatmap (weekly)
SELECT
    de.full_name,
    de.role_name,
    de.department_name,
    dd.iso_week,
    fc.capacity_hours,
    fc.billable_hours,
    fc.utilization_rate,
    CASE
        WHEN fc.utilization_rate >= 0.85 THEN 'over'
        WHEN fc.utilization_rate >= 0.65 THEN 'optimal'
        WHEN fc.utilization_rate >= 0.40 THEN 'under'
        ELSE 'critical'
    END AS utilization_band
FROM fact_capacity_snapshot fc
JOIN dim_employee de ON fc.employee_key = de.employee_key AND de.is_current = true
JOIN dim_date dd ON fc.week_start_date_key = dd.date_key
WHERE fc.tenant_id = $1
  AND dd.year = 2026 AND dd.quarter = 2
ORDER BY de.department_name, de.full_name, dd.iso_week;

-- 3. Client profitability comparison (lifetime)
SELECT
    dc.client_name,
    dc.industry,
    dc.tier,
    COUNT(DISTINCT dp.project_id) AS projects,
    SUM(ff.credit_amount) AS total_revenue,
    SUM(ff.debit_amount) AS total_cost,
    SUM(ff.net_amount) AS total_margin,
    SUM(ff.net_amount) / NULLIF(SUM(ff.credit_amount), 0) AS margin_pct,
    SUM(ff.credit_amount) / NULLIF(COUNT(DISTINCT dp.project_id), 0) AS avg_project_revenue
FROM fact_financial_transaction ff
JOIN dim_project dp ON ff.project_key = dp.project_key
JOIN dim_client dc ON dp.client_id = dc.client_id
WHERE ff.tenant_id = $1
GROUP BY dc.client_name, dc.industry, dc.tier
ORDER BY total_margin DESC;

-- 4. Budget burn trend (monthly snapshot over time)
SELECT
    dp.project_name,
    dp.client_name,
    bs.snapshot_date,
    bs.pct_hours_used,
    bs.pct_budget_used,
    bs.pct_complete,
    bs.burn_ratio,
    bs.cum_margin,
    bs.margin_percentage,
    bs.margin_alert,
    bs.projected_final_margin
FROM fact_budget_snapshot bs
JOIN dim_project dp ON bs.project_key = dp.project_key
WHERE bs.tenant_id = $1
  AND dp.project_status = 'active'
ORDER BY dp.project_name, bs.snapshot_date;

-- 5. Effective rate analysis by role and client tier
SELECT
    dr.role_name,
    dc.tier AS client_tier,
    SUM(ft.billable_hours) AS billable_hours,
    SUM(ft.billable_value) AS revenue,
    SUM(ft.labour_cost) AS cost,
    SUM(ft.billable_value) / NULLIF(SUM(ft.billable_hours), 0) AS effective_rate,
    dr.default_bill_rate AS standard_rate,
    (SUM(ft.billable_value) / NULLIF(SUM(ft.billable_hours), 0))
        / NULLIF(dr.default_bill_rate, 0) AS realization_ratio
FROM fact_time_entry ft
JOIN dim_employee de ON ft.employee_key = de.employee_key
JOIN dim_role dr ON de.role_id = dr.role_id
JOIN dim_project dp ON ft.project_key = dp.project_key
JOIN dim_client dc ON dp.client_id = dc.client_id
JOIN dim_date dd ON ft.date_key = dd.date_key
WHERE ft.tenant_id = $1
  AND dd.year = 2026
  AND ft.is_billable = true
  AND ft.approval_status = 'approved'
GROUP BY dr.role_name, dc.tier, dr.default_bill_rate
ORDER BY dr.role_name, dc.tier;
```

### ETL / Real-Time Loading

```sql
-- Trigger-based real-time loading from OLTP time_entry to fact_time_entry
CREATE OR REPLACE FUNCTION load_fact_time_entry()
RETURNS TRIGGER AS $$
DECLARE
    v_date_key INTEGER;
    v_employee_key INTEGER;
    v_project_key INTEGER;
    v_billable_hours NUMERIC;
    v_non_billable_hours NUMERIC;
    v_billable_value NUMERIC;
    v_labour_cost NUMERIC;
BEGIN
    -- Resolve dimension keys
    v_date_key := TO_CHAR(NEW.entry_date, 'YYYYMMDD')::INTEGER;

    SELECT employee_key INTO v_employee_key
    FROM dim_employee
    WHERE employee_id = NEW.employee_id AND is_current = true;

    SELECT project_key INTO v_project_key
    FROM dim_project
    WHERE project_id = NEW.project_id;

    -- Calculate measures
    v_billable_hours := CASE WHEN NEW.is_billable THEN NEW.hours ELSE 0 END;
    v_non_billable_hours := CASE WHEN NEW.is_billable THEN 0 ELSE NEW.hours END;
    v_labour_cost := NEW.hours * NEW.cost_rate;
    v_billable_value := v_billable_hours * COALESCE(NEW.bill_rate, 0);

    INSERT INTO fact_time_entry (
        date_key, employee_key, project_key, tenant_id, time_entry_id,
        phase_name, approval_status, hours, is_billable,
        billable_hours, non_billable_hours,
        cost_rate, bill_rate, labour_cost, billable_value,
        margin_amount, effective_rate
    ) VALUES (
        v_date_key, v_employee_key, v_project_key, NEW.organization_id,
        NEW.id, NULL, NEW.approval_status, NEW.hours, NEW.is_billable,
        v_billable_hours, v_non_billable_hours,
        NEW.cost_rate, NEW.bill_rate, v_labour_cost, v_billable_value,
        v_billable_value - v_labour_cost,
        CASE WHEN v_billable_hours > 0 THEN v_billable_value / v_billable_hours END
    );

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_load_fact_time_entry
AFTER INSERT ON time_entry
FOR EACH ROW EXECUTE FUNCTION load_fact_time_entry();
```

---

## Pros

- **Queries are blazingly fast for the use cases that matter most.** Every profitability question -- margin by project, utilization by employee, budget burn over time, effective rate by role -- resolves to a single fact table scan with dimension lookups. No complex multi-table joins, no subqueries, no lateral joins. This is critical for real-time dashboards that agency leaders check dozens of times per day.

- **Designed for the way business users think.** Agency owners think in dimensions: "Show me profitability by service line, by quarter, for enterprise clients." The star schema maps directly to this mental model, making it intuitive to build self-service reporting features.

- **Pre-calculated measures eliminate runtime computation.** Labour cost, billable value, margin amount, utilization rate, and burn ratio are computed once at load time and stored in fact tables. Dashboard queries aggregate pre-calculated values rather than computing costs from rates and hours on every request.

- **Supports historical trend analysis natively.** The `fact_budget_snapshot` and `fact_capacity_snapshot` tables capture periodic snapshots, enabling trend analysis ("how did this project's margin evolve over the last 6 months?") without replaying transaction history.

- **Natural fit for BI tools.** Star schemas are the standard input format for Metabase, Apache Superset, Tableau, Looker, and Power BI. Connecting a BI tool to the analytical layer requires zero transformation.

- **Scales independently of OLTP.** The analytical layer can live on a read replica or a separate analytical database (e.g., ClickHouse, DuckDB) without affecting transactional performance. Fact tables can be partitioned by date for archival and performance.

- **Supports AI/ML feature engineering.** Pre-aggregated fact tables with consistent measures are ideal inputs for margin forecasting models, utilization prediction, and estimation accuracy scoring. The dimensional structure provides natural feature vectors.

---

## Cons

- **Requires a dual-layer architecture.** Maintaining both an OLTP schema for data entry and a dimensional schema for analytics means more tables, more ETL logic, and more complexity than a single-schema approach. For a small team, this is meaningful overhead.

- **ETL/loading introduces latency (unless trigger-based).** If using batch ETL, dashboards may lag behind reality. Trigger-based loading provides real-time updates but adds overhead to every write transaction and couples the OLTP and analytical layers.

- **Dimension updates require careful handling.** When an employee changes roles or a project's budget is revised, the dimension tables need Slowly Changing Dimension (SCD) logic. Type 2 SCD (preserving history with effective dates) adds significant complexity.

- **Denormalization increases storage.** Fact tables intentionally duplicate dimension attributes (client_name in dim_project, role_name in dim_employee). For a single-tenant deployment this is negligible, but for a multi-tenant SaaS with thousands of agencies, storage grows faster.

- **Not suited for transactional operations.** Star schemas are read-optimized. Time entry submission, expense approval workflows, and invoice creation should not run against fact tables. The OLTP layer must remain for these operations.

- **Schema changes require full reloads.** If a new measure is added to a fact table or a dimension gains a new attribute, existing data must be backfilled. Unlike the event-sourced approach, there is no event replay -- the backfill must query the OLTP layer.

- **Over-engineering risk for MVP.** A full star schema with four fact tables and seven dimension tables is substantial infrastructure. If the product does not yet have product-market fit, this investment may be premature.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| OLTP Database | PostgreSQL 16+ (lightweight normalized schema for data entry) |
| Analytical Database | PostgreSQL (same instance, separate schema) for start; ClickHouse or DuckDB for scale |
| ETL | Trigger-based loading for real-time; pg_cron for periodic snapshots (capacity, budget burn) |
| BI Layer | Metabase or Apache Superset for self-service dashboards |
| Date Dimension | Pre-populate with 10 years of dates; include fiscal calendar columns per tenant |
| SCD Management | dbt (data build tool) for dimension loading and Type 2 SCD handling |
| Partitioning | Range-partition fact tables by date_key (monthly) for query performance and archival |
| Multi-tenancy | tenant_id in all fact tables; RLS or schema-per-tenant for isolation |

---

## Migration and Scaling Considerations

- **Start with the OLTP layer, add analytics incrementally.** Build the normalized OLTP schema first (similar to Suggestion 1), then add one fact table at a time as dashboard requirements emerge. Begin with `fact_time_entry` (the most impactful for profitability visibility), then add `fact_capacity_snapshot`, `fact_financial_transaction`, and `fact_budget_snapshot` as the product matures.

- **Same-database deployment for early stage.** Run both OLTP and analytical schemas in the same PostgreSQL instance, separated by schema (`app.time_entry` vs `analytics.fact_time_entry`). This eliminates infrastructure complexity while preserving logical separation.

- **Migrate analytics to dedicated engine at scale.** When analytical query volume exceeds what PostgreSQL can handle alongside OLTP workloads, migrate the star schema to ClickHouse (columnar, optimized for analytical aggregations) or DuckDB (embedded analytical engine). The dimensional schema translates directly.

- **dbt for transformation management.** Use dbt to manage the ETL/ELT from OLTP to analytical tables. dbt provides version-controlled SQL transformations, incremental loading, and built-in testing for data quality.

- **Snapshot scheduling.** `fact_capacity_snapshot` should be generated weekly (Sunday night or Monday morning). `fact_budget_snapshot` should be generated monthly (first of each month). These periodic snapshots capture point-in-time state for trend analysis.

- **Data import strategy.** When importing historical data from Harvest, Toggl, or accounting systems, load directly into the OLTP layer and let the ETL triggers propagate to fact tables. For large historical imports, bulk-load fact tables directly with a one-time ETL script.

- **Tenant onboarding.** When a new agency signs up, generate their date dimension with tenant-specific fiscal calendar settings. Pre-populate dim_employee and dim_project from their initial setup wizard. The fact tables will populate naturally as they begin entering data.

---

## Sources

- [Star Schema Guide: Data Warehouse Modeling Explained -- MotherDuck](https://motherduck.com/learn/star-schema-data-warehouse-guide/)
- [What Is a Star Schema? -- Snowflake](https://www.snowflake.com/en/fundamentals/star-schema/)
- [Understanding Star Schema in Data Warehouse Modelling -- Hevo](https://hevodata.com/learn/star-schema-data-modelling/)
- [Star Schema -- Databricks](https://www.databricks.com/glossary/star-schema)
- [Data Warehouse Schemas: Star, Snowflake & Galaxy Explained -- Exasol](https://www.exasol.com/hub/data-warehouse/schemas/)
- [Star schemas: An efficient way to put your data to work -- Fivetran](https://www.fivetran.com/learn/star-schema)
- [Star Schema in Data Warehouse modeling -- GeeksforGeeks](https://www.geeksforgeeks.org/dbms/star-schema-in-data-warehouse-modeling/)
