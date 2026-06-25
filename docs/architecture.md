# Developer Portal Architecture

Status: reference architecture

## System Context

```mermaid
flowchart TB
  Public["Public developers"] --> PublicPortal["Public portal"]
  PublicPortal --> Catalogue["API catalogue"]
  PublicPortal --> Docs["Docs CMS / OpenAPI"]
  Developer["Authenticated developer"] --> Console["Developer console"]
  Console --> Identity["Identity and workspace"]
  Console --> Apps["Apps"]
  Console --> Credentials["Credentials"]
  Console --> Usage["Usage analytics"]
  Console --> Support["Support workflow"]
  Credentials --> Gateway["API gateway"]
  Gateway --> APIs["API products"]
  APIs --> Webhooks["Webhook delivery"]
```

## Core Components

- API catalogue
- Documentation and OpenAPI publishing
- Developer workspaces
- App registration
- Credential management
- Sandbox environment
- API gateway
- Usage analytics
- Support and escalation
- Governance workflow

## Key Design Decisions

- Separate public discovery from authenticated credential workflows.
- Treat API documentation as product content with owners and lifecycle states.
- Require sandbox validation before production access.
- Track adoption metrics by app, API, partner, and lifecycle state.
