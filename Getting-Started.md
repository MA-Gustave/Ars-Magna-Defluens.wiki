# Getting Started

This guide runs the **implemented local Windows console**, not the proposed hosted GitOps editor.

## Prerequisites

Install Python 3, GF 3.12 for Windows, the GF Resource Grammar Library and the adjacent Defluens / GF WordBench / SemantiK Architect source trees. Default expected layout:

```text
C:\mycode\Grammatical-Framework\ars-magna-defluens
C:\mycode\Grammatical-Framework\GF_Wordbench
C:\mycode\Grammatical-Framework\gf-rgl
C:\mycode\Grammatical-Framework\gf-3.12-windows\gf.exe
C:\mycode\SemantiK_Architect\SemantiK_Architect
```

Back up your local changes before applying updates. If a local checkout is laid out differently, adjust the path settings and WordBench launcher configuration instead of silently replacing source trees.

## Open Defluens

```powershell
& 'C:\mycode\Grammatical-Framework\ars-magna-defluens\Lancer_Ars_Magna_Defluens.bat'
```

Keep the batch terminal open. The local web console uses `127.0.0.1` and a per-session token. Its menus may display French labels (*Atelier sémantique*) even though these docs are English.

## Choose your workflow

1. **Candidate authoring:** open **Semantic Studio → C / Composed Communications**; select semantic families/values; generate a canonical `CommunicationRequest` with SA; compile via WordBench; preview with SA/GF.
2. **Structural qualification:** open **C3 / Bilingual Qualification**, or run the qualifier without flags. This does **not** execute GF.
3. **Real-GF qualification:** use the PowerShell command below to build both candidates then check all 28 requests.

```powershell
& 'C:\mycode\Grammatical-Framework\ars-magna-defluens\Qualifier_Candidats_FR_EN_v011.bat' --compile-and-real
```

Already built the PGFs? Use `--real` instead. See [[Bilingual Qualification]] for verdict meanings and [[GF Candidates]] for build ownership.

## Inspect output

The qualification produces immutable JSON and `.review.tsv` artifacts in:

```text
%USERPROFILE%\Downloads\Ars_Magna_Defluens\core_qualification\
```

Successful technical verification does **not** imply a reviewed language output. Continue with [[Evidence and Review]] and [[Release Gates]].

For a failure, visit [[Troubleshooting]].
