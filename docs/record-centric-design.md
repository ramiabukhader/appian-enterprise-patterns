# Record-Centric Design

**Context.** Modern Appian applications are built around Record Types as the
single source of truth for a business entity (a case, a customer, a payment).
Interfaces, reports, and process models all read from the same record instead of
querying data sources ad hoc.

**Problem.** Teams often start with process models and bolt data on later. The
result is duplicated queries, inconsistent field naming, and business logic
smeared across many objects.

## Principles

1. **Model the entity first.** Identify the business object and its lifecycle
   *before* drawing the first process. The record is the noun; the process is
   the verb.
2. **One record type per business entity.** Do not split an entity across
   several record types for convenience. Use related records for genuine
   one-to-many relationships.
3. **Expose data through the record, not raw queries.** UI components and
   reports should read record data so security and filters apply consistently.
4. **Keep a stable identifier.** Every entity needs an immutable business key
   separate from the surrogate primary key.
5. **Model status as data, not as process location.** A `status` field that a
   report can filter on beats "wherever the token happens to be."

## A generic case entity

```mermaid
erDiagram
    CASE ||--o{ TASK : contains
    CASE ||--o{ APPROVAL : requires
    CASE ||--o{ AUDIT_EVENT : records
    CASE {
        string case_reference "immutable business key"
        string status
        string priority
        datetime created_at
        datetime updated_at
        string owner_group
        datetime sla_due_at
    }
    TASK {
        string task_reference
        string assignee_group
        string state
    }
    APPROVAL {
        string decision
        string decided_by "individual approver, for segregation of duties"
        string decided_by_group
        datetime decided_at
    }
```

## Fields worth standardising

| Field            | Type      | Why it matters                              |
|------------------|-----------|---------------------------------------------|
| `*_reference`    | text      | Human-readable, stable business key         |
| `status`         | text/enum | Drives reporting and access filters         |
| `created_at`     | datetime  | Baseline for SLA and audit                  |
| `updated_at`     | datetime  | Optimistic concurrency and change tracking  |
| `owner_group`    | text      | Feeds RBAC decisions (see permissions doc)  |

## Trade-offs

- Front-loading data modelling feels slower on day one and pays back every
  sprint after.
- A rich record model can tempt teams to over-normalise. Prefer the smallest
  model that answers the reporting and security questions you actually have.

## Anti-patterns

- Driving UI directly from integration calls instead of a persisted record.
- Encoding status only as the current node in a process model.
- Reusing one "generic" record type for unrelated entities.
