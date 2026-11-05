# Evidence, Reports and Human Review

Defluens creates structured evidence that is **append-only by execution**, not automatic approval.

## Output directory

```text
%USERPROFILE%\Downloads\Ars_Magna_Defluens\core_qualification\
```

Reports are timestamped `defluens-v011-*.json` and `defluens-v011-*.review.tsv`. A candidate report records its semantic/PGF evidence and status; the matching TSV is for linguistic review. WordBench candidate directories and GF failure logs live separately under `semantik_candidates`.

## Fields to preserve

| TSV field | Purpose |
|---|---|
| `candidate_text` | Actual candidate realization, not a handwritten replacement |
| `pgf_sha256` | Binary provenance, used to tie a review to one candidate |
| `deterministic_result_id` | Stable identity of the verified output |
| `human_review` | Initially `PENDING`; must be evaluated by a human |
| `reviewer_notes` | Defect descriptions, quality observations, decisions |

Preserve case/language and semantic-request identity when reviewing. Do not edit out anomalous output to make the report appear passing.

## Suggested review checklist

1. Correct meaning and all required semantic obligations.
2. French/English polarity, tense and person/number/gender agreement.
3. Directive and verb morphology; case, articles and prepositions.
4. Natural word order, punctuation, orthography and lexical idiomaticity.
5. Multi-statement ordering and coverage; no omissions or additions.
6. Record reviewer, rationale and whether a source-code correction is required.

## Evidence maturity

- **Structural pass:** semantic constraints only.
- **Real GF technical pass:** source-hashed PGF and GF realization checks.
- **Human linguistic pass:** actual language review of each candidate.
- **Runtime release:** separate orchestrator-controlled promotion/activation.

The November 5 result met the **second** step, not the last two. See [[Release Gates]].
