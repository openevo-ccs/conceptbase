# RFC-0033: Eight sandbox concepts for how groups decide and keep their members in line

**Type:** `content`
**Status:** `proposed`
**Author(s):** Claude (drafting pass), for review by Dustin Eirdosh and Susan Hanisch. Drafted with AI assistance, open for review.
**Date:** 2026-12-16

## Motivation

The lab is comparing Ostrom's design principles for self-governing groups with honeybee nest-site choice (Seeley 2010) and with competition among parts of the brain (Rosenbaum 2014). The comparison is set out in the lab_manager design note of 2026-12-15 on Ostrom's principles, in its section on three problems of a group: keeping members aligned with the group, pooling what members know into one judgement, and turning competing options into one action. The ECS unit's item on Honeybee Democracy already tags "Swarm intelligence" and "Decision making", and ConceptBase has no record behind either tag.

A search of ConceptBase on 2026-12-15 found no concept for collective decision-making, quorum, within-group competition, monitoring, sanctioning, inhibition, feedback loops or swarm intelligence. Fields use different words for the same function (biologists say policing, social scientists say sanction, neuroscientists say inhibition), so a student or a program has no shared name to start from.

## Part A: proposed change (eight sandbox concepts)

Eight entries in the existing `OE-INTERDISCIPLINARY-v1.0.0` vocabulary (sandbox tier of RFC-0001, twelve months to expiry):

| Label | One-line meaning for students |
|---|---|
| Collective Decision-Making | How a group turns many views into one choice. |
| Quorum | The point at which enough members agree for the group to go ahead. |
| Within-Group Competition | When members of the same team compete in ways that can hurt the team. |
| Monitoring | Keeping an eye on whether everyone keeps to the agreement. |
| Sanctioning | What the group does to someone who breaks the agreement, so that breaking it is not worth it. |
| Inhibition | One part holding another part back. |
| Feedback Loop | When what happens next depends on what just happened. |
| Swarm Intelligence | A crowd with no boss that still solves a problem. |

Each entry has a definition, a wording for students, two or three examples drawn from more than one kind of system, and a non-example that marks the nearest wrong reading. The labels avoid two clashes with existing meanings: Monitoring says in its non-example that metacognitive monitoring is a separate concept, and the loop is called Feedback Loop so that it is not read as a teacher's feedback to a learner.

The examples cross systems on purpose (bees, nerve cells, villages, councils, bacteria). They are examples only. Whether two of them are the same mechanism is a question for the claim readings that the design note describes.

## Not proposed here

Collective Information Processing, Free-Riding, Collective Action, Common-Pool Resource, Emergence, Complex Systems and Knowledge Commons are already on `main` through RFC-0030 and RFC-0031. Pooling of information is covered by Collective Information Processing, so no separate concept is added for it.

## Relations

All `skos:related` targets exist on `main` or are in this RFC: Cooperation, Multilevel Selection (Bio-Core), Norms, Collective Information Processing, Free-Riding, Common-Pool Resource, Social Interaction, Emergence, Complex Systems, Non-Linear Change, and the eight new entries. No `skos:broader` or `skos:narrower` links are proposed, so no existing entry needs an edit.

## Standards justification

Not applicable: no new schema structure. The entries use the existing concept schema and the namespaced extension `oe:ecs.origin` of RFC-0030. Validation against `schemas/concept.schema.yaml` passes for all eight.

## ID block reservation

Not applicable. Sandbox ids are slugs (`OE-SANDBOX-CONCEPT-<vocab-slug>-<label-slug>`).

## Files affected

- `vocabularies/OE-INTERDISCIPLINARY-v1.0.0.yaml` (8 entries appended)
- `registry/concept/OE-SANDBOX-CONCEPT-oe-interdisciplinary-*.json` (8 new files)
- `proposals/RFC_LEDGER.md` (this RFC's row)
- `proposals/0033-group-level-problems-sandbox-concepts.md`

The registry files were written by script in the same shape as the existing sandbox files. The full registry build was not run, because earlier builds on this machine stopped at a file name too long for Windows.

## Open questions for review

1. Should Sanctioning and policing stay one concept, or should policing (done by group members themselves, as in bees) be separated from sanctioning by an institution?
2. Is Inhibition too wide to be useful in one entry, given that brain, group and ecology uses differ? A fallback is to define it for the brain only and let the group meaning go to Sanctioning.
3. Does Swarm Intelligence overlap too much with Collective Information Processing (RFC-0031) to stand alone?
4. Which of these belong in the ECS unit's grade arc, and which stay as research vocabulary?
5. If another open branch has claimed 0033, renumber.
