# RFC-0036: Layer fields and relation records for a layered model of concepts, competencies and comparisons

**Type:** `schema`
**Status:** `proposed`
**Author(s):** Claude (drafting pass), for review by Dustin Eirdosh and Susan Hanisch. Drafted with AI assistance, open for review.
**Date:** 2026-12-16
**Builds on:** RFC-0035 (open PR 36), which builds on RFC-0033 (open PR 34). The base branch of this PR is the RFC-0035 branch.

## Motivation

The lab's design note of 2026-12-16 on missing concepts, a Tinbergen frame and a layered model proposes that every concept, competency and relation be placed on four layers, and that relations joining more than two things be stored as one record with named roles. Today a record cannot say how general it is, at what scale of organization it applies, which question it answers, or in what kind of system it holds. The existing framework relations (RFC-0018) join exactly two tags, and plain SKOS links join two concepts.

The layers make three things possible. The same abstract concept can be reused while each context answers for itself. A comparison between two systems can be graded one question at a time, so that a swarm and a brain can be close on mechanism and loose on history. A map of system, problem and question can show where no one has looked.

## Part A: the four layer fields

| Field | Values |
|---|---|
| `rung` | 0 a single case, 1 a system pattern, 2 a group problem, 3 a general process, 4 a cross-domain construct, 5 a reasoning stance or thinking tool |
| `scale` | part, circuit, organism, group, population, society |
| `lens` | mechanism, ontogeny, phylogeny, function, culture, agency, subjective_experience. These are the seven question types of SpeciesBase. The first four are Tinbergen's. The last three are extensions with named sources (Ariew and Panchanathan 2023 for agency, Burghardt 1997 for subjective experience, Bateson and Laland 2013 for culture) and stay labelled as extensions. |
| `contexts` | human-institution, social-insect, nervous-system, machine, cell-collective, any |

- **On concepts** the block is the namespaced extension `oe:layers`. No change to `concept.schema.yaml` is needed. This RFC adds it to the eight entries of RFC-0035.
- **On competencies** the block is an optional `layers` object, added to the competency schema in the paired competencybase PR.
- **On relation records** the fields are top-level, as below.

Same-rung records are compared directly. Records on different rungs get a link such as "is an instance of" or "is evidence for". This restates the rule of the lab_manager note of 2026-11-18 on levels of abstraction.

## Part B: relation records

A new schema, `schemas/relationRecord.schema.yaml`, for a relation that joins several things. A record is a hyperedge stored in incidence form: one record, named roles, each role pointing at one or more nodes. Five kinds:

| Kind | Joins |
|---|---|
| `analogy-mapping` | two systems, a shared problem and matched parts, with a grade for each lens |
| `mechanism` | parts, each with a role |
| `feedback-loop` | a ring of variables (the diagram viewer finds the sign of the loop itself) |
| `profile-cell` | a system, a problem and a lens, so that gaps in the comparison map show as cells with status unread |
| `principle-bundle` | principles that balance one tension together |

Every record carries `holdsIn` (the contexts where it is claimed to hold, and nothing outside them), an `evidenceStatus` (asserted, tested, contested or unread), its own review `status`, and sources with pages. Strength is graded per lens (loose-metaphor, shared-structure, same-process, not-applicable, unread, cannot-tell), never as one number. No relation is global.

A hypergraph is the standard name for a graph whose links can have any number of ends. Stored this way it needs no new database. A viewer draws each record as a small marked node joined to its members by role edges, and the layers act as filters.

Four example records are in `relation-records/`: a commitment analogy between a honeybee swarm and the brain, a recruitment loop in a swarm's choice of nest site, an unread cell for a common-pool group, and a bundle for principles 2 to 6 of the 2019 version of Ostrom's principles. They show the shape. They are not a claim that the comparison is settled.

## Not proposed here

- No change to `frameworkRelation.schema.yaml`. A later pass can add an optional `lens` there, so that NGSS and AI4K12 "lens for" relations can say which question they light up.
- No migration of existing records. All layer fields are optional.

## Standards justification

The role-record form is the incidence form of a hypergraph, which ccs-graph relation records already use in practice (several typed node lists in one record). The seven lens values follow SpeciesBase, so the Atlas of Comparative Cognition and this work share one scheme.

## ID block reservation

Relation record ids use the pattern `OE-RELATION-<slug>`. Not applicable beyond that.

## Files affected

- `schemas/relationRecord.schema.yaml` (new)
- `relation-records/OPENEVO-GROUP-PROBLEM-RELATION-RECORDS-v1.0.0.yaml` (new, four examples)
- `vocabularies/OE-INTERDISCIPLINARY-v1.0.0.yaml` and the eight matching registry files (`oe:layers` added)
- `scripts/validate.py` (one container key added so that relation record files validate)
- `proposals/RFC_LEDGER.md` and this file

## Open questions for review

1. Should the rung ladder have six rungs or fewer?
2. Should relation records live in this repo or in a repo of their own, since several bases will point at them?
3. Should `scale` and `contexts` be closed lists or open vocabularies? They are closed here so that a first check is possible.
4. Does the mixed use of two words, "lens" and "question", need one plain label for teachers?
