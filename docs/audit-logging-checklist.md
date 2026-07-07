# Audit Logging Checklist

**Context.** Regulated enterprise workflows must be able to answer "who did
what, to which record, and when." Audit logging is a first-class feature, not a
debugging afterthought.

## What to capture for every significant event

- **Actor** — the group/role and (where policy allows) the user identity.
- **Action** — a stable verb: `CASE_CREATED`, `APPROVAL_GRANTED`, etc.
- **Subject** — the record type and its business reference.
- **Timestamp** — in UTC, ISO-8601.
- **Before / after** — for edits, the changed fields (not the whole object).
- **Correlation ID** — to tie an action to the integrations it triggered.
- **Outcome** — success or failure, with a reason code on failure.

## Example audit event (fictional)

```json
{
  "eventId": "b2a1c0d9-8e7f-6a5b-4c3d-2e1f0a9b8c7d",
  "action": "APPROVAL_GRANTED",
  "actorGroup": "Approvers",
  "subjectType": "Case",
  "subjectReference": "CASE-2026-000123",
  "timestamp": "2026-07-08T10:20:05Z",
  "outcome": "success",
  "changes": [
    { "field": "status", "from": "PENDING_APPROVAL", "to": "APPROVED" }
  ],
  "correlationId": "9f1c2d3e-4b5a-6789-0abc-def012345678"
}
```

## Checklist

- [ ] Every state transition writes an audit event.
- [ ] Audit records are **append-only** — never updated or deleted by the app.
- [ ] Timestamps are UTC and consistent across services.
- [ ] Actions use a controlled vocabulary, not free text.
- [ ] Sensitive values are masked or referenced, never stored in the clear.
- [ ] Audit data is queryable for the required retention period.
- [ ] Auditor roles can read audit events without any write capability.
- [ ] Failed actions are audited too, with a reason.

## Trade-offs

- Full before/after snapshots are expensive; log changed fields only.
- Append-only storage grows without bound — pair it with a retention policy.

## Anti-patterns

- Relying on process history alone as your audit trail.
- Logging PII or secrets "just in case."
- Allowing the application service account to edit audit rows.
