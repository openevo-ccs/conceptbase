# RFC-0032: A sandbox concept for Environmental Conditions, and a proposed clarification of the stable Selection concept

**Type:** `content`
**Status:** `proposed`
**Author(s):** Claude (drafting pass), for review by Dustin Eirdosh and Susan Hanisch. Drafted with AI assistance, open for review.
**Date:** 2026-12-10

## Motivation

The ECS unit (Evolution, Cooperation and Sustainability) is being extended to cover cooperation and shared resources in the age of AI. While reading Krier (2026) next to Cox (2023), the lab found that both treat the conditions under which variants spread as having one author: Krier speaks of "the institutional selection environment we choose", and Turing, as Cox quotes him, called the experimenter's judgment the stand-in for natural selection. Many cases mix conditions that come from many separate, uncoordinated choices with conditions that someone sets on purpose.

ConceptBase holds the pieces (Selection, Niche Construction, Agency, Selection Pressure, Domestication, Frequency-Dependent Selection) but no concept that asks the question "who or what shapes the conditions?" The stable concept Selection also joins four disciplinary senses under one label, and they differ on whether anything chooses. The reasoning is in the lab design note `krier-cox-and-her-abstract-ai-commons-ecs-extension-2026-12-07.md` (lab_manager repository).

## Part A: proposed change (new sandbox concept)

One sandbox concept in the existing `OE-INTERDISCIPLINARY-v1.0.0` vocabulary (sandbox tier of RFC-0001, twelve months to expiry): **Environmental Conditions**.

- **Definition.** Everything outside a variant that affects how far it lasts or spreads: physical surroundings, other variants, and people's decisions. The conditions include what others are doing.
- **Four questions** carried in the definition: which variants are compared; which conditions favour or hinder each; who or what shapes the conditions (many separate choices that nobody coordinates, someone acting on purpose, or both); and whether the variants change the conditions in return.
- **Wording for students:** what helps something spread, and what holds it back.
- **Relation to "selection".** The word is used only after the four questions are answered, and only where there is variation, a link between a property of the variants and how far they spread, and something passed on.
- **Links** (`skos:related`, all targets exist on `main`): Selection, Niche Construction, Agency, Variation, Selection Pressure (Bio-Core), Domestication (Bio-Core), Frequency-Dependent Selection (Bio-Core), Algorithmic Selection (sandbox, RFC-0031).
- **Source.** The definition rests on the lab design note above. Krier (2026) is cited as the paper that prompted it, and the entry does not claim that Krier defines the concept.

The concept does not replace Selection Pressure. That Bio-Core concept stays as the biology case.

## Part B: proposed clarification of the stable Selection concept (not applied by this RFC)

`OE-CONCEPT-oe-interdisciplinary-selection` (stable, 1.0.0) has four senses:

| Sense | Wording on `main` | Is there a chooser? |
|---|---|---|
| biology | Differential reproductive success among heritable variants. | No |
| culture | Differential persistence or spread of cultural variants, based on their fit to a social or environmental context. | Not required |
| education | Choosing among available instructional pathways or resources. | Yes |
| ai | A search or optimization process that favors candidates scoring higher against an objective function. | Yes (the objective is set by someone) |

A student who carries the biology sense into the AI case is told the two are one kind of process. A student who carries the AI sense back to biology looks for an objective function. Strand 1 of the interdisciplinary learning progression asks students to compare the four senses, so the difference matters there.

**Recommendation.** Add one short clause to each sense saying whether something chooses, and add Environmental Conditions to `skos:related` once it is accepted. This clarifies and does not redefine, so it should count as a MINOR or PATCH change under GOVERNANCE (a redefinition that breaks existing use would be MAJOR). It needs a vocabulary version bump and a file rename (GOVERNANCE, vocabulary naming), which is why it is proposed here and not done in this PR.

**Alternatives for the reviewers.**
1. Leave Selection as it is and rely on the new sandbox concept alone. Cheapest, and the mismatch stays in the stable record.
2. Split the education and AI senses into a separate concept about choosing (for example "Deliberate Choosing"), and keep Selection for the two no-chooser senses. Cleaner, and it changes what existing strands point at, so it likely counts as MAJOR.

The proposed clause wording is left to the reviewers, because it changes a stable record.

## Relations

All `skos:related` targets of the new entry exist on `main`. No `skos:broader` or `skos:narrower` links are proposed, so no existing entry needs an edit in this RFC. The symmetry check lists the new links as not reciprocated, as it does for many existing entries.

## Standards justification

Not applicable: no new schema structure. The entry uses the existing concept schema and the namespaced extension `oe:ecs.origin` of RFC-0030 and RFC-0031. Validation against `schemas/concept.schema.yaml` passes.

## ID block reservation

Not applicable. Sandbox ids are slugs (`OE-SANDBOX-CONCEPT-<vocab-slug>-<label-slug>`).

## Files affected

- `vocabularies/OE-INTERDISCIPLINARY-v1.0.0.yaml` (1 entry appended)
- `registry/concept/OE-SANDBOX-CONCEPT-oe-interdisciplinary-environmental-conditions.json` (new)
- `proposals/RFC_LEDGER.md` (this RFC's row)
- `proposals/0032-environmental-conditions-sandbox-concept-and-selection-senses.md`

## Open questions for review

1. Does "environmental conditions" read well in education and cognition, where "environment" already means a learning environment? A fallback label is "favouring and hindering conditions".
2. Do the four questions fit the existing grade bands? They have not been mapped onto them.
3. For Part B: clause on each sense (recommended), leave as is, or split?
4. The definition is long for a sandbox entry. Should the four questions move to a teaching note and leave only the definition here?
5. RFC numbers 0030 and 0031 are merged. If another open branch has claimed 0032, renumber.
