# RFC-0042: Exploring and testing, weighing evidence, explaining and arguing

**Type:** `content`

**Status:** `proposed`
**Author(s):** drafted with AI assistance, open for review
**Date:** 2026-12-31

## Motivation

The concept Scientificality (RFC-0040) names several abilities: noticing patterns, working out causes, testing ideas, sharing them and correcting them. ConceptBase has concepts for causal reasoning and social learning. It has none for testing, for judging evidence, or for giving and answering reasons. Lessons and research records that work with these abilities have nothing to point to.

## Proposed change

Three sandbox concepts in `OE-INTERDISCIPLINARY-v1.0.0`, each under `www.w3id.org/openevo/concept/`:

| Concept | Meaning in one line |
|---|---|
| Exploring and Testing | Acting on things to find something out and checking an idea against the result. |
| Weighing Evidence | Judging how strongly an observation or report counts for or against an idea. |
| Explaining and Arguing | Saying why something happens or why to believe it, and answering the reasons of others. |

The wording of each is this proposal's own. The cited works study these abilities and do not supply the definitions.

## Relations

- Each new concept is `skos:related` to Scientificality.
- Exploring and Testing and Weighing Evidence are related to Causal Reasoning. Weighing Evidence is related to Metacognition and to Explaining and Arguing.
- Explaining and Arguing is related to Social Learning and Analogical Reasoning.
- Links among existing sandbox concepts: Hybrid Social Learning gets `skos:broader` Social Learning. Cumulative Culture is related to Social Learning, Scientificality and Machine Culture. Agent-Based Modeling is related to Exploring and Testing and to Causal Reasoning. Analogical Reasoning is related to Scientificality.
- No stable concept changes.

## Also in this change

One line of a citation had slipped under the review label of another record (`comparing-across-species-with-care`) in the vocabulary file. It is removed there. The registry file was already correct.

## Open points for review

- Whether explaining and arguing should be two concepts.
- Cumulative Culture exists only as a registry file and is not in the vocabulary, so `scripts/check_related_symmetry.py` reports links to it as missing targets.
- `scripts/build_registry.py` would drop some relations that were added to registry files by hand, so the registry files here were edited directly for existing concepts.

## Standards justification

No new schema structure.

## ID block reservation

Not needed. Sandbox slug identifiers.

## Files affected

- `vocabularies/OE-INTERDISCIPLINARY-v1.0.0.yaml`
- `registry/concept/` (twelve files)
- `proposals/RFC_LEDGER.md`

## Review

- [ ] Domain editor approval
- [ ] Maintainer approval
