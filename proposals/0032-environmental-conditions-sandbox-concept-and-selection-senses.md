# RFC-0032: A sandbox concept for Environmental Conditions, and a proposed clarification of the stable Selection concept

**Type:** `content`
**Status:** `proposed`
**Author(s):** Claude (drafting pass), for review by Dustin Eirdosh and Susan Hanisch. Drafted with AI assistance, open for review.
**Date:** 2026-12-10

## Motivation

The ECS unit (Evolution, Cooperation and Sustainability) is being extended to cover cooperation and shared resources in the age of AI. While reading Krier (2026) next to Cox (2023), the lab found that both treat the conditions under which variants spread as having one author: Krier speaks of "the institutional selection environment we choose". Turing, as Cox quotes him, called the experimenter's judgment the stand-in for natural selection. Many cases mix conditions that come from many separate, uncoordinated choices with conditions that someone sets on purpose.

ConceptBase holds the pieces (Selection, Niche Construction, Agency, Selection Pressure, Domestication, Frequency-Dependent Selection) but no concept that asks the question "who or what shapes the conditions?" The stable concept Selection also joins four disciplinary senses under one label. They differ on whether anything chooses. The reasoning is in the lab design note `krier-cox-and-her-abstract-ai-commons-ecs-extension-2026-12-07.md` (lab_manager repository).

## Part A: proposed change (new sandbox concept)

One sandbox concept in the existing `OE-INTERDISCIPLINARY-v1.0.0` vocabulary (sandbox tier of RFC-0001, twelve months to expiry): **Environmental Conditions**.

- **Definition (revised 2026-12-15, version 0.1.1).** What surrounds a variant, including what others do, that makes it more or less likely to last or spread. The conditions can come from someone deciding, from many small events that nobody coordinates, or from both. The variants can also change the conditions in return.
- **Wording for students:** what makes it easier or harder for something to spread.
- **Alternate label:** Conditions that foster and hinder, which is the wording of the ECS unit's guiding question.
- **Relation to "selection".** Selection is one way conditions can matter. It needs variation, a difference that affects spread and something passed on. Cases meet these to different degrees. The entry no longer says this itself. It is worked out in the case set and the design notes named under "Revision".
- **Links** (`skos:related`, all targets exist on `main`): Selection, Niche Construction, Agency, Variation, Selection Pressure (Bio-Core), Domestication (Bio-Core), Frequency-Dependent Selection (Bio-Core), Algorithmic Selection (sandbox, RFC-0031).
- **Source.** The definition rests on the lab design note above. Krier (2026) is cited as the paper that prompted it. The entry does not claim that Krier defines the concept.

The concept does not replace Selection Pressure. That Bio-Core concept stays as the biology case.

## Part B: proposed clarification of the stable Selection concept (not applied by this RFC)

`OE-CONCEPT-oe-interdisciplinary-selection` (stable, 1.0.0) has four senses:

| Sense | Wording on `main` | Is there a chooser? |
|---|---|---|
| biology | Differential reproductive success among heritable variants. | No |
| culture | Differential persistence or spread of cultural variants, based on their fit to a social or environmental context. | Not required |
| education | Choosing among available instructional pathways or resources. | Yes |
| ai | A search or optimization process that favors candidates scoring higher against an objective function. | Yes (the objective is set by someone) |

A student who takes the biology sense into the AI case is told the two are one kind of process. A student who takes the AI sense back to biology looks for an objective function. Strand 1 of the interdisciplinary learning progression asks students to compare the four senses, so the difference matters there.

**Recommendation (revised 2026-12-15): hold.** The first draft recommended adding a clause to each sense saying whether something chooses. Since then the lab found two reasons to wait. Whether a case counts as selection comes in degrees, so a clause that sounds like a yes or no test would mislead. Philosophers also disagree on whether selection is a cause or a summary of many events. A clause should not settle that by wording. The case set (see Revision) is the way to find wording that two people read alike. A clause, if it is still wanted, would clarify and not redefine, so it should count as a MINOR or PATCH change under GOVERNANCE (a redefinition that breaks existing use would be MAJOR). It needs a vocabulary version bump and a file rename.

**Alternatives for the reviewers.**
1. Leave Selection as it is and rely on the new sandbox concept alone. Cheapest. The mismatch stays in the stable record.
2. Split the education and AI senses into a separate concept about choosing (for example "Deliberate Choosing") and keep Selection for the two no-chooser senses. Cleaner, and it changes what existing strands point at, so it likely counts as MAJOR.

A third alternative came up in the lab's later discussion: leave each sense as it is and attach a table that says, for each context, whether the case meets the test and who shapes the conditions. That table could live outside ConceptBase.

## Relations

All `skos:related` targets of the new entry exist on `main`. No `skos:broader` or `skos:narrower` links are proposed, so no existing entry needs an edit in this RFC. The symmetry check lists the new links as not reciprocated, as it does for many existing entries.

## Standards justification

Not applicable: no new schema structure. The entry uses the existing concept schema and the namespaced extension `oe:ecs.origin` of RFC-0030 and RFC-0031. Validation against `schemas/concept.schema.yaml` passes.

## ID block reservation

Not applicable. Sandbox ids are slugs (`OE-SANDBOX-CONCEPT-<vocab-slug>-<label-slug>`).

## Files affected

- `vocabularies/OE-INTERDISCIPLINARY-v1.0.0.yaml` (1 entry appended; revised to 0.1.1 on 2026-12-15)
- `registry/concept/OE-SANDBOX-CONCEPT-oe-interdisciplinary-environmental-conditions.json` (new; regenerated for 0.1.1)
- `proposals/RFC_LEDGER.md` (this RFC's row)
- `proposals/0032-environmental-conditions-sandbox-concept-and-selection-senses.md`

## Open questions for review

1. Does "environmental conditions" read well in education and cognition, where "environment" already means a learning environment? The alternate label "Conditions that foster and hinder" is the fallback.
2. Should the concept cover outcomes in general (conditions favour outcomes, as in the unit's guiding question) or only variants that spread? The 0.1.1 wording says variants and leaves outcomes to the guiding question.
3. For Part B: hold, a clause on each sense, a table outside ConceptBase, or a split?
4. Do the questions behind the concept fit the existing grade bands? They have not been mapped onto them.

## Revision of 2026-12-15

This RFC was merged on 2026-12-12 with its first definition. The revision changes the sandbox entry to version 0.1.1 and updates the text above. What changed and why:

- **Shorter definition.** The four questions and the test for selection left the definition. They describe links between concepts and ways of asking. They belong in teaching material and in the case set.
- **Behaviour counts as a condition.** The ECS unit's guiding question pairs conditions with behaviours ("What conditions and behaviours foster and hinder (the evolution of) cooperation and sustainability around shared resources?"). What others do is part of anyone's conditions, so the definition says so.
- **The vision's three answers.** "Someone deciding, many small events, or both" is the wording of the OpenEvo learning core, and the definition uses it.
- **Plain wording.** Two phrases of the first draft read oddly aloud and were replaced.
- **Part B held.** See above.

The reasoning is in these lab_manager notes: `environmental-conditions-and-selection-across-several-views-2026-12-12.md`, `shared-pond-case-read-through-six-fields-2026-12-12.md` and, with the case set and the strategy review, the notes of 2026-12-15.
