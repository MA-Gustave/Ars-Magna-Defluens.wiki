<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Orchestration locale de communication multilingue structurée avec SemantiK et WordBench; pas un lexique ni un moteur de compréhension. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires.
<!-- koa-sentient-linguistic-20261221:end -->

# Architecture and Ownership

The architecture is intentionally modular; **Defluens orchestrates but does not replace its dependencies**.

```text
[Defluens local UI]
     |        |        |
     |        |        +-- diK lexical candidate handoff
     |        +----------- GF WordBench builds/tests ---> GF 3.12 + RGL
     +-------------------- SemantiK Architect public CLI
                                   |
                           canonical semantics
                                   |
                        planning + lexical binding
                                   |
                        versioned SA↔GF bridge
                                   |
                         candidate PGF realizer
                                   |
                       checked CommunicationResult
```

## Responsibility matrix

| Product | Authority |
|---|---|
| Ars Magna Defluens | Local orchestration, structured editing, evidence views, exports |
| SemantiK Architect | Meaning, communication planning, obligations, candidate rendering |
| GF WordBench | Actual candidate build/execution evidence, compiler diagnostics and hashes |
| GF and RGL | Grammatical categories, language realization and morphology |
| diK | Lexical observations and provenance |
| GF RGL AI Compendium | Engineering rules, language design and contract guidance |
| GF Observatory | Read-only cross-language aggregate evidence |
| Spek | Document composition and publishing |
| SemantiK Runtime Orchestrator | Release, activation and runtime lifecycle |

## Canonical request flow

The UI sends controlled selections to the **public SA CLI**, yielding a typed `CommunicationRequest`; SA plans obligations and resolves lexical entries, then maps via its versioned GF bridge. WordBench owns PGF compilation and `pipeline.lock.json` verification. Candidate results retain provenance, ordering and required obligations.

## Security and failure invariants

The current local server binds to `127.0.0.1`, uses a session token and delegates through a fixed subprocess argument vector. Unsupported semantic operations and unavailable PGFs return explicit errors. There is no untyped text-to-GF fallback, direct RGL mutation, automatic certification or implicit RuntimeSet activation.

## What is only proposed

Multi-tenant web editing, GitHub OAuth, GitHub Actions compilation, 300-language coordination and a zero-custom-server GitOps setup remain **design targets**. They should not be described as features running in the v0.11.2 local console.

See [[Roadmap]] and the repository's [architecture document](https://github.com/MA-Gustave/Ars-Magna-Defluens/blob/main/docs/ARCHITECTURE.md).
