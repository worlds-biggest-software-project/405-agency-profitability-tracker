# Data Model Suggestion 3: Hybrid Relational + JSONB/Document Approach

> Agency Profitability Tracker -- Candidate #405
> Generated: 2026-05-25

---

## Summary

A hybrid architecture that uses PostgreSQL as both a relational database and a document store. Core financial entities (projects, employees, time entries, invoices) are stored in normalized relational tables with strict schema enforcement, while tenant-specific configurations, flexible metadata, custom fields, overhead allocation rules, and integration sync payloads are stored in JSONB columns. This approach preserves ACID guarantees and referential integrity for critical financial data while providing schema-free flexibility for the parts of the domain that vary significantly between agencies -- cost structures, billing arrangements, custom reporting dimensions, and integration mappings.

---

## Key Entities and Relationships

### Design Principle: Relational Core, Document Edges

```
RELATIONAL (strict schema, FK constraints, indexable)
  |-- organization, client, employee, role, department
  |-- project, project_phase, project_assignment
  |-- time_entry, expense
  |-- invoice, invoice_line_item
  |-- overhead_allocation

JSONB COLUMNS (flexible, tenant-configurable)
  |-- project.custom_fields        -- agency-specific metadata
  |-- project.billing_config       -- complex billing arrangements
  |-- employee.skills              -- skill tags and proficiency
  |-- time_entry.metadata          -- integration source data
  |-- overhead_category.rules      -- configurable allocation logic
  |-- rate_card.rate_rules         -- complex rate determination logic
  |-- report_config.definition     -- custom dashboard definitions
```

### Schema Snippets

```sql
-- Organization with flexible settings
CREATE TABLE organization (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',
    fiscal_year_start_month SMALLINT NOT NULL DEFAULT 1,
    -- JSONB: tenant-specific settings that vary widely between agencies
    settings        JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*  settings example:
        {
          "default_billing_type": "time_and_materials",
          "overtime_multiplier": 1.5,
          "overtime_threshold_weekly": 40,
          "margin_alert_threshold": 0.15,
          "approval_workflow": "manager_then_finance",
          "currency_display": { "symbol": "$", "decimal_places": 2 },
          "fiscal_periods": "monthly",
          "integrations": {
            "quickbooks": { "company_id": "xxx", "sync_frequency": "hourly" },
            "harvest": { "account_id": "yyy", "auto_import": true }
          }
        }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Clients with flexible segmentation attributes
CREATE TABLE client (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'active',
    -- Relational: commonly queried attributes
    industry        TEXT,
    tier            TEXT,               -- e.g. 'enterprise', 'mid_market', 'smb'
    -- JSONB: flexible segmentation and CRM data
    attributes      JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*  attributes example:
        {
          "account_manager": "Jane Smith",
          "region": "APAC",
          "contract_type": "retainer",
          "payment_terms_days": 30,
          "credit_limit": 50000,
          "tags": ["strategic", "high-growth"],
          "crm_id": "sf-001234",
          "custom_fields": {
            "nps_score": 72,
            "onboarding_date": "2025-03-15"
          }
        }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, name)
);
CREATE INDEX idx_client_attributes ON client USING GIN (attributes);

-- Employees with flexible skills and metadata
CREATE TABLE employee (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    role_id         UUID REFERENCES role(id),
    department_id   UUID REFERENCES department(id),
    full_name       TEXT NOT NULL,
    email           TEXT,
    employment_type TEXT NOT NULL DEFAULT 'full_time',
    status          TEXT NOT NULL DEFAULT 'active',
    weekly_capacity_hours NUMERIC(5,2) NOT NULL DEFAULT 40.0,
    start_date      DATE NOT NULL,
    end_date        DATE,
    -- JSONB: skills, certifications, and custom HR data
    profile         JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*  profile example:
        {
          "skills": [
            { "name": "React", "proficiency": "expert", "years": 5 },
            { "name": "UX Design", "proficiency": "intermediate", "years": 2 }
          ],
          "certifications": ["PMP", "AWS Solutions Architect"],
          "location": "Sydney",
          "timezone": "Australia/Sydney",
          "seniority_level": "senior",
          "hr_system_id": "bamboo-456",
          "cost_components": {
            "annual_salary": 120000,
            "benefits_annual": 18000,
            "payroll_tax_rate": 0.0975
          }
        }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_employee_skills ON employee USING GIN ((profile -> 'skills'));

-- Projects with flexible billing configuration
CREATE TABLE project (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    client_id       UUID NOT NULL REFERENCES client(id),
    service_line_id UUID REFERENCES service_line(id),
    name            TEXT NOT NULL,
    code            TEXT,
    status          TEXT NOT NULL DEFAULT 'active',
    -- Relational: core financial fields (always queried, aggregated)
    billing_type    TEXT NOT NULL DEFAULT 'time_and_materials',
    contract_value  NUMERIC(14,2),
    budget_hours    NUMERIC(10,2),
    budget_amount   NUMERIC(14,2),
    start_date      DATE,
    end_date        DATE,
    -- JSONB: complex billing arrangements that vary per project
    billing_config  JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*  billing_config examples by billing_type:

        -- Time & Materials:
        {
          "rate_type": "per_role",
          "rate_card_id": "uuid-of-rate-card",
          "cap_type": "soft",
          "cap_amount": 150000,
          "discount_percentage": 10,
          "minimum_hours_per_week": 20
        }

        -- Fixed Price with milestones:
        {
          "milestones": [
            { "name": "Discovery", "amount": 25000, "due_date": "2026-03-01" },
            { "name": "Design", "amount": 35000, "due_date": "2026-04-15" },
            { "name": "Development", "amount": 60000, "due_date": "2026-06-30" },
            { "name": "Launch", "amount": 30000, "due_date": "2026-07-31" }
          ],
          "change_order_rate": 175
        }

        -- Retainer:
        {
          "monthly_retainer": 15000,
          "included_hours": 80,
          "overage_rate": 200,
          "rollover_hours": true,
          "rollover_max_months": 2,
          "billing_day": 1
        }
    */
    -- JSONB: agency-defined custom fields
    custom_fields   JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*  custom_fields example:
        {
          "project_type": "website_redesign",
          "complexity": "high",
          "lead_source": "referral",
          "pm_notes": "Client prefers weekly status calls",
          "risk_score": 3.5
        }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_project_billing_config ON project USING GIN (billing_config);
CREATE INDEX idx_project_custom_fields ON project USING GIN (custom_fields);

-- Time entries: relational core with metadata
CREATE TABLE time_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    employee_id     UUID NOT NULL REFERENCES employee(id),
    project_id      UUID NOT NULL REFERENCES project(id),
    project_phase_id UUID REFERENCES project_phase(id),
    -- Relational: always queried, aggregated, reported on
    entry_date      DATE NOT NULL,
    hours           NUMERIC(5,2) NOT NULL CHECK (hours > 0),
    is_billable     BOOLEAN NOT NULL DEFAULT true,
    approval_status TEXT NOT NULL DEFAULT 'pending',
    -- Snapshot rates at entry time (denormalized for performance)
    cost_rate       NUMERIC(12,4) NOT NULL,
    bill_rate       NUMERIC(12,4),
    -- JSONB: integration source data and flexible metadata
    metadata        JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*  metadata example:
        {
          "source": "harvest",
          "external_id": "harvest-time-entry-12345",
          "imported_at": "2026-05-15T10:30:00Z",
          "task_name": "Frontend Development",
          "tags": ["sprint-12", "feature-auth"],
          "timer_start": "2026-05-15T09:00:00Z",
          "timer_end": "2026-05-15T11:30:00Z",
          "description_long": "Implemented OAuth2 login flow and session management"
        }
    */
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_time_entry_lookup ON time_entry(organization_id, project_id, entry_date);
CREATE INDEX idx_time_entry_employee ON time_entry(employee_id, entry_date);
CREATE INDEX idx_time_entry_metadata ON time_entry USING GIN (metadata);

-- Flexible rate cards (complex rate determination rules)
CREATE TABLE rate_card (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    effective_from  DATE NOT NULL,
    effective_to    DATE,
    status          TEXT NOT NULL DEFAULT 'active',
    -- JSONB: rate rules that vary by role, seniority, project type, client
    rate_rules      JSONB NOT NULL,
    /*  rate_rules example:
        {
          "default_rate": 150,
          "by_role": {
            "Senior Designer": 175,
            "Junior Developer": 120,
            "Project Manager": 160,
            "Strategy Director": 250
          },
          "client_overrides": {
            "client-uuid-123": {
              "discount_pct": 15,
              "reason": "Volume discount - 3 year contract"
            }
          },
          "overtime_multiplier": 1.5,
          "weekend_multiplier": 2.0,
          "rush_surcharge_pct": 25
        }
    */
    UNIQUE (organization_id, name, effective_from)
);

-- Overhead categories with configurable allocation rules
CREATE TABLE overhead_category (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    category_type   TEXT NOT NULL DEFAULT 'facility',
        -- facility, software, management, insurance, other
    -- JSONB: flexible allocation rules
    allocation_rules JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*  allocation_rules example:
        {
          "method": "revenue_weighted",
          "frequency": "monthly",
          "source": "manual",         -- or "quickbooks_sync"
          "fixed_monthly_amount": 12000,
          "exclusions": ["internal_projects"],
          "caps": {
            "max_per_project_pct": 0.20,
            "min_allocation": 100
          },
          "learning": {
            "enabled": true,
            "model": "rolling_12_month_average",
            "last_calibrated": "2026-04-01"
          }
        }
    */
    UNIQUE (organization_id, name)
);

-- Custom report/dashboard configurations per tenant
CREATE TABLE report_config (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    report_type     TEXT NOT NULL,       -- 'profitability', 'utilization', 'forecast'
    created_by      UUID REFERENCES employee(id),
    -- JSONB: full report definition
    definition      JSONB NOT NULL,
    /*  definition example:
        {
          "metrics": ["gross_margin", "effective_rate", "utilization_rate"],
          "dimensions": ["service_line", "client_tier"],
          "filters": {
            "date_range": "last_quarter",
            "status": ["active", "completed"],
            "min_project_value": 10000
          },
          "visualization": "bar_chart",
          "schedule": { "frequency": "weekly", "day": "monday", "recipients": ["pm@agency.com"] },
          "thresholds": {
            "gross_margin": { "warning": 0.20, "critical": 0.10 }
          }
        }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Integration sync log (JSONB-heavy for heterogeneous payloads)
CREATE TABLE integration_sync (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organization(id),
    integration     TEXT NOT NULL,       -- 'quickbooks', 'xero', 'harvest', 'toggl'
    direction       TEXT NOT NULL,       -- 'inbound', 'outbound'
    entity_type     TEXT NOT NULL,       -- 'time_entry', 'invoice', 'client', 'expense'
    entity_id       UUID,               -- local entity ID
    external_id     TEXT,               -- ID in external system
    status          TEXT NOT NULL DEFAULT 'pending',
    -- JSONB: raw payloads from external systems
    request_payload  JSONB,
    response_payload JSONB,
    error_details   JSONB,
    synced_at       TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_integration_sync_lookup ON integration_sync(
    organization_id, integration, entity_type, status
);
```

### Querying Hybrid Data

```sql
-- Find all projects with retainer billing where rollover is enabled
SELECT p.id, p.name, p.billing_config->>'monthly_retainer' AS retainer_amount,
       p.billing_config->>'included_hours' AS included_hours
FROM project p
WHERE p.organization_id = $1
  AND p.billing_type = 'retainer'
  AND (p.billing_config->>'rollover_hours')::boolean = true;

-- Find employees with specific skills for project staffing
SELECT e.id, e.full_name, skill->>'name' AS skill_name,
       skill->>'proficiency' AS proficiency
FROM employee e,
     jsonb_array_elements(e.profile->'skills') AS skill
WHERE e.organization_id = $1
  AND skill->>'name' = 'React'
  AND skill->>'proficiency' IN ('expert', 'senior');

-- Profitability report enriched with custom fields
SELECT p.id, p.name, p.custom_fields->>'complexity' AS complexity,
       p.custom_fields->>'project_type' AS project_type,
       SUM(te.hours) AS total_hours,
       SUM(te.hours * te.cost_rate) AS total_cost,
       SUM(CASE WHEN te.is_billable THEN te.hours * te.bill_rate ELSE 0 END) AS billable_revenue
FROM project p
JOIN time_entry te ON te.project_id = p.id AND te.approval_status = 'approved'
WHERE p.organization_id = $1
GROUP BY p.id, p.name, p.custom_fields->>'complexity', p.custom_fields->>'project_type';

-- Time entries imported from Harvest with original source data
SELECT te.id, te.entry_date, te.hours, te.is_billable,
       te.metadata->>'source' AS import_source,
       te.metadata->>'external_id' AS harvest_id,
       te.metadata->>'task_name' AS original_task
FROM time_entry te
WHERE te.project_id = $1
  AND te.metadata->>'source' = 'harvest';
```

### JSON Schema Validation (Application Layer)

```typescript
// Validate billing_config structure before persistence
const retainerBillingSchema = {
  type: 'object',
  required: ['monthly_retainer', 'included_hours'],
  properties: {
    monthly_retainer: { type: 'number', minimum: 0 },
    included_hours: { type: 'number', minimum: 0 },
    overage_rate: { type: 'number', minimum: 0 },
    rollover_hours: { type: 'boolean' },
    rollover_max_months: { type: 'integer', minimum: 1, maximum: 12 },
    billing_day: { type: 'integer', minimum: 1, maximum: 28 },
  },
  additionalProperties: false,
};

// PostgreSQL CHECK constraint for basic JSONB validation
// ALTER TABLE project ADD CONSTRAINT valid_billing_config CHECK (
//   billing_type != 'retainer' OR (
//     billing_config ? 'monthly_retainer' AND
//     billing_config ? 'included_hours' AND
//     (billing_config->>'monthly_retainer')::numeric >= 0
//   )
// );
```

---

## Pros

- **Best of both worlds: integrity where it matters, flexibility where it is needed.** Financial aggregation columns (hours, rates, amounts) get full relational treatment with constraints, indexes, and type safety. Billing configurations, custom fields, and integration payloads get document-store flexibility without sacrificing ACID guarantees.

- **Single database engine simplifies operations.** No need to run and synchronize both PostgreSQL and MongoDB. PostgreSQL's JSONB with GIN indexes provides document-store query capabilities while maintaining a single backup, replication, and monitoring stack.

- **Tenant-specific customization without migrations.** Agencies have wildly different billing arrangements (T&M with caps, fixed-price with milestones, retainers with rollover, blended models). Storing these as JSONB means new billing structures can be supported without schema changes -- crucial for a multi-tenant SaaS product.

- **Integration-friendly.** Raw payloads from Harvest, Toggl, QuickBooks, and Xero can be stored verbatim in JSONB columns, preserving the original data for debugging and reconciliation while mapping key fields to relational columns for aggregation.

- **Supports progressive feature rollout.** New features can be prototyped using JSONB columns, then promoted to dedicated relational columns once the schema stabilizes. This reduces migration risk during rapid iteration.

- **Skills-based resource matching.** Storing employee skills as a JSONB array with proficiency levels supports the resource-to-project matching feature without a complex many-to-many relational schema (employee_skill, skill, proficiency_level tables).

- **Custom reporting dimensions.** Agencies can define their own project classification fields (complexity, lead source, project type) via custom_fields JSONB without requesting schema changes from the platform.

---

## Cons

- **JSONB columns lack referential integrity.** A `billing_config` referencing a `rate_card_id` cannot use a foreign key constraint. Validation must be enforced in the application layer, increasing the risk of orphaned references.

- **Schema validation is application-side responsibility.** PostgreSQL does not natively validate JSONB structure against a JSON Schema. Application code or database CHECK constraints must enforce structure, creating a gap between what the database allows and what the application expects.

- **JSONB query performance is slower than relational columns for complex aggregations.** While GIN indexes make containment queries (`@>`) fast, extracting and aggregating values from JSONB (`(config->>'amount')::numeric`) is slower than querying native NUMERIC columns. Financial calculations should always use relational columns, not JSONB.

- **Risk of "JSONB creep."** Without discipline, developers may default to putting everything in JSONB columns, gradually eroding the benefits of the relational model. Clear guidelines are needed about what belongs in relational columns versus JSONB.

- **JSONB document size concerns.** For projects with many milestones or complex rate cards, the JSONB column can grow large. Documents exceeding ~2 KB trigger TOAST storage in PostgreSQL, adding I/O overhead.

- **Reporting tools may struggle with JSONB.** Business intelligence tools (Metabase, Looker, Tableau) work best with flat relational schemas. JSONB data may require views or transformations to be accessible to reporting layers.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Database | PostgreSQL 16+ with JSONB and GIN indexes |
| ORM / Query Builder | Drizzle ORM (TypeScript) with JSONB column support; or Prisma with `Json` type |
| JSONB Validation | Ajv (JSON Schema validator) in application layer; PostgreSQL CHECK constraints for critical invariants |
| Indexing | GIN indexes on JSONB columns; B-tree expression indexes on frequently filtered JSONB paths |
| Multi-tenancy | Row-Level Security with `organization_id`; JSONB settings per tenant |
| Migrations | dbmate for relational schema; JSONB columns are migration-free by nature |
| Reporting | Create relational views that flatten JSONB for BI tool consumption |
| Search | PostgreSQL full-text search for relational fields; GIN containment queries for JSONB |

---

## Migration and Scaling Considerations

- **Guideline: when to use JSONB vs. relational columns.** A field should be relational if it is: (a) used in WHERE clauses, GROUP BY, or JOIN conditions frequently; (b) involved in financial calculations or aggregations; (c) referenced by foreign keys. A field should be JSONB if it is: (a) tenant-specific or varies widely across organizations; (b) not aggregated or used in financial calculations; (c) a raw payload from an external system; (d) evolving rapidly during development.

- **Promoting JSONB to relational.** When a JSONB field stabilizes and becomes a core query target, promote it to a relational column with a migration: `ALTER TABLE project ADD COLUMN complexity TEXT; UPDATE project SET complexity = custom_fields->>'complexity'; CREATE INDEX ...`. This is a one-way, non-destructive migration.

- **JSONB indexing strategy.** For each JSONB column, start with a GIN index for containment queries. As query patterns emerge, add expression indexes on specific paths: `CREATE INDEX idx_project_complexity ON project ((custom_fields->>'complexity'))`.

- **Integration sync data lifecycle.** The `integration_sync` table will grow rapidly. Partition by `created_at` (monthly) and archive old sync records after 90 days. The raw payloads are valuable for debugging but not needed long-term in the active database.

- **Data import from existing tools.** Map Harvest, Toggl, and Jira time entries to the relational `time_entry` columns, and store the original payload in `metadata` JSONB. This preserves traceability back to the source system while enabling consistent aggregation.

- **Performance monitoring.** Track JSONB column sizes and TOAST hit rates. If a specific JSONB column consistently exceeds 8 KB, consider normalizing its contents into a separate table.

---

## Sources

- [PostgreSQL JSONB -- Powerful Storage for Semi-Structured Data](https://www.architecture-weekly.com/p/postgresql-jsonb-powerful-storage)
- [JSONB: PostgreSQL's Secret Weapon for Flexible Data Modeling](https://medium.com/@richardhightower/jsonb-postgresqls-secret-weapon-for-flexible-data-modeling-cf2f5087168f)
- [PostgreSQL as NoSQL: The Complete Guide for SaaS Leaders](https://medium.com/@hashbyt/postgresql-as-nosql-the-complete-guide-for-saas-leaders-1c772b8ed107)
- [EF Core 10 Turns PostgreSQL into a Hybrid Relational-Document DB](https://trailheadtechnology.com/ef-core-10-turns-postgresql-into-a-hybrid-relational-document-db/)
- [SQL/JSON Data Model and JSON in SQL](https://www.tigerdata.com/learn/sql-json-data-model-and-json-in-sql-a-postgresql-perspective)
- [How to Use PostgreSQL JSONB for Document Storage](https://oneuptime.com/blog/post/2026-01-21-postgresql-jsonb/view)
