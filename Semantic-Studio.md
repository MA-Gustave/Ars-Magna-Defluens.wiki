# Semantic Studio

Semantic Studio is the Defluens front end to **SemantiK Architect's public CLI**. It accepts structured requests and preserves semantic failure states; it is **not** a free-text semantic parser.

## Workspaces

- **A / Five-case candidate:** historical `konstellation-explorer-3` profile; preview through WordBench-built GF candidates.
- **B / Typed attributes:** a French `clause.copular_attribute` profile with 3 subjects × 4 qualities × 2 polarities × 3 tenses = **72 controlled combinations**.
- **C / Composed communications:** six operation families, French and English, up to eight ordered statements; see [[Composed Communications]].
- **C2 / FR/EN acceptance:** original 36-case structural conformance harness.
- **C3 / Bilingual qualification:** 36 structural vectors and 14 FR/EN parity pairs; its browser button executes **no real GF**.
- **F / diK lexical handoff:** prepare reviewed, provenance-aware lexical candidates; see [[Lexical Integration]].

## Request integrity

A `CommunicationRequest` contains a typed semantic graph, separate obligations, profile and language identity, polarity/tense where supported, and a deterministic identifier. SA is responsible for constructing it and refusing unknown identifiers. Defluens must not concatenate user phrases and pass them off as GF realization.

## Candidate vs production

`preview-candidate` and `preview-candidate-batch` exercise development PGFs with locks and source hashes; `render` requires a separately admitted RuntimeSet. The browser cannot promote candidates. A missing PGF must report `BLOCKED_PGF` or an equivalent error.

Continue to [[GF Candidates]] and [[Bilingual Qualification]].
