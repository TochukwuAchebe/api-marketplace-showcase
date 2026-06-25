# Example SDK Generation Workflow

Status: reference workflow

## Workflow

```mermaid
flowchart LR
  OpenAPI["OpenAPI spec"] --> Lint["Spec lint"]
  Lint --> Contract["Contract tests"]
  Contract --> Generate["Generate SDK"]
  Generate --> Examples["Generate examples"]
  Examples --> Docs["Publish docs"]
  Docs --> Release["Tag SDK release"]
```

## Steps

1. Author or update OpenAPI.
2. Run OpenAPI linting.
3. Run backward compatibility check.
4. Generate SDKs for target languages.
5. Generate example snippets.
6. Publish docs preview.
7. Tag SDK release after review.

## Quality Bar

- Generated SDKs must include auth helpers.
- Error handling should map API error codes.
- Examples should cover happy path, auth failure, validation failure, and webhook subscription.
