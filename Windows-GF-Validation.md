# Windows GF 3.12 Validation — November 5, 2026

This page summarizes the **user-provided PowerShell transcript**. Compiled binaries, full logs and the detailed TSV were not attached to this documentation update; it is a record of observed command output, not an independently reproduced build.

## Successful candidate builds

| Candidate | GF exit | PGF bytes | PGF SHA-256 |
|---|---:|---:|---|
| `defluens-core-fr-1` (`DefluensCoreFre`) | `0` | 509,913 | `b473eb8e7982fbd708626b9e73677682d12e3b5f6c9ca0abf3e1b2fa1e024a6d` |
| `defluens-core-en-1` (`DefluensCoreEng`) | `0` | 31,478 | `c75a793c29d0835e3ac78c82aede9155388d426d1fd59666e8ccf3bdb35380b3` |

Both WordBench reports returned `PGF_BUILT_CANDIDATE_ONLY` with `pgf_compiled=true`, `released=false`, `activated=false` and `linguistically_certified=false`.

## Qualification result

```json
{
  "status": "REAL_GF_CANDIDATE_PASS",
  "totals": {
    "authorized": 28,
    "expected_rejections": 8,
    "parity_pairs": 14,
    "structurally_validated": 28,
    "gf_candidates_verified": 28,
    "blocked_pgf": 0,
    "failed": 0,
    "human_reviews_completed": 0
  },
  "released": false,
  "linguistically_certified": false
}
```

## History

The earlier French compilation failed with a `CommonRomance.Mood => Str` type error. A diagnostics improvement (v0.11.1) exposed its logs, and the French concrete correction (v0.11.2) applied `mkUtt` before `.s`. The rerun on November 5 compiled **both** candidates and passed automated qualification.

## Next gate

Review all 28 candidate sentences in the original `.review.tsv`. Technical pass does not establish idiomaticity, tense fidelity, grammatical agreement, native-speaker acceptance or released-runtime status.

The full [validation and hash record is maintained in the repository docs](https://github.com/MA-Gustave/Ars-Magna-Defluens/blob/main/docs/WINDOWS_GF_VALIDATION_2026_11_05.md). Continue with [[Evidence and Review]] and [[Release Gates]].
