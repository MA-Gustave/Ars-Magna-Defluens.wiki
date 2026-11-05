# Frequently Asked Questions

### Are French and English functional now?

Both **development candidate PGFs compiled** on Windows GF 3.12 on November 5, 2026. The automated qualifier verified **28/28 real-GF candidate outputs**, with no blocked PGFs or failures. That is a **technical pass**, not human linguistic approval or a production runtime.

### Is the system fully multilingual across 14 or 300 languages?

No. The integrated SemantiK candidate pipeline currently spans **six semantic families** in **French and English**. WordBench has a separate 15-intent × 14-language **development probe** portfolio. A 300-language system is a future architecture target.

### Does the browser button run GF?

Some studio candidate preview/build buttons call their configured process flows, but the **C3 bilingual qualification button intentionally runs structural checks only**. Use the Windows `--compile-and-real` CLI for the full 28-case real-GF qualification.

### Why are candidate reports marked non-released?

Compiling a PGF and passing technical invariants cannot replace source review, linguistic conformance, release policy or Runtime Orchestrator activation. See [[Release Gates]].

### Can I input arbitrary text or arbitrary GF expressions?

Not through the canonical candidate authoring interface. Inputs are controlled typed identities and attributes. Free-form semantics and additional operation families require explicit contracts.

### What if GF exits with code 1 but the JSON `error` field is empty?

This affected old v0.11 reports. The process may have launched correctly but the grammar failed. Use the v0.11.1 inspector to read saved `gf-stderr.log` and `gf-stdout.log`. See [[Troubleshooting]].

### What does the wiki cover?

It documents current executable behavior, verified evidence, limitations, version history and next steps. It is not a live service-status page, nor does it host compiled runtime artifacts.
