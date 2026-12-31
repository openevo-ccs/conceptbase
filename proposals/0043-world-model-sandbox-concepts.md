# RFC-0043: World model, scientific world model, worldview

**Type:** `content`

**Status:** `proposed`
**Author(s):** drafted with AI assistance, open for review
**Date:** 2026-12-31

## Motivation

ConceptBase has a concept for a model as a simplified description, one for intuitive theories and one for mental models of human behavior. It has none for what a living being, a group or a machine holds about how the world works, which is the thing that learning, experiments and argument change. Science lessons and research records have nothing to point to when they mean it. The words "world model" and "worldview" are also used in different senses, which a record can keep apart.

## Proposed change

Three sandbox concepts in `OE-INTERDISCIPLINARY-v1.0.0`, each under `www.w3id.org/openevo/concept/`:

| Concept | Meaning in one line |
|---|---|
| World Model | What is used to stand for part of the world, for guessing, explaining and choosing in new cases. |
| Scientific World Model | A world model, or a set of them, that a community has made explicit and tests against rivals, states the limits of and corrects. |
| Worldview | Assumptions about what exists, how things work and what matters. |

The wording of each is this proposal's own. The cited works use or study these ideas and do not supply the definitions.

## Relations

- Scientific World Model is `skos:broader` World Model.
- World Model is related to Model, Intuitive Theories, Causal Reasoning and Worldview.
- Scientific World Model is related to Scientificality, Model, Weighing Evidence and Explaining and Arguing.
- Worldview is related to Intuitive Theories.
- The existing concepts get the matching return links. No stable concept changes.

## Open points for review

- Whether "scientific world model" should be a concept of its own, or a description of world models that score high on how explicit, shared and checkable they are.
- Whether "mental model" needs its own concept beside Mental Models of Human Behavior.
- Whether the widest use of "model" (anything that regulates well) belongs in the definition.

## Standards justification

No new schema structure.

## ID block reservation

Not needed. Sandbox slug identifiers.

## Files affected

- `vocabularies/OE-INTERDISCIPLINARY-v1.0.0.yaml`
- `registry/concept/` (three new files, six with return links)
- `proposals/RFC_LEDGER.md`

## Review

- [ ] Domain editor approval
- [ ] Maintainer approval
