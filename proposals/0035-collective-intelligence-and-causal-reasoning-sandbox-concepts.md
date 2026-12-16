# RFC-0035: Eight sandbox concepts for collective intelligence, social dilemmas and how groups reason about causes

**Type:** `content`
**Status:** `proposed`
**Author(s):** Claude (drafting pass), for review by Dustin Eirdosh and Susan Hanisch. Drafted with AI assistance, open for review.
**Date:** 2026-12-16
**Builds on:** RFC-0033 (open PR 34). This branch is stacked on that one because both append to `OE-INTERDISCIPLINARY-v1.0.0.yaml`.

## Motivation

The Human Ecology Review 2027 draft (Eirdosh and Hanisch) treats intelligence as collective and frames education around deep structures that recur across social-ecological dilemmas: a shared resource, individual payoff against group payoff, and feedback from use to supply. The lab's design notes of 2026-12-16 (missing concepts, a Tinbergen frame and a layered model) add population thinking, aggregation of what many members signal, common ground, two-way causation and levels of organization to that list.

A check of this branch's registry on 2026-12-16 found that Social Dilemma, Tragedy of the Commons, Cumulative Culture, Interdependence, Collective Intelligence, Collective Action, Free-Riding, Common-Pool Resource, Knowledge Commons, Machine Culture, Institutions and the SES framework already exist. They are not repeated here. The check also found no entry for the eight ideas below.

## Part A: proposed change (eight sandbox concepts)

Eight entries in the existing `OE-INTERDISCIPLINARY-v1.0.0` vocabulary (sandbox tier of RFC-0001, twelve months to expiry):

| Label | One-line meaning for students |
|---|---|
| Public Good | Something everyone can enjoy, whether or not they helped make it. |
| Payoff Structure | Who gets what, depending on what each person chooses. |
| Polycentric Governance | Many groups, each deciding for its own patch, that still work together. |
| Population Thinking | Seeing a group as many different individuals, and change as the mix shifting. |
| Aggregation Rule | How a group combines many inputs into one answer. |
| Common Ground | What we all know, and know that we all know. |
| Reciprocal Causation | A shapes B, and B shapes A. |
| Level of Organization | One step on the ladder from small parts to big wholes. |

Each entry has a definition, a wording for students, examples from more than one kind of system, and a non-example that marks the nearest wrong reading. Three points about wording:

- **Population Thinking** is kept apart from statistics on variation. Its non-example says that calculating an average or a spread is a separate skill.
- **Public Good** names the common-pool resource as its non-example, since the two are often confused.
- **Common Ground** states the Herwix and colleagues point that groups need the right amount, with too little and too much both causing trouble. The link to Tomasello 2008 is the lab's own reading. Herwix and colleagues do not cite Tomasello in the passage read.

## Not proposed here

Social Dilemma, Tragedy of the Commons, Cumulative Culture, Interdependence, Collective Intelligence and Machine Culture already exist and are unchanged. A later pass could add `skos:related` links from them to the new entries (for example Social Dilemma to Payoff Structure). This RFC adds no edits to existing entries, so each new entry links outward only.

## Relations

All `skos:related` targets exist on this branch (checked by script). No broader or narrower links are proposed.

## Standards justification

Not applicable: no new schema structure. The entries use the concept schema and the `oe:ecs.origin` extension of RFC-0030. `scripts/validate.py` passes for all entries of the vocabulary.

## ID block reservation

Not applicable. Sandbox ids are slugs.

## Files affected

- `vocabularies/OE-INTERDISCIPLINARY-v1.0.0.yaml` (8 entries appended)
- `registry/concept/OE-SANDBOX-CONCEPT-oe-interdisciplinary-*.json` (8 new files)
- `proposals/RFC_LEDGER.md` (this RFC's row)
- `proposals/0035-collective-intelligence-and-causal-reasoning-sandbox-concepts.md`

## Open questions for review

1. Is Level of Organization needed as a concept, or does the NGSS "Scale, proportion, and quantity" concept (RFC-0034) cover it for teachers? The difference is that this entry is about the ladder from part to whole, and the NGSS concept is about size and measurement.
2. Should Aggregation Rule stay separate from Collective Information Processing (RFC-0031)? The first names the rule, the second names the whole process.
3. Which of these belong in the ECS unit's grade arc, and which stay as research vocabulary?
4. If another branch has claimed 0035, renumber.
