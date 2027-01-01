# RFC-0044: A vocabulary for computational curriculum studies

**Type:** `content`

**Status:** `proposed`
**Author(s):** drafted with AI assistance, open for review
**Date:** 2027-01-01

## Motivation

OpenEvo texts use terms such as learning progression model, vertical coherence, FAIR theory and knowledge graph. ConceptBase has no entries for them. Readers of different texts therefore meet different explanations of the same term. The OpenLPM technical document needs a glossary, and every term in it should have a record that other texts and programs can use.

## Proposed change

A new vocabulary, `CURRICULUM-STUDIES-v1.0.0`, with 37 sandbox concepts:

| Group | Concepts |
|---|---|
| Curriculum and schooling | Curriculum Coherence, Vertical Coherence, Horizontal Coherence, Instructional Program Coherence, Learning Progression, Learning Progression Model, Theory of Schooling |
| FAIR data and theory | FAIR Principles, FAIR Theory, Interoperability, Machine-Readable Data, Metadata, Permanent Identifier, Provenance, Versioning, Record, Competencies and Academic Standards Exchange |
| Linked data | Knowledge Graph, Linked Data, Ontology, Controlled Vocabulary, Base Repository |
| AI | Agentic AI, Curriculum Agent, Large Language Model, Model Context Protocol, Neurosymbolic AI |
| Infrastructure | Federated Design, Open-Source Software, Project Space, User Interface |
| Research fields | Computational Curriculum Studies, Computational Linguistics, Information Science, Metascience, Natural Language Processing, Network Science |

The wording of each definition is this proposal's. Where a work is cited, it supports the meaning of the term.

## Relations

- Vertical Coherence and Horizontal Coherence have `skos:broader` Curriculum Coherence.
- Learning Progression Model has `skos:broader` Learning Progression. Curriculum Agent has `skos:broader` Agentic AI.
- All other links inside the vocabulary are `skos:related` and are stated in both directions.
- No existing concept changes.

## Related records in other repositories

Terms that name a method have their records in MethodsBase: metamodeling of curricula, human-machine validation of records, similarity and distance measures, and design-based research. Theories of schooling and the theory of instructional program coherence are in TheoryBase.

## Open points for review

- Whether these terms should be a vocabulary of their own or part of `OE-INTERDISCIPLINARY`. They describe work with curricula, which lies outside the scope of that vocabulary.
- Authors use vertical and horizontal coherence in different ways. The definitions follow the use in OpenEvo texts and say that other uses exist.
- Learning Progression is defined as a model of learning. Some authors use the term for the learning itself.
- Ontology has a second sense in philosophy. It is named in the definition and has no record of its own.

## Standards justification

No new schema structure. The definitions of the FAIR principles and of knowledge graphs follow the cited works.

## ID block reservation

Not needed. Sandbox slug identifiers.

## Files affected

- `vocabularies/CURRICULUM-STUDIES-v1.0.0.yaml` (new)
- `registry/concept/` (37 new files)
- `.github/workflows/validate.yml` (the new vocabulary is checked with the others)
- `proposals/RFC_LEDGER.md`

## Review

- [ ] Domain editor approval
- [ ] Maintainer approval
