# RFC-0034: The NGSS crosscutting concepts and practices, and typed relations from the group problems to KMK and NGSS

**Type:** `content`
**Status:** `proposed`
**Author(s):** Claude (drafting pass), for review by Dustin Eirdosh and Susan Hanisch. Drafted with AI assistance, open for review.
**Date:** 2026-12-16

## Motivation

The lab is comparing how groups, honeybee swarms and brains each turn many parts into one acting whole (design note `ostrom-principles-modelling-transfer-across-human-and-nonhuman-systems-2026-12-15`, lab_manager repository). The note proposes that three problems recur in all of them: keeping members' competition from defeating the group (alignment), combining what members know into one judgement (pooling), and turning competing options into one action (commitment). Common ground, the shared code that the others rest on, sits beneath them. The cut is a hypothesis of the lab. None of the sources uses it.

To teach this space, its ideas have to be linked to the frameworks teachers already use. ConceptBase and competencybase hold the NGSS performance expectations (RFC-0006, RFC-0015), the AI4K12 progression, and the KMK Basiskonzepte Biologie with their typed relations (RFC-0018). They hold neither of the other two NGSS dimensions, the seven crosscutting concepts and the eight science and engineering practices. The crosscutting concepts are where this space fits most naturally: systems, scale, stability and change, and structure and function.

KMK Basiskonzepte are the 2024 generation of six (Struktur und Funktion, Stoff- und Energieumwandlung, Information und Kommunikation, Steuerung und Regelung, Individuelle Entwicklung, Evolutive Entwicklung), as modelled in RFC-0018's seed file. An earlier chat summary of this work named five. The six are correct.

## Part A: NGSS-DIMENSIONS vocabulary (15 concepts)

`vocabularies/NGSS-DIMENSIONS-v1.0.0.yaml`: 7 crosscutting concepts and 8 practices, as `oe:Concept` entries tagged `oe:conceptRole: framework-dimension`. Names and numbering follow NGSS Appendix G and Appendix F (April 2013), which the proposer read from the NGSS site on 2026-12-16. Each entry has a short definition in the drafter's own words with a wording for students, a citation to NGSS Lead States (2013), the dimension and number, and its framework tag (`oe:ngss.frameworkTag`, for example `ngss-ccc:structure-and-function`).

The NGSS site's reuse terms say that states, districts, schools, teachers and non-profit education entities may copy and adapt the standards. The copyright is held by the National Academies Press, and the NGSS name and logo are WestEd trademarks. The site names no Creative Commons licence. This RFC therefore paraphrases, and does not copy text.

## Part B: framework relations (30 records)

`framework-relations/OPENEVO-GROUP-PROBLEMS-RELATIONS-v1.0.0.yaml` in the RFC-0018 pattern, all `status: proposed`, each with a rationale that cites its source.

- **Four new framework tags** under the framework id `openevo-group-problems`: `alignment`, `pooling`, `commitment`, `common-ground`. Each corresponds to a TheoryBase cross-domain construct (aligning the parts of a group, pooling dispersed information into one group judgement, commitment from competing options to one action) or, for common ground, to Principle 0 of the Teacher's Guide, found in Herwix et al. (2025, p. 6) and linked to Tomasello (2008).
- **15 causal relations** between KMK Basiskonzepte and the group problems, with inverses where the schema has them. Evolutive Entwicklung explains the origin of alignment and of common ground. Information und Kommunikation implements pooling and enables common ground. Steuerung und Regelung implements commitment, and implements alignment for groups whose members have differing interests. Common ground enables the other three.
- **15 lens relations** from NGSS crosscutting concepts and practices to the group problems. Examples: Stability and Change is a lens for commitment, Patterns for pooling, Systems and System Models and Scale for alignment, Structure and Function for all three ("same function, different structure"), and Developing and Using Models for all three through the NetLogo collection.

### What the relations leave out

Energy and Matter and Stoff- und Energieumwandlung have no relation to any group problem. They fit only the resource side of Ostrom's cases and the costs of monitoring and scouting, which the three problems do not cover. The seeming gap suggests the three problems are not the whole of the space, and the cost and resource side deserves its own treatment. Cause and Effect has no relation either, because it applies to all of them and would add no distinction.

## Part C: schema change (backward compatible)

`schemas/frameworkRelation.schema.yaml` gains one relation type, `isLensFor`, and moves from version 1.0.0 to 1.1.0 (additive, so MINOR under GOVERNANCE). It is non-causal: the subject is a framework dimension through which the object is examined or taught. It has no inverse, and its description forbids using it for a causal claim. The 27 relations of the KMK seed file still validate against the new schema.

Alternative for the reviewers: leave the schema alone and ship Part B's 15 causal relations only. The lens links would then wait for a decision on how cross-framework links should be typed.

## Relations

- `skos:related` links from the new concepts go only to sandbox concepts already on `main`: Systems and System Models to Complex Systems and Emergence, Patterns to Emergence, Stability and Change to Non-Linear Change.
- RFC-0033 proposes eight sandbox concepts (collective decision-making, quorum, within-group competition, monitoring, sanctioning, inhibition, feedback loop, swarm intelligence) for the same space. This RFC does not depend on it.
- RFC-0025 (claimed) covers KMK Biologie Bildungsstandards vocabularies. If it gives the Basiskonzepte `oe:Concept` records, the KMK relations here can later be paired with alignments.

## Standards justification

The relation records reuse the `oe:FrameworkRelation` schema of RFC-0018, with one added type in Part C. SKOS has no lens or causal predicate (see RFC-0018). The vocabulary uses `oe:Concept` unmodified. Whether the eight practices belong in competencybase as `oe:Competency` records, as RFC-0015 did for performance expectations, is open question 2.

## ID block reservation

Not applicable. Concept ids are `OE-CONCEPT-ngss-dimensions-<slug>`. Relation ids are `OE-FRAMEWORK-RELATION-<subject>-<type>-<object>` slugs, following the RFC-0018 seed file.

## Files affected

- `vocabularies/NGSS-DIMENSIONS-v1.0.0.yaml` (new, 15 concepts)
- `registry/concept/OE-CONCEPT-ngss-dimensions-*.json` (15 new files)
- `framework-relations/OPENEVO-GROUP-PROBLEMS-RELATIONS-v1.0.0.yaml` (new, 30 relations)
- `schemas/frameworkRelation.schema.yaml` (one enum value, version 1.1.0)
- `proposals/RFC_LEDGER.md` (this RFC's row)
- `proposals/0034-ngss-dimensions-and-group-problem-relations.md`

The 30 relations validate against the updated schema, every tag they use resolves, and the 15 concepts validate against `schemas/concept.schema.yaml`. The registry files were written by script in the shape of the existing sandbox files, and the full registry build was not run.

## Open questions for review

1. Is `isLensFor` the right shape for cross-framework links, or should they wait for RFC-0025 and become alignments between concepts?
2. Should the eight practices be `oe:Competency` records in competencybase, since they name things students do?
3. Are the group-problems tags a framework the lab wants in the shared data, or should they stay inside the design note until the book readings are reviewed? They are a hypothesis. A subject expert should check each placement, especially Steuerung und Regelung against alignment and Information und Kommunikation against pooling.
4. Which of the 15 lens relations would a teacher find useful, and which would they find forced?
5. The NGSS site's reuse terms name non-profit education entities. Should the project's licence position on NGSS-derived definitions be confirmed before merge?
6. If another open branch has claimed 0034, renumber. RFC-0033 is claimed in an open pull request and not yet on `main`, so the ledger will need a rebase.
