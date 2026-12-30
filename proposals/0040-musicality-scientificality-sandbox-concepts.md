# RFC-0040: Musicality, Scientificality and two parts they share

**Type:** `content`

**Status:** `proposed`
**Author(s):** drafted with AI assistance, open for review
**Date:** 2026-12-30

## Motivation

The lab's work on music and on science each needs a concept for the human ability behind the cultural practice. ConceptBase has none for either. It also has no general concept for social learning or for causal reasoning, although several concepts depend on both.

## Proposed change

Four sandbox concepts in `OE-INTERDISCIPLINARY-v1.0.0`, each under `www.w3id.org/openevo/concept/`:

| Concept | Meaning in one line |
|---|---|
| Musicality | The abilities that let an individual perceive, make, learn and respond to patterned sound and movement. Music is what groups build from them. |
| Scientificality | The abilities that let individuals and groups find out how the world works. Science is the practices and institutions built from them. |
| Social Learning | Learning a skill or information by watching or interacting with others. |
| Causal Reasoning | Working out how one thing brings about another. |

Where the accounts of an ability disagree, the definition says so and picks none. The species-by-species evidence for the parts is kept in SpeciesBase and is not repeated here.

The wording separates an ability from the practice built with it, following Honing and colleagues (2015) for musicality and music. Using the same split for scientificality and science is this proposal's choice.

## Relations

- Musicality and Scientificality are `skos:related` to Social Learning and to Comparative Cognition. Scientificality is also related to Causal Reasoning and Intuitive Theories.
- Social Learning has `skos:broader` Learning.
- Causal Reasoning is related to Decentralized Causal Reasoning.
- Reverse `skos:related` links are added to three existing sandbox concepts. No stable concept changes.

## Open points for review

- Whether "Scientificality" is the right label for teachers. It may read as jargon.
- Whether beat synchrony and vocal production learning should become concepts too. They are in SpeciesBase only.
- RFC-0039 is open and edits the same vocabulary file. Whichever merges second needs a small merge.

## Standards justification

No new schema structure.

## ID block reservation

Not needed. Sandbox slug identifiers.

## Files affected

- `vocabularies/OE-INTERDISCIPLINARY-v1.0.0.yaml`
- `registry/concept/` (seven files)
- `proposals/RFC_LEDGER.md`

## Review

- [ ] Domain editor approval
- [ ] Maintainer approval
