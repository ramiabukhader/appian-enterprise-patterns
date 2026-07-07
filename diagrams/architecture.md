# Architecture Diagrams

Generic, fictional diagrams that illustrate the patterns in this repository.
Render them in any Mermaid-aware Markdown viewer (including GitHub).

## Layered application view

```mermaid
flowchart TB
    subgraph Presentation
        SITE[Sites & Interfaces]
    end
    subgraph Orchestration
        PM[Process Models]
        RULES[Expression Rules]
    end
    subgraph Data
        REC[(Record Types)]
        DB[(Business Database)]
    end
    subgraph Integration
        API[REST Integrations]
        RPA[RPA / Automation]
    end
    subgraph Cross-cutting
        RBAC[[RBAC]]
        AUD[[Audit Log]]
    end

    SITE --> PM
    PM --> RULES
    PM --> REC
    REC --> DB
    PM --> API
    PM --> RPA
    RBAC -.governs.-> SITE
    RBAC -.governs.-> REC
    PM --> AUD
    REC --> AUD
```

## Case lifecycle state machine

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted: submit
    Submitted --> InReview: assign
    InReview --> PendingApproval: complete review
    PendingApproval --> Approved: approve
    PendingApproval --> Rejected: reject
    Approved --> Closed: finalise
    Rejected --> Draft: rework
    Closed --> [*]
```

## Integration sequence

```mermaid
sequenceDiagram
    participant P as Process Model
    participant I as Integration Layer
    participant X as External System
    participant A as Audit Log
    P->>I: Request (with correlation id)
    I->>X: REST call (idempotency key)
    alt Success
        X-->>I: 200 + payload
        I-->>P: Structured success
        P->>A: Log INTEGRATION_OK
    else Failure
        X-->>I: 5xx / timeout
        I-->>P: Structured error (retryable)
        P->>A: Log INTEGRATION_FAILED
    end
```
