# RFC-0037: Twenty-seven sandbox concepts for the three-theme model (evolutionary anthropology, global sustainability, AI in society)

**Type:** `content`
**Status:** `proposed`
**Author(s):** Claude (drafting pass), for review by Dustin Eirdosh and Susan Hanisch. Drafted with AI assistance, open for review.
**Date:** 2026-12-17
**Builds on:** RFC-0036 (merged), whose `oe:layers` extension the new entries use. No dependence on open PRs.

## Motivation

The KoMet project (Modul D, sketch due 12 January 2027) models three interdependent themes that run through school curricula in every German state: evolutionary anthropology, global sustainability and AI in society. The lab's design note of 2026-12-17 builds a second version of that theme model out of ConceptBase, TheoryBase and CompetencyBase records. Each node of the model lists the records it rests on. A check of this repository's registry on 2026-12-17 found that several ideas the model needs have no concept record yet, among them perspective-taking, empathy, the moral circle, sentience, animal welfare, economic inequality, biodiversity and the tipping point. Dustin Eirdosh asked for them to be added because each is an important concept in its own right.

The registry already holds Cumulative Culture, Evolutionary Mismatch (in BIO-CORE and as a sandbox concept), Extinction, Geological Time Scale, Multilevel Selection, Dual Process Theory, Mental Time Travel, Resilience, Prosociality, Ultrasociality, Moral Foundations Theory, Social Dilemma, Tragedy of the Commons and Cultural Diversity (design-concept vocabulary). Those are not repeated here. The new entries link to them.

## Part A: proposed change (27 sandbox concepts)

Twenty-seven entries in the existing `OE-INTERDISCIPLINARY-v1.0.0` vocabulary (sandbox tier of RFC-0001, twelve months to expiry). Each has a definition, a wording for students, examples, a non-example that marks the nearest wrong reading and an `oe:layers` block.

| Group | Label | One-line meaning for students |
|---|---|---|
| Minds of others | Perspective-Taking | Imagining how things look from where someone else stands. |
| | Empathy | Feeling with someone, or feeling moved to help when they are hurting. |
| | Embodied Cognition | Thinking that depends on having a body that moves and senses. |
| Who counts | Moral Circle | The group of beings we think we owe fair treatment. |
| | Sentience | Being able to feel things, such as pain or comfort. |
| | Care and Caregiving | The work of looking after people who need help. |
| | Economic Inequality | When some people have much more money, resources or chances than others. |
| | Voice and Participation | Who gets to speak and decide when a group makes a choice. |
| Living things | Animal Welfare | How well an animal's life is going, in body and feelings. |
| | Biodiversity | How many different kinds of living things there are, from genes to forests. |
| | Play | Doing something for the fun of it, which also lets young animals and children practise. |
| | Local Knowledge | What people who live in a place have learned about it over a very long time. |
| Time and change | Time Horizon | How far ahead we think when we choose. |
| | Intergenerational Responsibility | What we owe to people who are not born yet. |
| | Irreversibility | A change we cannot take back. |
| | Tipping Point | The point where one more small change sets off a big shift that is hard to undo. |
| | Rebound Effect | When something becomes more efficient and gets used so much more that the savings shrink. |
| | Counterfactual Thinking | Asking what would have happened if it had gone differently. |
| | Uncertainty | Not knowing for sure and still having to decide. |
| | Teleology | Explaining things by what they are for, which can be a plan in someone's mind or the result of long selection. |
| Groups and signals | Trust | Relying on someone, or something, even though they might let us down. |
| | Honest Signal | A sign that is hard to fake, so we can believe it. |
| | Attention | What we can notice and think about at one time, which is limited. |
| Machines | Objective Function | The score a program is built to improve. |
| | Algorithmic Bias | When a program gives worse results for some people because of the examples it learned from. |
| | Responsibility Gap | When a machine does harm and it is unclear who has to answer for it. |
| | Value Lock-In | When a choice made early gets built in so deeply that nobody can change it later. |

Points about wording and scope:

- **Sentience** is defined as having experiences that feel like something. Its non-example says that a system writing words about feelings is weak evidence. This follows the lab's reading that over-crediting a machine and under-crediting an animal are two different mistakes with different costs.
- **Teleology** separates a goal held in a mind from an apparent goal produced by selection. The lab's TheoryBase already records the matching misconceptions (need-based, desire-based and external-design teleology), so the entry gives them a concept to point at.
- **Perspective-Taking** and **Empathy** are kept apart. The first is about working out what someone knows or wants. The second is about feeling with them. Each has a non-example that shows the other can be present alone.
- **Objective Function**, **Algorithmic Bias**, **Responsibility Gap** and **Value Lock-In** use plain words for students and avoid any claim that a system has wishes of its own.
- `rung`, `scale`, `lens` and `contexts` were assigned by the drafting model from the definitions of RFC-0036. They are proposals for review.

## Sources and how far they were checked

Twenty-six entries have a citation. Fourteen are journal articles. Each was matched against Crossref on 2026-12-17 by title, authors, year and journal. Each carries its DOI. Twelve are books or a treaty text (Singer 1981, Broom 2014, Tronto 1993, Rawls 1971, Berkes 2018, Burghardt 2005, Piketty 2014, Russell 2019, Simon 1971, MacAskill 2022, Allen and colleagues 1998 and the 1992 Convention on Biological Diversity). The existence of each book was confirmed through catalogue or review records, and the treaty is cited as published. Irreversibility has no citation. Page-level support for any definition was not checked. Every definition is the drafting model's own wording, and none quotes a source.

## Not proposed here

- No change to any existing entry. A later pass can add `skos:related` links from the old entries to the new ones (for example from Social Dilemma to Trust).
- No competency records. Perspective-Taking and Empathy may also belong in CompetencyBase as competencies. That is a separate decision (see question 3).
- No claim that these twenty-seven are a complete list. The theme model of 2026-12-17 marks which of its nodes still lack a concept after this RFC.

## Relations

All `skos:related` targets exist in the registry or in this RFC (checked by script, no unresolved target). No broader or narrower links are proposed. Links are outward only, as in RFC-0035.

## Standards justification

No new schema structure. The entries use the concept schema, the `oe:layers` extension of RFC-0036 and the `oe:ecs.origin` extension of RFC-0030. `scripts/validate.py` passes for all entries of the vocabulary.

## ID block reservation

Not applicable. Sandbox ids are slugs.

## Files affected

- `vocabularies/OE-INTERDISCIPLINARY-v1.0.0.yaml` (27 entries appended)
- `registry/concept/OE-SANDBOX-CONCEPT-oe-interdisciplinary-*.json` (27 new files)
- `proposals/RFC_LEDGER.md` (this RFC's row)
- `proposals/0037-theme-model-sandbox-concepts.md`

## Open questions for review

1. Should Animal Welfare, Biodiversity, Economic Inequality and Rebound Effect stay in the interdisciplinary vocabulary, or wait for a sustainability vocabulary? The repository has none today. The design-concept vocabulary holds only the single entry Global Sustainability Goals.
2. How should Moral Circle relate to Moral Foundations Theory and to Prosociality? The links are `skos:related` for now.
3. Do Perspective-Taking, Empathy and Trust also need a competency record in CompetencyBase? If so, who drafts it?
4. Teleology overlaps with the existing Decentralized Causal Reasoning entry. Is one entry enough?
5. Are the layer values right? In particular, are Sentience and Embodied Cognition at rung 4 (cross-domain construct)? Are Uncertainty and Counterfactual Thinking at rung 5 (reasoning stance)?
6. If another branch has claimed 0037, renumber.
