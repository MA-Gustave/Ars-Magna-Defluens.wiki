<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Orchestration locale de communication multilingue structurée avec SemantiK et WordBench; pas un lexique ni un moteur de compréhension. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires.
<!-- koa-sentient-linguistic-20261221:end -->

# FR/EN Bilingual Qualification

The v0.11 qualification verifies that controlled semantic requests and **real GF candidate outputs** retain exact structural obligations, identities and provenance.

## What the qualifier checks

| Checks | Count | Meaning |
|---|---:|---|
| Authorized candidate requests | 28 | 24 simple cases plus four multi-statement compositions |
| Expected semantic rejections | 8 | Unknown or unsupported combinations fail closed |
| FR/EN semantic parity pairs | 14 | Language-independent graphs/obligations and constraints agree |
| Real GF candidate output checks | 28 | Two batches of 14 via SemantiK's real candidate adapter |

The actual SemantiK public command is `preview-candidate-batch`. Each case preserves its own refusal or output. Lock hashes, language and profile identity, ordered blocks, obligation coverage and deterministic output identifiers are checked.

## Run on Windows

```powershell
# Structural-only: no GF execution
& 'C:\mycode\Grammatical-Framework\ars-magna-defluens\Qualifier_Candidats_FR_EN_v011.bat'

# Compile candidates through WordBench and qualify with real GF
& 'C:\mycode\Grammatical-Framework\ars-magna-defluens\Qualifier_Candidats_FR_EN_v011.bat' --compile-and-real

# Reuse existing compiled candidates
& 'C:\mycode\Grammatical-Framework\ars-magna-defluens\Qualifier_Candidats_FR_EN_v011.bat' --real
```

The C3 web button is deliberately **structural-only**.

## Verdicts

- `STRUCTURAL_PASS_ONLY` — canonical checks passed without GF.
- `BLOCKED_PGF` — candidate PGF absent or invalid; no fabricated text.
- `FAILED` — an unexpected rejection or broken output/lock/obligation invariant.
- `REAL_GF_CANDIDATE_PASS` — automated candidate GF execution succeeded; **linguistic review still pending**.

**Latest observed Windows outcome:** `REAL_GF_CANDIDATE_PASS`, 28/28 GF results verified, 0 failures, 0 blocked PGFs. See [[Windows GF Validation]] and [[Evidence and Review]].
