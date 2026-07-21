# Architecture Decision Records

Architectural decisions are documented as ADRs under `docs/adr`.

When adding or modifying an ADR:

1. Create or update the ADR.
2. Regenerate the ADR index:

```bash
adr generate toc \
  -i docs/adr/intro.md \
  -o docs/adr/outro.md \
  > docs/adr/README.md
```

3. Commit both the ADR and the updated `docs/adr/README.md`.