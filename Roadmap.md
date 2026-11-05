# Roadmap

## Achieved

The implemented local console delegates to WordBench and SemantiK Architect; the controlled semantic studio supports six families in French and English; the qualifier checks 28 authorized requests, eight expected rejections and 14 parity pairs. On **November 5, 2026**, the two candidate PGFs compiled with GF 3.12 on Windows and **28/28 real-GF candidate realizations passed automated checks**.

## Next — in priority order

1. **Complete bilingual linguistic review:** inspect original `.review.tsv` rows and record human decisions linked to PGF SHA-256 and deterministic result IDs.
2. **Resolve new semantic contracts:** model `condition-real`, `conditional-instruction` and `source-attribution` as typed SA operations/features. Implement the GF bridge, lexicon and conformance without text concatenation.
3. **Broaden controlled lexical resources:** import provenance-aware diK observations; review mappings; extend GF candidate expressions through WordBench.
4. **Increase language coverage:** use the 15 × 14 WordBench probe matrix as evidence input, **not** as proof that SemantiK supports 210 production cases.
5. **Separate runtime release:** only after full conformance and linguistic reviews, consider explicit SemantiK Runtime Orchestrator publication.

## Longer-term design (not delivered)

A hosted, GitOps, GitHub OAuth multi-tenant editor with GitHub Actions compilation and 300-language coordination remains a planned architecture. It has not been deployed in the v0.11.2 console.

See [[Release Gates]] and [[Architecture]].
