# RFC-0041: Two parts of musicality, keeping a beat and vocal learning

**Type:** `content`

**Status:** `proposed`
**Author(s):** drafted with AI assistance, open for review
**Date:** 2026-12-31

## Motivation

RFC-0040 added Musicality and left open whether two of its parts, keeping a beat and vocal learning, should be concepts of their own. Teaching material, species records and research questions about music refer to both, and they are often confused with each other and with simply hearing a rhythm.

## Proposed change

Two sandbox concepts in `OE-INTERDISCIPLINARY-v1.0.0`:

| Concept | Meaning in one line |
|---|---|
| Keeping a Beat | Moving in time with a regular pulse that one hears, and staying with it when the speed changes. |
| Vocal Learning | Changing the sounds one can make because of sounds one has heard. |

Each definition says what the ability is often mistaken for. Which species have each ability is kept in SpeciesBase and is not repeated here.

## Relations

- Both are `skos:related` to Musicality and to each other. Vocal Learning is also related to Social Learning.
- Reverse `skos:related` links are added to Musicality and Social Learning. No stable concept changes.

## Open points for review

- Whether "Vocal Learning" or the fuller "Vocal Production Learning" should be the label.
- Whether these two should be marked as parts of Musicality with a stronger relation than `skos:related`.

## Standards justification

No new schema structure.

## ID block reservation

Not needed. Sandbox slug identifiers.

## Files affected

- `vocabularies/OE-INTERDISCIPLINARY-v1.0.0.yaml`
- `registry/concept/` (four files)
- `proposals/RFC_LEDGER.md`

## Review

- [ ] Domain editor approval
- [ ] Maintainer approval
