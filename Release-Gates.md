# Release Gates and Status Semantics

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Defluens coordinates structured CommunicationRequest flows with SemantiK Architect and GF WordBench; it is not a semantic parser or a second dictionary. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


**Never equate a passing candidate test with a released language runtime.**

| Status | What it establishes |
|---|---|
| `STRUCTURAL_PASS_ONLY` | Canonical request and semantic obligation checks; **zero GF execution** |
| `PGF_BUILT_CANDIDATE_ONLY` | A WordBench-built, GF-compiled candidate with provenance hashes |
| `REAL_GF_CANDIDATE_PASS` | Real candidate GF execution and automated invariants passed |
| Human-reviewed language evidence | Case-specific assessment of grammar, meaning and style, external to the automated qualifier |
| `RELEASED` RuntimeSet | Admission by the separate SemantiK Runtime Orchestrator policy |

## Non-negotiable boundaries

1. GF/RGL generates language; Defluens does not hardcode output sentences.
2. SemantiK Architect owns semantic planning and obligation coverage.
3. WordBench owns candidate compilation, source lock and diagnostic provenance.
4. diK lexical knowledge requires separately reviewed GF mappings.
5. A missing PGF or unsupported contract must fail closed rather than generate a plausible-looking sentence.
6. Only explicit conformance and release policy may publish and activate a RuntimeSet.

## Current state

The November 5, 2026 Windows run produced `REAL_GF_CANDIDATE_PASS` with **zero completed human linguistic reviews**. Both candidate build reports and the qualification report indicated **no release**, **no activation**, and **no linguistic certification**.

Read [[Windows GF Validation]], [[Evidence and Review]], and [[Roadmap]].
