# RFC-0038: Group agency and the self-perspective concepts around the Decentralized Self

**Type:** `vocabulary`
**Status:** `proposed`
**Author(s):** Claude (drafting pass), for review by Dustin Eirdosh and Susan Hanisch. Drafted with AI assistance, open for review.
**Date:** 2026-12-18
**Builds on:** RFC-0033, RFC-0035 and RFC-0036 (merged 2026-12-16). Paired with a competencybase PR that adds a Decentralized Self competency.

## Motivation

The TeachingBase page The Decentralized Self gives four perspectives (Self-as-Agent, Self-as-System, Group-as-Agent, Groups-as-Systems) and says a group works as an agent only when the goals, behaviors and outcomes of its members line up. It also uses three terms from contextual behavioral science: self-as-context, cognitive defusion and decentering. ConceptBase already holds `decentralized-self`, `psychological-flexibility`, `adaptive-flexibility`, `decentralized-causal-reasoning`, `metacognition` and `metacognitive-regulation`. It holds none of the four terms below, so the Decentralized Self concept and the psychological flexibility concept have no neighbours that say what the page asks learners to do.

## Part A: proposed change (four sandbox concepts)

Appended to `vocabularies/OE-INTERDISCIPLINARY-v1.0.0.yaml`, each with an `oe:layers` block (RFC-0036) and a registry file.

| Slug | Plain meaning | Rung | Scale | Lens |
|---|---|---|---|---|
| `group-agency` | How far a group acts as one agent with a plan the members carry out. Graded by three conditions: alignment, pooling and commitment. | 3 | group, society | function, agency |
| `self-as-context` | Seeing oneself as the place where thoughts happen and not as any one thought. | 5 | organism | subjective experience, agency |
| `cognitive-defusion` | Stepping back from a thought so that it has less hold on what one does. | 5 | organism | mechanism, subjective experience |
| `decentering` | Watching one's own thoughts as passing events. On the page it also names the path from self-as-agent, through the decentralized self, back to an integrated agent view. | 3 | organism | mechanism, ontogeny, subjective experience |

Sources are the references the page itself lists (Bernstein and colleagues 2015; Godbee and Kangas 2020; McHugh 2015; Hayes and colleagues 2020; McNamara 2022) and List and Pettit (2011) for group agency.

## Not proposed here

- No change to `decentralized-self` or `psychological-flexibility`. The new records point to them. Reciprocal links from those records are left for the review of this PR, since the symmetry script (not part of CI) lists every new link as not yet reciprocated.
- The four perspectives are not four concepts. They are a two-by-two of self or group, seen as agent or as system. A competency (competencybase PR) carries the switching among them.
- No claim that group agency is a measured quantity. The three conditions are a hypothesis from the lab's design note and are being tested against coded book claims.

## Relations

All new links are `skos:related`. Every target exists as a registry file. `group-agency` links to `agency`, `collective-intelligence`, `decentralized-self`, `decentralized-causal-reasoning`, `collective-decision-making`, `collective-action`, `level-of-organization`, `common-ground` and, from the KoMet theme-model session's RFC-0037, `voice-and-participation`, `trust`, `value-lock-in`, `responsibility-gap` and `teleology`. `self-as-context` also links to `perspective-taking`. The KoMet session agreed these six links on 2026-12-18 and will add the reverse links on its entries after this RFC is merged. The three self-perspective concepts link to each other, to `psychological-flexibility`, to `metacognition` and, where fitting, to `metacognitive-regulation`, `agency` and `decentralized-self`.

## Standards justification

Self-as-context, cognitive defusion and decentering are named processes in the literature the page cites. The definitions stay close to that literature. Group agency follows List and Pettit's use of the term, with the lab's three conditions added as a teaching device and labelled as such.

## ID block reservation

Not applicable. Sandbox ids follow the existing pattern `OE-SANDBOX-CONCEPT-oe-interdisciplinary-<slug>`.

## Files affected

- `vocabularies/OE-INTERDISCIPLINARY-v1.0.0.yaml` (four entries appended)
- `registry/concept/` (four files)
- `proposals/RFC_LEDGER.md` (one row)

## Open questions for review

- Should group agency stay a sandbox concept or be linked from the stable `agency` concept as a narrower one?
- Is decentering one concept, or two (the clinical skill and the Decentralized Self path)?
- Does the clinical vocabulary need a plain-language label for student-facing use? The wording lines in each definition are a first try.
