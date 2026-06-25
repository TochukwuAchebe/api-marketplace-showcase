# Developer Experience Strategy

Status: reference strategy

## Developer Jobs To Be Done

- Discover the right API.
- Understand business use cases.
- Get sandbox access quickly.
- Make the first successful call.
- Debug errors without support.
- Move to production with confidence.
- Monitor usage and reliability.

## Experience Principles

- Start with use cases, not endpoint lists.
- Put quickstarts before exhaustive reference docs.
- Make credentials self-service in sandbox.
- Make production access governed but transparent.
- Provide actionable error messages.
- Treat changelog and deprecation notices as product surfaces.

## Developer Funnel

```mermaid
flowchart LR
  Visit["Visit portal"] --> Explore["Explore API"]
  Explore --> Signup["Create account"]
  Signup --> App["Create app"]
  App --> Sandbox["First sandbox call"]
  Sandbox --> Production["Production access"]
  Production --> Active["Active integration"]
```
