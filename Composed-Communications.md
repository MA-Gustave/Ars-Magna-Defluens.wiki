# Composed Communications

The v0.8 candidate editor builds a *communication of multiple structured statements* rather than one fixed GF example.

## Integrated semantic operation families

| Family | SA operation |
|---|---|
| Attribute | `clause.copular_attribute` |
| Classification | `clause.copular_classification` |
| Intransitive event | `clause.intransitive_event` |
| Transitive action/event | `clause.transitive_event` |
| Location | `clause.locative` |
| Directive | `directive.action` |

Each request contains **one to eight statements** with their own obligations in the requested order. Subject/object/concept IDs, tense and polarity are selected from controlled options; unsupported values are rejected. French and English candidates use the same abstract GF grammar with language-specific RGL concretes.

## Try it

Open the local Defluens console and go to **Semantic Studio → C** (French interface: *Atelier sémantique → C / Atelier de communications composées*). Choose a three-statement example, inspect the canonical `CommunicationRequest`, build the PGFs under WordBench, and preview each language through SA's candidate renderer.

## Not yet supported

Real conditions, conditional directives, source attribution, open-ended text and complete 15-intent/14-language coverage need new semantic and grammatical contracts. Do not simulate these by concatenating surface sentences.

See [[Semantic Studio]], [[Roadmap]], and [[Release Gates]].
