# Troubleshooting

## GF process returns exit code 1

An `error: ""` field in an older JSON report does not mean the grammar compiled: it may only indicate that **GF launched successfully**. Inspect the stored `gf-stdout.log` and `gf-stderr.log` under the `diagnostics_dir` in the build report. For a read-only inspection:

```powershell
& 'C:\mycode\Grammatical-Framework\ars-magna-defluens\Diagnostiquer_Echec_GF_v0111.bat'
```

A previous v0.11 Windows failure had five French concrete errors: `CommonRomance.Mood => Str` was supplied where `Str` was expected. This was repaired in v0.11.2 with `mkUtt (mkS ...)` before `.s`. The `ParadigmsFre.mkAdv` qualification resolved naming ambiguity. **The same candidate PGF compiled successfully in the November 5 rerun.**

## GF compiler or RGL is missing

Check these default locations:

```text
C:\mycode\Grammatical-Framework\gf-3.12-windows\gf.exe
C:\mycode\Grammatical-Framework\gf-rgl\src\api\SyntaxFre.gf
C:\mycode\Grammatical-Framework\GF_Wordbench\tools\build_semantik_profile3_candidate.py
```

Adjust paths if your installation differs. A missing compiler, missing RGL source and a *compiler-reported type error* are distinct problems.

## `BLOCKED_PGF` during preview

The candidate file may be absent or invalid, or the `pipeline.lock.json` and PGF hashes do not match. Rebuild through WordBench, then retry `--real`. Never substitute static text for a real result.

## `SA-RUN-001` or missing production runtime

A successfully compiled **candidate** is not a published SemantiK RuntimeSet. The production `render` command may correctly reject an unavailable runtime. Use candidate preview for development; runtime deployment is a separate release gate.

## `STRUCTURAL_PASS_ONLY` but no sentences

That is expected. The browser's C3 control runs only semantic checks; it does **not** launch real GF. Use the Windows CLI with `--compile-and-real` or `--real` to realize candidates.

## Where is the review spreadsheet?

Look under `%USERPROFILE%\Downloads\Ars_Magna_Defluens\core_qualification\` for the matching `.review.tsv`. See [[Evidence and Review]].
