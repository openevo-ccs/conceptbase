# RFC-0039: Separate senses for Agency, and a sandbox concept Intelligence

**Type:** `content`
**Status:** `proposed`
**Author(s):** Claude (drafting pass), at the request of Dustin Eirdosh. Drafted with AI assistance, open for review.
**Date:** 2026-12-29

## Motivation

`OE-CONCEPT-oe-interdisciplinary-agency` (stable, 1.0.0) read: "The capacity of an individual or system to act intentionally and make choices that influence outcomes, rather than responding passively to external forces." It made intention a necessary part of agency.

The lab's work uses a wider sense. The EvoFlex article (Hanisch et al. 2025) quotes Sultan, Moczek and Walsh (2022): attributing agency to a biological system "connotes neither consciousness nor deliberate intention." Levin and Dennett (2020) describe one continuum of agency from cells upward. A reader of the old definition would take "organisms have agency" to mean "organisms intend things", which is the misreading that evolution educators most want to avoid. The question was already on the open decisions register.

## Proposed change

One stable entry is revised. Its id, label and existing relations stay.

| Key | Sense |
|---|---|
| `general` | Working toward goals of its own by adjusting to conditions. Graded. No consciousness or intention required. Intentional agency is one kind. |
| `biology` | Biological agency (Sultan, Moczek and Walsh 2022), with the continuum of Levin and Dennett (2020). |
| `cognition` | Intentional agency: acting on represented goals and beliefs, with options weighed before acting. |
| `philosophy` | Acting as distinct from behaving, and Dennett's intentional stance, with the note that his technical "intentional" is wider than deliberate intention. |
| `ai` | Sense and act: the agent of artificial intelligence (Russell and Norvig) and of agent-based models. The widest sense. |

Also added: two sets of examples (including one non-example on need and want as causes of heritable change), five citations, wording for students, the previous definition under `extensions`, and three `skos:related` links that reciprocate links already pointing at this entry (Teleology, Anthropomorphism, Group Agency).

## A sandbox concept Intelligence

Writing about agency in artificial intelligence leads straight to intelligence, which the vocabulary lacked. The new sandbox entry `OE-SANDBOX-CONCEPT-oe-interdisciplinary-intelligence` keeps four senses apart: a general one, the psychological one (also used for test scores), the artificial-intelligence one (achieving goals across environments) and the analogy between evolution and learning, with its stated limit that evolutionary variation is undirected. It links to Agency and to Swarm Intelligence, and both link back.

## Versioning

The entry goes to 2.0.0, because a necessary condition of the old definition (intention) is removed. A maintainer may prefer 1.1.0 on the ground that everything counted before still counts. The vocabulary file keeps its name in this proposal. Renaming it changes `definedInVocabulary` across many records and alignments, so it belongs to a release.

## Effects elsewhere

Four CompetencyBase records and two AI4K12 alignments point at this concept. The wider sense contains the old one, so none of them needs an edit. The alignment rationales already read Agency as responding flexibly toward aims.

## Open questions for review

1. Is one `cognition` sense enough for human agency in school, or should an `education` sense be added for learner agency?
2. Intelligence: should the psychological sense and the test-score use be two senses?
3. Version 2.0.0 or 1.1.0?

## Files affected

- `vocabularies/OE-INTERDISCIPLINARY-v1.0.0.yaml` (one entry revised, one sandbox entry added, one link added to Swarm Intelligence)
- `registry/concept/` (the three matching JSON files)
- `proposals/0039-agency-definition-senses.md`, `proposals/RFC_LEDGER.md`
- `docs/design-notes/open-decisions-register.md` (one question marked decided)
