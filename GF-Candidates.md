<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Orchestration locale de communication multilingue structurée avec SemantiK et WordBench; pas un lexique ni un moteur de compréhension. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires.
<!-- koa-sentient-linguistic-20261221:end -->

# GF/RGL Candidate Compilation

**GF WordBench** owns every candidate build. Defluens only invokes its public builder; SemantiK Architect supplies the grammatical profile and performs candidate realization.

## Relevant sources

```text
SemantiK_Architect\profiles\defluens-core-1\
  DefluensCore.gf
  DefluensCoreFre.gf
  DefluensCoreEng.gf
  bridge.fr.json / bridge.en.json
  lexicon.fr.json / lexicon.en.json
  conformance.fr.suite.json / conformance.en.suite.json
```

The abstract grammar is shared; the French and English concrete grammars use the appropriate GF RGL modules. The compiled candidates are kept separately as `defluens-core-fr-1` and `defluens-core-en-1` with `pipeline.lock.json` and hashes.

## Build and qualify

```powershell
& 'C:\mycode\Grammatical-Framework\ars-magna-defluens\Qualifier_Candidats_FR_EN_v011.bat' --compile-and-real
```

This first delegates the **two builds** to `Compiler_Candidats_FR_EN_GF312.bat`, and then runs the SemantiK candidate qualifier. To compile only, use:

```powershell
& 'C:\mycode\Grammatical-Framework\ars-magna-defluens\Compiler_Candidats_FR_EN_GF312.bat'
```

## Known compiler fix

An initial Windows French build failed because the French RGL `S.s` was `CommonRomance.Mood => Str`, while output required `Str`. v0.11.2 wrapped each `mkS ...` in `mkUtt` before `.s` for five French realizers and qualified ambiguous adverbs with `ParadigmsFre.mkAdv`.

**November 5, 2026:** both candidates subsequently compiled successfully (`exit_code=0`). See [[Windows GF Validation]].

## Do not assume release

A `PGF_BUILT_CANDIDATE_ONLY` report and binary hash only establish the compiled candidate identity. Human review, capability conformance and RuntimeSet promotion are separate gates. See [[Release Gates]].
