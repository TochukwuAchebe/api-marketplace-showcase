# API Lifecycle Governance Guide

Status: reference guide

## Lifecycle States

```mermaid
flowchart LR
  Proposed --> Designed --> Reviewed --> Sandbox --> Beta --> GA --> Deprecated --> Retired
```

| State | Required evidence |
| --- | --- |
| Proposed | Use case, owner, target consumers, success metric |
| Designed | OpenAPI draft, auth model, errors, example payloads |
| Reviewed | Product, engineering, security, and DX review |
| Sandbox | Test credentials, quickstart, mock data |
| Beta | Early partners, support loop, known limitations |
| GA | Monitoring, support, changelog, SLO expectations |
| Deprecated | Migration guide and date |
| Retired | Removal after adoption falls below threshold |

## Governance Checklist

- API owner assigned
- OpenAPI contract exists
- Auth scopes documented
- Error model documented
- Idempotency documented for writes
- Versioning and deprecation policy documented
- Sandbox examples work
- Metrics are instrumented
- Support path exists
