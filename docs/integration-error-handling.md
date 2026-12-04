# Integration Error Handling

**Context.** Enterprise workflows call external systems: REST services, RPA
bots, messaging, and databases. Networks are unreliable and downstream systems
fail. The pattern below makes those failures visible, safe, and recoverable.

## Principles

1. **Never trust a call succeeded — check it.** Inspect status, not just the
   absence of an exception.
2. **Fail loud, not silent.** A swallowed error becomes a data-integrity bug
   weeks later.
3. **Idempotency keys for anything that changes state.** Retries must not create
   duplicates.
4. **Separate transient from permanent failures.** Retry the former; escalate
   the latter.
5. **Preserve context for support.** Capture correlation IDs, timestamps, and a
   safe subset of the request.

## A resilient call flow

```mermaid
flowchart TD
    Start([Invoke integration]) --> Call[Call external system]
    Call --> OK{HTTP 2xx?}
    OK -- Yes --> Validate{Payload shape valid?}
    Validate -- Yes --> Done([Persist result])
    Validate -- No --> Escalate
    OK -- No --> Class{Transient?}
    Class -- Yes --> Retry{Retries left?}
    Retry -- Yes --> Wait[Backoff + jitter] --> Call
    Retry -- No --> Escalate[Raise to exception queue]
    Class -- No --> Escalate
    Escalate --> Alert[Log + notify owner group]
```

## Structured error contract

Adopt a single error shape across every integration so callers handle failures
uniformly:

```json
{
  "success": false,
  "error": {
    "code": "UPSTREAM_TIMEOUT",
    "category": "transient",
    "message": "Downstream system did not respond in time.",
    "correlationId": "9f1c2d3e-4b5a-6789-0abc-def012345678",
    "retryable": true,
    "timestamp": "2026-07-08T10:15:30Z"
  }
}
```

## Retry policy defaults

| Failure category | Example                     | Action                    |
|------------------|-----------------------------|---------------------------|
| Transient        | Timeout, 429, 503           | Retry with backoff (max 3)|
| Client           | 400, 422 validation         | Do not retry; fix input   |
| Auth             | 401, 403                    | Do not retry; alert admin |
| Permanent        | 404 for a required resource | Escalate to exception queue|

## Checklist

- [ ] Every integration returns a structured, uniform error object.
- [ ] Retries use exponential backoff **with jitter**.
- [ ] State-changing calls carry an idempotency key.
- [ ] Failures land in an exception queue a human can action.
- [ ] Correlation IDs flow end to end for traceability.
- [ ] No secrets or full PII are written to logs.

## Trade-offs

- Retries add latency and load; cap them and prefer async where possible.
- An exception queue needs an owner. Without one it silently fills up.
