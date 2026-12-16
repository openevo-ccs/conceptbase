# RFC-0034: The NGSS crosscutting concepts, and typed relations from the group problems to KMK, NGSS and AI4K12

**Type:** `content`
**Status:** `proposed`
**Author(s):** Claude (drafting pass), for review by Dustin Eirdosh and Susan Hanisch. Drafted with AI assistance, open for review.
**Date:** 2026-12-16

## Motivation

The lab is comparing how groups, honeybee swarms and brains each turn many parts into one acting whole (design note `ostrom-principles-modelling-transfer-across-human-and-nonhuman-systems-2026-12-15`, lab_manager repository). The note proposes that three problems recur in all of them: keeping members' competition from defeating the group (alignment), combining what members know into one judgement (pooling), and turning competing options into one action (commitment). Common ground, the shared code that the others rest on, sits beneath them. The cut is a hypothesis of the lab. None of the sources uses it.

To teach this space, its ideas have to be linked to the frameworks teachers already use. ConceptBase and competencybase hold the NGSS performance expectations (RFC-0006, RFC-0015), the AI4K12 progression, and the KMK Basiskonzepte Biologie with their typed relations (RFC-0018). They hold neither of the other two NGSS dimensions, the seven crosscutting concepts and the eight science and engineering practices. The crosscutting concepts are where this space fits most naturally: systems, scale, stability and change, and structure and function.

KMK Basiskonzepte are the 2024 generation of six (Struktur und Funktion, Stoff- und Energieumwandlung, Information und Kommunikation, Steuerung und Regelung, Individuelle Entwicklung, Evolutive Entwicklung), as modelled in RFC-0018's seed file.

## Part A: NGSS crosscutting concepts (7 concepts) and practices (8 competencies)

- **Crosscutting concepts.** `vocabularies/NGSS-CROSSCUTTING-CONCEPTS-v1.0.0.yaml` holds the seven concepts as `oe:Concept` entries tagged `oe:conceptRole: framework-dimension`. Names and numbering follow NGSS Appendix G (April 2013), read from the NGSS site on 2026-12-16. Each entry has a short definition in the drafter's own words with a wording for students, a citation to NGSS Lead States (2013), its number, and its framework tag (`oe:ngss.frameworkTag`, for example `ngss-ccc:structure-and-function`).
- **Practices.** The eight practices name what students do, so they are `oe:Competency` records in competencybase (`OE-COMPETENCY-ngss-practices-<slug>`, competencybase pull request 16), as RFC-0015 did for performance expectations. Their framework tags are `ngss-sep:<slug>` with the same slug.
- **Reuse terms.** The NGSS site says states, districts, schools, teachers and non-profit education entities may copy and adapt the standards. The National Academies Press holds the copyright and WestEd holds the NGSS trademarks. No Creative Commons licence is named. Dustin Eirdosh decided on 2026-12-16 that the full NGSS text may be used for local private analysis (Appendices F and G are in the lab's private archive) and that what gets published where is decided later. The shared files in this RFC and in competencybase use paraphrases until that decision.

## Part B: framework relations (36 records)

`framework-relations/OPENEVO-GROUP-PROBLEMS-RELATIONS-v1.0.0.yaml` in the RFC-0018 pattern, all `status: proposed`, each with a rationale that cites its source.

- **Four new framework tags** under the framework id `openevo-group-problems`: `alignment`, `pooling`, `commitment`, `common-ground`. Each corresponds to a TheoryBase cross-domain construct (aligning the parts of a group, pooling dispersed information into one group judgement, commitment from competing options to one action) or, for common ground, to Principle 0 of the Teacher's Guide, found in Herwix et al. (2025, p. 6) and linked to Tomasello (2008).
- **15 causal relations** between KMK Basiskonzepte and the group problems, with inverses where the schema has them. Evolutive Entwicklung explains the origin of alignment and of common ground. Information und Kommunikation implements pooling and enables common ground. Steuerung und Regelung implements commitment, and implements alignment for groups whose members have differing interests. Common ground enables the other three.
- **15 lens relations** from NGSS crosscutting concepts and practices to the group problems. Examples: Stability and Change is a lens for commitment, Patterns for pooling, Systems and System Models and Scale for alignment, Structure and Function for all three ("same function, different structure"), and Developing and Using Models for all three through the NetLogo collection.
- **6 lens relations** from AI4K12 outcomes (see below).

### AI4K12

The AI4K12 progression holds no outcome about several agents deciding together: no swarms, ensembles, voting or consensus. The six relations found are indirect.

- Combining information from several sensors (1-A-ii, grades 6-8) is a small machine case of pooling.
- Dataset diversity and bias (3-C-ii, grades 9-12; 3-C-iii, grades 6-8) is the quality of pooled information: a model fails on inputs unlike its training data, as a group fails when what it pooled does not resemble its situation.
- AI systems aligning with the norms and values of the groups they serve (5-A-iii, grades 6-8) is linked to alignment, with a warning in the rationale. AI alignment (a system matched to people) and alignment in this framework (members matched to the group) are different relations, and teaching material should say which is meant.
- The cultural and everyday knowledge a computer needs to read a fable (4-B-i, grades 9-12), and agents that do not understand things as people do (4-D-i, K-2), show what common ground does by its absence.

No AI4K12 outcome fits commitment. Reinforcement learning (3-A-vi) is learning by consequence and is a better fit for the Learning and Evolution analogy than for the group problems, so no relation is proposed here. The missing collective content is an opening for the ECS unit: a group of agents deciding together is a topic AI4K12 does not yet cover.

### What the relations leave out

Energy and Matter and Stoff- und Energieumwandlung have no relation to any group problem. They fit only the resource side of Ostrom's cases and the costs of monitoring and scouting, which the three problems do not cover. The gap suggests the three problems are not the whole of the space, and the cost and resource side deserves its own treatment. Cause and Effect has no relation either, because it applies to all of them and would add no distinction.

## Part C: schema change (backward compatible)

`schemas/frameworkRelation.schema.yaml` gains one relation type, `isLensFor`, and moves from version 1.0.0 to 1.1.0 (additive, so MINOR under GOVERNANCE). It is non-causal: the subject is a framework dimension or learning outcome through which the object is examined or taught. It has no declared inverse, and its description forbids using it for a causal claim. The 27 relations of the KMK seed file still validate against the new schema.

Alternative for the reviewers: leave the schema alone and ship Part B's 15 causal relations only. The lens links would then wait for a decision on how cross-framework links should be typed.

## Relations

- `skos:related` links from the new concepts go only to sandbox concepts already on `main`: Systems and System Models to Complex Systems and Emergence, Patterns to Emergence, Stability and Change to Non-Linear Change.
- RFC-0033 proposes eight sandbox concepts (collective decision-making, quorum, within-group competition, monitoring, sanctioning, inhibition, feedback loop, swarm intelligence) for the same space. This RFC does not depend on it.
- RFC-0025 (claimed) covers KMK Biologie Bildungsstandards vocabularies. If it gives the Basiskonzepte `oe:Concept` records, the KMK relations here can later be paired with alignments.

## Standards justification

The relation records reuse the `oe:FrameworkRelation` schema of RFC-0018, with one added type in Part C. SKOS has no lens or causal predicate (see RFC-0018). The vocabulary uses `oe:Concept` unmodified, and the practices use `oe:Competency` unmodified.

## ID block reservation

Not applicable. Concept ids are `OE-CONCEPT-ngss-crosscutting-<slug>`. Relation ids are `OE-FRAMEWORK-RELATION-<subject>-<type>-<object>` slugs, following the RFC-0018 seed file.

## Files affected

- `vocabularies/NGSS-CROSSCUTTING-CONCEPTS-v1.0.0.yaml` (new, 7 concepts)
- `registry/concept/OE-CONCEPT-ngss-crosscutting-*.json` (7 new files)
- `framework-relations/OPENEVO-GROUP-PROBLEMS-RELATIONS-v1.0.0.yaml` (new, 36 relations)
- `schemas/frameworkRelation.schema.yaml` (one enum value, version 1.1.0)
- `proposals/RFC_LEDGER.md` (this RFC's row)
- `proposals/0034-ngss-dimensions-and-group-problem-relations.md`
- competencybase pull request 16: 8 practice records

The 36 relations validate against the updated schema. Every NGSS, AI4K12 and group-problem tag they use resolves to a record or to a tag defined here. The 7 concepts validate against `schemas/concept.schema.yaml`. The registry files were written by script in the shape of the existing sandbox files, and the full registry build was not run.

## Open questions for review

1. Is `isLensFor` the right shape for cross-framework links, or should they wait for RFC-0025 and become alignments between concepts?
2. Are the group-problems tags a framework the lab wants in the shared data, or should they stay in the design note until the book readings are reviewed? They are a hypothesis. A subject expert should check each placement, especially Steuerung und Regelung against alignment and Information und Kommunikation against pooling. Nothing here reaches the shared data before the pull request is merged, which needs Dustin Eirdosh's word.
3. Which of the 21 lens relations would a teacher find useful, and which would they find forced?
4. Which text of NGSS may be published, and where? Private analysis uses the full text. Shared files paraphrase until that is settled.
5. If another open branch has claimed 0034, renumber. RFC-0033 is claimed in an open pull request and not yet on `main`, so the ledger will need a rebase.
