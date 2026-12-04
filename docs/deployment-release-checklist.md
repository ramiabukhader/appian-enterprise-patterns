# Deployment & Release Checklist

**Context.** Low-code speed is wasted if releases are ad hoc and irreproducible.
This checklist keeps promotions across environments predictable and auditable.

## Environment model

```mermaid
flowchart LR
    DEV[Development] -->|Package| TEST[Test / QA]
    TEST -->|Verified package| STAGE[Staging / UAT]
    STAGE -->|Approved package| PROD[Production]
    PROD -.->|Rollback: redeploy previous approved package| PROD
```

Promote the **same package** through each stage. Never rebuild per environment.

## Pre-deployment

- [ ] Change is tracked to a ticket / work item.
- [ ] Package contents reviewed — no stray or unrelated objects.
- [ ] Environment-specific values live in configuration, not in the package.
- [ ] Database changes are scripted, versioned, and reversible.
- [ ] Security groups and object permissions verified for the target.
- [ ] Backout / rollback plan written and understood.

## Deployment

- [ ] Deploy during an agreed window with stakeholders informed.
- [ ] Apply database migrations before importing dependent objects.
- [ ] Import the reviewed package; capture the import log.
- [ ] Update configuration constants for the target environment.

## Post-deployment

- [ ] Smoke-test the critical path end to end.
- [ ] Verify integrations point at the correct (target) endpoints.
- [ ] Confirm scheduled jobs and listeners are active.
- [ ] Record the release: version, package, approver, timestamp.
- [ ] Monitor error rates for an agreed soak period.

## Rollback triggers

- Critical path broken and not fixable within the window.
- Data integrity risk detected.
- Integration failures exceeding an agreed threshold.

## Trade-offs

- Strict release discipline slows emergency fixes — keep a documented, still
  auditable, expedited path for genuine incidents.
- Reproducible packages require configuration to be externalised up front.
