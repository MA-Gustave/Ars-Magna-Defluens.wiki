<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Orchestration locale de communication multilingue structurée avec SemantiK et WordBench; pas un lexique ni un moteur de compréhension. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires.
<!-- koa-sentient-linguistic-20261221:end -->

# diK Lexical Integration

The v0.9 **Lexical Handoff** workflow moves *knowledge and evidence* between **diK**, **GF WordBench** and **SemantiK Architect**, while keeping their ownership boundaries.

## Prerequisites

Install diK under `C:\mycode\diK` or configure its exact `src\dik` root. Prepare immutable L/S/F observations via diK's existing `lexemes-import` tooling. Choose an explicit locale such as `fr` or `en`.

## Workflow

1. In **Semantic Studio → F / Lexical Handoff** (French: *Transfert lexical diK*), select a diK observation directory. Defluens invokes the public `diK world gf-handoff` and `diK world semantik-knowledge` commands.
2. Copy the generated mapping review template into an **independent JSON file**. Have a human review GF function/category, semantic owner, provenance and licensing. An empty review file creates **zero** bindings.
3. Select the reviewed mapping file and ask WordBench to build the lexical candidate. Existing candidates must not be overwritten.
4. Inspect the candidate through SemantiK's public integrity command. Passing inspection does not certify its grammar and does not publish a runtime.

Default output: `%USERPROFILE%\Downloads\Ars_Magna_Defluens\lexical_integration\`.

Defluens does **not** curate diK senses, infer arbitrary meaning-to-GF mappings, implement SemantiK planning, compile independently of WordBench or promote RuntimeSets. See [[Architecture]] and [[Release Gates]].
