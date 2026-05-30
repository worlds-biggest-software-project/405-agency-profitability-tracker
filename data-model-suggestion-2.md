# Data Model Suggestion 2: Event-Sourced / CQRS Approach

> Agency Profitability Tracker -- Candidate #405
> Generated: 2026-05-25

---

## Summary

An event-sourced architecture with Command Query Responsibility Segregation (CQRS) where all state changes are captured as immutable domain events in an append-only event store. The write side records business events ("TimeEntryLogged", "ExpenseSubmitted", "InvoiceIssued", "OverheadAllocated"), while the read side maintains multiple purpose-built projections -- real-time profitability dashboards, utilization heatmaps, margin forecasts -- each optimized for its specific query pattern. This approach is particularly compelling for a financial system where auditability, complete history, and the ability to reconstruct state at any point in time are first-class requirements.

---

## Key Entities and Relationships

### Event Store Structure

The event store is the single source of truth. All domain events are appended and never modified.

```
EventStore (append-only)
  |-- streams organized by --> Aggregate (Project, Employee, Client, Invoice)
  |
  Read Projections (derived from events)
  |-- ProjectProfitabilityView
  |-- EmployeeUtilizationView
  |-- ClientLifetimeValueView
  |-- OverheadAllocationView
  |-- MarginForecastView
  |-- BudgetBurnView
```

### Write Side: Event Store Schema

```sql
-- Core event store table (append-only, immutable)
CREATE TABLE event_store (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,           -- aggregate identifier
    stream_type     TEXT NOT NULL,            -- 'Project', 'Employee', 'Invoice', etc.
    event_type      TEXT NOT NULL,            -- 'TimeEntryLogged', 'ExpenseSubmitted', etc.
    event_version   BIGINT NOT NULL,          -- ordering within the stream
    tenant_id       UUID NOT NULL,            -- organization isolation
    event_data      JSONB NOT NULL,           -- full event payload
    metadata        JSONB NOT NULL DEFAULT '{}', -- correlation_id, causation_id, user_id
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_id, event_version)
);

-- Optimized indexes for event replay and projection
CREATE INDEX idx_event_store_stream ON event_store(stream_id, event_version);
CREATE INDEX idx_event_store_type ON event_store(event_type, created_at);
CREATE INDEX idx_event_store_tenant ON event_store(tenant_id, created_at);

-- Snapshot table for aggregate state recovery (avoids full replay)
CREATE TABLE aggregate_snapshot (
    stream_id       UUID PRIMARY KEY,
    stream_type     TEXT NOT NULL,
    snapshot_version BIGINT NOT NULL,
    state_data      JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Domain Events Catalogue

```typescript
// === Project Lifecycle Events ===

interface ProjectCreated {
  eventType: 'ProjectCreated';
  projectId: string;
  clientId: string;
  name: string;
  billingType: 'time_and_materials' | 'fixed_price' | 'retainer' | 'blended';
  contractValue?: number;
  budgetHours?: number;
  budgetAmount?: number;
  serviceLine?: string;
  startDate: string;
  endDate?: string;
}

interface ProjectBudgetRevised {
  eventType: 'ProjectBudgetRevised';
  projectId: string;
  previousBudgetHours: number;
  newBudgetHours: number;
  previousBudgetAmount: number;
  newBudgetAmount: number;
  reason: string;
}

// === Time Tracking Events ===

interface TimeEntryLogged {
  eventType: 'TimeEntryLogged';
  timeEntryId: string;
  employeeId: string;
  projectId: string;
  phaseId?: string;
  entryDate: string;
  hours: number;
  isBillable: boolean;
  description?: string;
  costRateAtTime: number;      // captured at event time for immutability
  billRateAtTime: number;      // captured at event time for immutability
}

interface TimeEntryApproved {
  eventType: 'TimeEntryApproved';
  timeEntryId: string;
  approvedBy: string;
  approvedAt: string;
}

interface TimeEntryRejected {
  eventType: 'TimeEntryRejected';
  timeEntryId: string;
  rejectedBy: string;
  reason: string;
}

interface TimeEntryAdjusted {
  eventType: 'TimeEntryAdjusted';
  timeEntryId: string;
  previousHours: number;
  adjustedHours: number;
  adjustedBy: string;
  reason: string;
}

// === Financial Events ===

interface ExpenseSubmitted {
  eventType: 'ExpenseSubmitted';
  expenseId: string;
  projectId: string;
  employeeId?: string;
  category: string;
  amount: number;
  currencyCode: string;
  expenseDate: string;
  isBillable: boolean;
  description: string;
}

interface InvoiceIssued {
  eventType: 'InvoiceIssued';
  invoiceId: string;
  projectId: string;
  clientId: string;
  invoiceNumber: string;
  lineItems: Array<{
    description: string;
    quantity: number;
    unitPrice: number;
    amount: number;
    relatedTimeEntryIds?: string[];
    relatedExpenseIds?: string[];
  }>;
  subtotal: number;
  taxAmount: number;
  total: number;
  issueDate: string;
  dueDate: string;
}

interface PaymentReceived {
  eventType: 'PaymentReceived';
  invoiceId: string;
  amount: number;
  paymentDate: string;
  paymentMethod: string;
}

// === Cost and Rate Events ===

interface EmployeeCostRateSet {
  eventType: 'EmployeeCostRateSet';
  employeeId: string;
  hourlyRate: number;
  effectiveFrom: string;
  components: {
    baseSalaryPerHour: number;
    benefitsPerHour: number;
    overheadSharePerHour: number;
  };
}

interface OverheadAllocated {
  eventType: 'OverheadAllocated';
  overheadCategoryId: string;
  categoryName: string;
  periodStart: string;
  periodEnd: string;
  totalAmount: number;
  allocations: Array<{
    projectId: string;
    allocatedAmount: number;
    basisValue: number;     // e.g. revenue share or headcount used
  }>;
  allocationMethod: string;  // revenue_weighted, headcount_weighted, etc.
}

// === Margin Alert Events ===

interface MarginThresholdBreached {
  eventType: 'MarginThresholdBreached';
  projectId: string;
  currentMargin: number;
  thresholdMargin: number;
  burnRate: number;          // hours consumed / hours budgeted
  projectedFinalMargin: number;
}
```

### Read Side: Projection Schemas

```sql
-- Projection: Real-time project profitability (updated by event handlers)
CREATE TABLE proj_project_profitability (
    project_id          UUID PRIMARY KEY,
    tenant_id           UUID NOT NULL,
    project_name        TEXT NOT NULL,
    client_id           UUID NOT NULL,
    client_name         TEXT NOT NULL,
    service_line        TEXT,
    billing_type        TEXT NOT NULL,
    contract_value      NUMERIC(14,2),
    budget_hours        NUMERIC(10,2),
    budget_amount       NUMERIC(14,2),
    -- Accumulated from events
    actual_hours        NUMERIC(10,2) NOT NULL DEFAULT 0,
    billable_hours      NUMERIC(10,2) NOT NULL DEFAULT 0,
    labour_cost         NUMERIC(14,2) NOT NULL DEFAULT 0,
    expense_total       NUMERIC(14,2) NOT NULL DEFAULT 0,
    overhead_total      NUMERIC(14,2) NOT NULL DEFAULT 0,
    total_cost          NUMERIC(14,2) NOT NULL DEFAULT 0,
    invoiced_total      NUMERIC(14,2) NOT NULL DEFAULT 0,
    paid_total          NUMERIC(14,2) NOT NULL DEFAULT 0,
    -- Derived metrics
    gross_margin        NUMERIC(14,2) NOT NULL DEFAULT 0,
    margin_percentage   NUMERIC(5,4),
    effective_rate      NUMERIC(12,4),         -- revenue / billable hours
    burn_rate           NUMERIC(5,4),          -- actual hours / budget hours
    -- Tracking
    last_event_id       UUID,
    last_updated_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_proj_profitability_tenant ON proj_project_profitability(tenant_id);

-- Projection: Employee utilization (rolling weekly/monthly)
CREATE TABLE proj_employee_utilization (
    employee_id         UUID NOT NULL,
    tenant_id           UUID NOT NULL,
    period_type         TEXT NOT NULL,          -- 'week', 'month', 'quarter'
    period_start        DATE NOT NULL,
    total_hours         NUMERIC(10,2) NOT NULL DEFAULT 0,
    billable_hours      NUMERIC(10,2) NOT NULL DEFAULT 0,
    non_billable_hours  NUMERIC(10,2) NOT NULL DEFAULT 0,
    capacity_hours      NUMERIC(10,2) NOT NULL,
    utilization_rate    NUMERIC(5,4),          -- billable / capacity
    labour_cost         NUMERIC(14,2) NOT NULL DEFAULT 0,
    revenue_generated   NUMERIC(14,2) NOT NULL DEFAULT 0,
    last_updated_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (employee_id, period_type, period_start)
);

-- Projection: Budget burn tracking (real-time per project)
CREATE TABLE proj_budget_burn (
    project_id          UUID NOT NULL,
    tenant_id           UUID NOT NULL,
    as_of_date          DATE NOT NULL,
    hours_consumed      NUMERIC(10,2) NOT NULL,
    hours_remaining     NUMERIC(10,2) NOT NULL,
    cost_consumed       NUMERIC(14,2) NOT NULL,
    cost_remaining      NUMERIC(14,2) NOT NULL,
    percent_complete    NUMERIC(5,4),          -- estimated
    percent_budget_used NUMERIC(5,4),
    burn_ratio          NUMERIC(5,4),          -- % budget / % complete
    projected_overrun   NUMERIC(14,2),
    PRIMARY KEY (project_id, as_of_date)
);

-- Projection: Client lifetime value
CREATE TABLE proj_client_value (
    client_id           UUID PRIMARY KEY,
    tenant_id           UUID NOT NULL,
    total_revenue       NUMERIC(14,2) NOT NULL DEFAULT 0,
    total_cost          NUMERIC(14,2) NOT NULL DEFAULT 0,
    total_margin        NUMERIC(14,2) NOT NULL DEFAULT 0,
    avg_margin_pct      NUMERIC(5,4),
    project_count       INTEGER NOT NULL DEFAULT 0,
    avg_project_value   NUMERIC(14,2),
    first_project_date  DATE,
    last_project_date   DATE,
    last_updated_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Command Handlers (Write Side)

```typescript
class ProjectAggregate {
  private state: ProjectState;
  private uncommittedEvents: DomainEvent[] = [];

  logTimeEntry(cmd: LogTimeEntryCommand): void {
    // Business rule validation
    if (this.state.status !== 'active') {
      throw new Error('Cannot log time to inactive project');
    }
    if (cmd.hours <= 0 || cmd.hours > 24) {
      throw new Error('Invalid hours value');
    }

    // Look up current rates (captured at event time)
    const costRate = this.rateLookup.getCostRate(cmd.employeeId, cmd.entryDate);
    const billRate = this.rateLookup.getBillRate(
      cmd.employeeId, this.state.projectId, cmd.entryDate
    );

    this.apply({
      eventType: 'TimeEntryLogged',
      timeEntryId: generateId(),
      employeeId: cmd.employeeId,
      projectId: this.state.projectId,
      entryDate: cmd.entryDate,
      hours: cmd.hours,
      isBillable: cmd.isBillable,
      description: cmd.description,
      costRateAtTime: costRate,
      billRateAtTime: billRate,
    });

    // Check if margin threshold is breached
    const projectedMargin = this.calculateProjectedMargin();
    if (projectedMargin < this.state.targetMargin) {
      this.apply({
        eventType: 'MarginThresholdBreached',
        projectId: this.state.projectId,
        currentMargin: projectedMargin,
        thresholdMargin: this.state.targetMargin,
        burnRate: this.state.actualHours / this.state.budgetHours,
        projectedFinalMargin: projectedMargin,
      });
    }
  }
}
```

### Event Handlers (Read Side Projections)

```typescript
class ProfitabilityProjectionHandler {
  async handle(event: DomainEvent): Promise<void> {
    switch (event.eventType) {
      case 'TimeEntryLogged':
        await this.onTimeEntryLogged(event);
        break;
      case 'TimeEntryApproved':
        await this.onTimeEntryApproved(event);
        break;
      case 'ExpenseSubmitted':
        await this.onExpenseSubmitted(event);
        break;
      case 'InvoiceIssued':
        await this.onInvoiceIssued(event);
        break;
      case 'OverheadAllocated':
        await this.onOverheadAllocated(event);
        break;
    }
  }

  private async onTimeEntryLogged(event: TimeEntryLogged): Promise<void> {
    const labourCost = event.hours * event.costRateAtTime;
    await sql`
      UPDATE proj_project_profitability SET
        actual_hours = actual_hours + ${event.hours},
        billable_hours = billable_hours + ${event.isBillable ? event.hours : 0},
        labour_cost = labour_cost + ${labourCost},
        total_cost = total_cost + ${labourCost},
        gross_margin = invoiced_total - (total_cost + ${labourCost}),
        margin_percentage = CASE
          WHEN invoiced_total > 0
          THEN (invoiced_total - (total_cost + ${labourCost})) / invoiced_total
        END,
        effective_rate = CASE
          WHEN (billable_hours + ${event.isBillable ? event.hours : 0}) > 0
          THEN invoiced_total / (billable_hours + ${event.isBillable ? event.hours : 0})
        END,
        burn_rate = CASE
          WHEN budget_hours > 0
          THEN (actual_hours + ${event.hours}) / budget_hours
        END,
        last_event_id = ${event.eventId},
        last_updated_at = now()
      WHERE project_id = ${event.projectId}
    `;
  }
}
```

---

## Pros

- **Complete audit trail by design.** Every change to every entity is recorded as an immutable event. This is invaluable for financial systems where regulators, auditors, or agency owners need to understand exactly how a margin figure was computed and what changed over time. ASC 606 / IFRS 15 compliance auditing becomes trivial.

- **Reconstruct state at any point in time.** Need to know what the project margin looked like on the 15th of last month? Replay events up to that timestamp. This enables powerful "what was" analysis that is difficult or impossible with mutable state stores.

- **Independent read models optimized per use case.** The profitability dashboard, the utilization heatmap, the margin forecast, and the client value report each get their own projection, optimized for its specific query pattern. No compromise between write correctness and read performance.

- **Real-time projections without materialized view refresh.** Projections update immediately as events are processed, providing truly real-time dashboard data rather than periodically refreshed snapshots.

- **Natural fit for margin alerts and burn-rate warnings.** Domain events like `MarginThresholdBreached` emerge naturally from the command processing, triggering real-time notifications without polling or batch checks.

- **Supports temporal rate changes correctly.** Because cost and bill rates are captured at event time (snapshotted into the event payload), retroactive rate changes do not corrupt historical calculations. If rates change, new events reflect new rates while old events preserve the rate in effect when they occurred.

- **Enables event-driven integrations.** External systems (accounting, CRM, project management) can subscribe to event streams rather than polling APIs. An `InvoiceIssued` event can trigger a QuickBooks sync immediately.

---

## Cons

- **Significantly higher implementation complexity.** Event sourcing with CQRS requires building and maintaining event stores, event handlers, projection rebuilders, snapshot mechanisms, and idempotency guarantees. The development team must be comfortable with eventual consistency and asynchronous patterns.

- **Eventual consistency between write and read sides.** After a time entry is logged, the profitability dashboard may take milliseconds to seconds to update. Users accustomed to immediate consistency may find this confusing or frustrating, particularly during rapid data entry.

- **Projection rebuild time grows with event volume.** If a projection's schema changes or becomes corrupted, it must be rebuilt by replaying all relevant events. For a mature agency with millions of time entries, this could take significant time. Snapshots mitigate but do not eliminate this issue.

- **Event schema evolution is challenging.** Once events are written, they are immutable. If the `TimeEntryLogged` event schema needs to change (e.g., adding a new field), the system must handle both old and new event versions -- a process called "upcasting" that adds permanent complexity.

- **Harder to query ad hoc.** The event store itself is not designed for arbitrary analytical queries. All reporting must go through projections, which must be designed and built in advance. Adding a new report means building a new projection and potentially replaying events to populate it.

- **Overkill for MVP.** The complexity overhead of event sourcing is justified when auditability, temporal queries, and event-driven workflows are critical. For an early-stage product focused on validating market fit, this architecture may slow time-to-market.

- **Team expertise requirement.** Event sourcing is a less common architectural pattern. Hiring developers with production event-sourcing experience is harder than finding developers comfortable with traditional CRUD + relational patterns.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Event Store | PostgreSQL (event_store table) or EventStoreDB for dedicated event storage |
| Projection Database | PostgreSQL for relational projections; Redis for real-time counters |
| Message Bus | NATS JetStream, Apache Kafka, or PostgreSQL LISTEN/NOTIFY for smaller scale |
| Application Framework | Node.js/TypeScript with custom CQRS framework, or Axon Framework (JVM) |
| Serialization | JSON (JSONB in PostgreSQL) for event payloads; Avro or Protobuf for high-throughput |
| Multi-tenancy | tenant_id in event metadata; partition event streams by tenant |
| Snapshot Strategy | Snapshot every 100-500 events per aggregate; store in aggregate_snapshot table |
| Monitoring | Track projection lag (time between event creation and projection update) as key metric |

---

## Migration and Scaling Considerations

- **Start simple, evolve to event sourcing.** Consider beginning with a traditional relational model (Suggestion 1) for MVP, then migrating to event sourcing by treating the existing database as the initial state and emitting events for all new changes. The relational tables can be retained as projections.

- **Event store partitioning.** Partition the event_store table by tenant_id to maintain query performance as event volume grows. Each tenant's event stream can be processed independently.

- **Projection scaling.** Individual projections can be scaled independently. The profitability dashboard projection (high read, low write) can run on a read replica, while the utilization projection (moderate read, moderate write) runs on the primary.

- **Event archival.** Events older than the snapshot version can be archived to cold storage (S3 + Parquet) for compliance retention while keeping the active event store performant.

- **Migration from existing tools.** When importing historical data from Harvest, Toggl, or other tools, generate synthetic events (TimeEntryLogged, ExpenseSubmitted) from the imported records. This ensures the event store is the complete source of truth from day one.

- **Event versioning strategy.** Adopt explicit event versioning from the start (e.g., `TimeEntryLogged_v1`, `TimeEntryLogged_v2`). Implement upcasters that transform old event versions to the current version during replay.

- **Idempotency.** All event handlers must be idempotent (safe to process the same event multiple times). Use the event_id as a deduplication key in projection tables.

---

## Sources

- [Event Sourcing Pattern -- Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)
- [CQRS Pattern -- Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)
- [Event Sourcing and CQRS with Databases](https://dasroot.net/posts/2026/04/event-sourcing-cqrs-databases-eventstoredb-axon-polecat/)
- [Understanding Event Sourcing and CQRS Pattern -- Mia-Platform](https://mia-platform.eu/blog/understanding-event-sourcing-and-cqrs-pattern/)
- [CQRS and Event Sourcing -- DEV Community](https://dev.to/abirk/cqrs-pattern-and-event-sourcing-system-design-leb)
- [Difference Between CQRS and Event Sourcing -- GeeksforGeeks](https://www.geeksforgeeks.org/system-design/difference-between-cqrs-and-event-sourcing/)
