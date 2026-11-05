# Contributing and Engineering Rules

Defluens is part of a multi-repository ecosystem. Follow the owning subsystem when proposing a change.

## Where a change belongs

| Change | Correct owner |
|---|---|
| Local orchestration, UI and evidence presentation | Ars Magna Defluens |
| Canonical semantic model, planning or SA↔GF operation bridge | SemantiK Architect |
| Actual GF compilation, candidate locks, diagnostics, regression scenarios | GF WordBench |
| RGL grammar/morphology implementation | GF/RGL and its engineering contracts |
| Lexical identities, meanings, provenance and source reconciliation | diK |
| Document layout/composition and publishing | Spek |
| Runtime activation/promotion | SemantiK Runtime Orchestrator |

## Before submitting changes

- Preserve `CommunicationRequest` and `CommunicationResult` contracts and semantic obligations.
- Prefer a typed semantic construct over string concatenation or free-form GF code injection.
- Reproduce the issue with the exact compiler command, profile, source SHA and stderr/stdout logs.
- Add or update tests at the owning boundary and retain previous evidence artifacts.
- State whether a check used real GF, a fake compiler, a structural-only test, or human review.
- Do not change source-lock or runtime release claims without explicit provenance.
- Preserve legacy compatibility identifiers where existing schemas require them.

## Documentation updates

Keep the [README](https://github.com/MA-Gustave/Ars-Magna-Defluens#readme), [docs index](https://github.com/MA-Gustave/Ars-Magna-Defluens/blob/main/docs/INDEX.md) and wiki aligned. Historical notes should be dated rather than rewritten to claim tests they did not perform.
