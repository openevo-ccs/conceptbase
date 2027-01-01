# RFC Number Ledger

Append-only. Claiming a number is: (1) `git pull --ff-only` on `main`, (2) append a line below with
the next free number, (3) commit, (4) **push immediately** — before writing a single word of the
actual RFC. A rejected push means someone else claimed the same number in the same window; pull
and retry with the next number instead of resolving it by hand.

This exists because the old convention (grep the highest number in `proposals/`, add one) raced in
practice: as of 2026-08-24, three numbers were found independently double-claimed by unrelated,
unmerged branches — 0013, 0017, 0018 — discovered only by scanning every local and remote branch,
not just `main`. See `lab_manager/scripts/reserve_proposal_number.py`, which reads/writes this file.

**Claiming a number here does not reserve an ID block** — that is still a separate step in the RFC
itself (see `GOVERNANCE.md`'s Identifier Block Allocation table, or, for vocabularies founded after
2026-08-16, the direct-mint slug scheme that superseded block reservation for `oe:Competency` and
`oe:Concept`).

| Number | Claimed | Topic | Branch/location | Claimed by | Notes |
|---|---|---|---|---|---|
| 0001 | 2026 (pre-session) | sandbox-tier-and-retraction | main | — | |
| 0002 | 2026 (pre-session) | competency-case-profile | main | — | |
| 0003 | 2026 (pre-session) | w3id-namespace-mvp-resolution | main | — | |
| 0004 | 2026 (pre-session) | relicense-content-cc-by-nc-sa | main | — | |
| 0005 | 2026 (pre-session) | citation-only-competency-entries | main | — | |
| 0006 | 2026 (pre-session) | ngss-life-science-vocabulary | main | — | |
| 0007 | 2026 (pre-session) | ai4k12-vocabulary | main | — | |
| 0008 | 2026 (pre-session) | alignment-competency-support | main | — | |
| 0009 | 2026 (pre-session) | context-specific-trajectories | main | — | |
| 0010 | 2026 (pre-session) | sandbox-lpm-forking | main | — | |
| 0011 | 2026-07-22 | teacher-competency-frameworks-and-ccc | `rfc-0011-teacher-competency-frameworks` (unmerged) | — | Unmerged 33+ days at 2026-08-24; licensing on 2 of 3 imported frameworks unconfirmed; ID block collides with 0014/0016 |
| 0012 | 2026 (pre-session) | eva4k12-concept-migration | `rfc-0012-eva4k12-migration` (unmerged) | — | |
| 0013 | 2026 (pre-session) | **COLLISION** — eva4k12-strand-migration | `rfc-0012-eva4k12-migration` (unmerged) | — | Same number as the row below, different branch, different topic — found 2026-08-24 while seeding this ledger |
| 0013 | 2026 (pre-session) | **COLLISION** — openevo-core-kernel-migration | `rfc-0013-openevo-core-kernel-migration` (unmerged) | — | Same number as the row above |
| 0014 | 2026 (pre-session) | evo-ed-assessment-targets-vocabulary | main | — | |
| 0015 | 2026 (pre-session) | competencybase-relocation | main | — | |
| 0016 | 2026-07-31 | computational-thinking-core-competencies | main | — | |
| 0017 | 2026-08-05 | **COLLISION** — critical-ai-literacy-competencies-and-measuredby-field | untracked file, working tree only (never committed) | — | Cited throughout competencybase's real merged `CRITICAL-AI-LITERACY` content despite never being committed anywhere |
| 0017 | 2026 (pre-session) | **COLLISION** — metarepresentation-sandbox-concepts | `rfc-0017-metarepresentation-concepts` (unmerged) | — | Same number as the row above, unrelated topic. Renumbered to RFC-0024 (below), 2026-10-03, since the row above is already cited in real merged content elsewhere and this one had sat untouched ~2 months — see that row. |
| 0018 | 2026 (pre-session) | framework-relations-and-basiskonzepte-coherence | main (merged 2026-10-21, PR #10) | — | RFC-0020 (below) avoided this number after finding the collision risk |
| 0019 | 2026 (pre-session) | lpm-epistemic-status | main | — | Added `epistemicStatus` as a required `oe:LPM` field; `examples/lpm.example.yaml` was never updated to match — real, still-open CI break, found 2026-10-21, unrelated to any PR merged that day |
| 0020 | 2026-08-24 | decentralized-causal-reasoning-competency | `decentralized-causal-reasoning-competency` (unmerged) | lab-manager-b6 | Phase 3 of the four-competency roadmap |
| 0021 | 2026-08-24 | openevo-foundational-competencies-legacy-migration | main (merged 2026-10-21, PR #9) | lab-manager-b6 | Phase 4 + 14-node legacy migration. Its branch also carried a stray 0017 proposal file (see row above) — harmless to merge since that collision had already been resolved by renumbering to 0024 (not yet merged itself) |
| 0022 | 2026-08-24T11:46:57Z | evolutionary-causal-reasoning-competency | (claimed, not yet a branch) | lab-manager-b6 | |
| 0023 | 2026-09-04 | **COLLISION** — openevo-content-anchor-vocabulary-migration | `rfc-0023-content-anchor-vocabulary-migration` (superseded, do not merge) | lab-manager | Claimed via a branch commit, never pushed to `main`'s ledger — `main`'s working tree had large unrelated in-flight uncommitted work at claim time, so the usual pull/append/push-to-main protocol was skipped and the reservation was invisible to this table until 2026-09-15. Superseded by the row below, which does the identical migration more completely — see that RFC's own "Prior draft" section. |
| 0023 | 2026-09-15T05:43:36Z | **COLLISION** — openevo-design-concept-content-anchors | `rfc-0023-openevo-design-concept-content-anchors` | lab-manager-57 | Same number as the row above, found via independent review the same day (not self-caught) — the exact race this ledger exists to prevent, recurring because the claim above never made it to `main`. This is the canonical draft going forward; the branch above should be deleted once this merges. |
| 0024 | 2026-10-03T07:28:20Z | metarepresentation-sandbox-concepts | main (proposal text merged 2026-11-23; concepts already live as slug ids) | lab-manager-fa | Resolves the 0017 collision above. Branch renamed to match 2026-10-03 (confirmed no open PR referenced the old name first). |
| 0025 | 2026-10-23T07:37:06Z | kmk-biologie-bildungsstandards-vocabularies | (claimed, not yet a branch) | openlpm-feedback-2026-10-23 | |
| 0026 | 2026-10-23T13:15:03Z | hanisch-eirdosh-primary-teacher-competencies-citations | (claimed, not yet a branch) | lab-manager-85 | |
| 0027 | 2026-10-24 | pedagogical-approaches-competency-linking | (claimed, not yet a branch) | lab-manager-bc | |
| 0028 | 2026-10-25T16:57:57Z | four-space-vocabulary-mapping-and-interdisciplinary-extension | `rfc-0028-four-space-vocabulary-mapping` | openlpm-flagship-2026-10-25 | |
| 0029 | 2026-11-18 | sandbox-concepts-in-alignments | `metacognition-frameworks-2026-11-18` (open PR) | lab-manager-metacog | Needed before alignment records can reference the framework vocabularies (sandbox concepts 39 to 70). |
| 0030 | 2026-11-25 | ecs-unit-sandbox-concepts | `ecs-sandbox-concepts-2026-11-25` (open PR) | lab-manager-44 | Claimed in the pull request, not by a push to main (a direct push needs Dustin's word) |
| 0031 | 2026-11-25 | ai-and-society-pathway-sandbox-concepts | `ai-pathway-sandbox-concepts-2026-11-25` (open PR) | lab-manager-44 | Eight sandbox concepts for the ECS unit AI and society pathway; RFC-0030 is the open ECS sandbox concepts PR. |
| 0032 | 2026-12-10 | environmental-conditions-sandbox-concept-and-selection-senses | `environmental-conditions-sandbox-2026-12-10` (open PR) | lab-manager-krier | Claimed in the pull request, not by a push to main (a direct push needs Dustin's word). One sandbox concept, plus a proposed clarification of the stable Selection concept that this RFC does not apply. |
| 0033 | 2026-12-16 | group-level-problems-sandbox-concepts | `ostrom-three-problems-concepts-2026-12-16` (open PR) | lab-manager-ostrom | Claimed in the pull request. A direct push to main needs Dustin's word, so none was made. Eight sandbox concepts for how groups decide and keep members aligned. |
| 0034 | 2026-12-16 | ngss-dimensions-and-group-problem-relations | `ngss-dimensions-and-group-problem-relations-2026-12-16` (open PR) | lab-manager-ostrom | Claimed in the pull request. A direct push to main needs Dustin's word, so none was made. RFC-0033 is claimed in an open pull request that is not yet merged. |
| 0035 | 2026-12-16 | collective-intelligence-and-causal-reasoning-sandbox-concepts | `collective-reasoning-concepts-2026-12-16` (open PR) | lab-manager-ostrom | Claimed in the pull request. A direct push to main needs Dustin's word, so none was made. Eight sandbox concepts. Stacked on RFC-0033. |
| 0036 | 2026-12-16 | layer-fields-and-relation-records | `layer-fields-and-relation-records-2026-12-16` (open PR) | lab-manager-ostrom | Claimed in the pull request. A direct push to main needs Dustin's word, so none was made. Layer fields and a relation record schema. Stacked on RFC-0035. |
| 0037 | 2026-12-17 | theme-model-sandbox-concepts | `theme-model-concepts-2026-12-17` (open PR) | lab-manager-komet | Claimed in the pull request. A direct push to main needs Dustin's word, so none was made. Twenty-seven sandbox concepts that the three-theme model for KoMet needs and the registry lacks (perspective-taking, empathy, moral circle, sentience, animal welfare, economic inequality, tipping point and others). |
| 0038 | 2026-12-18 | decentralized-self-group-agency-and-flexibility-sandbox-concepts | `decentralized-self-concepts-2026-12-18` (open PR) | lab-manager-ostrom | Claimed in the pull request. A direct push to main needs Dustin's word, so none was made. Four sandbox concepts around the Decentralized Self. |
| 0040 | 2026-12-30 | musicality-scientificality-sandbox-concepts | `music-science-concepts-2026-12-30` (open PR) | lab-manager-musicality | Claimed in the pull request. A direct push to main needs Dustin's word, so none was made. RFC-0039 is claimed in an open pull request. Four sandbox concepts. |
| 0041 | 2026-12-31 | beat-synchrony-and-vocal-learning-sandbox-concepts | `beat-and-vocal-learning-concepts-2026-12-31` (open PR) | lab-manager-beat-vocal | Claimed in the pull request. A direct push to main needs Dustin's word, so none was made. Two sandbox concepts that answer an open point of RFC-0040. |
| 0042 | 2026-12-31 | abilities-behind-science-sandbox-concepts | `abilities-behind-science-concepts-2026-12-31` (open PR) | lab-manager-science | Claimed in the pull request. A direct push to main needs Dustin's word, so none was made. RFC-0041 is claimed by a parallel session on music. Three sandbox concepts and links among existing ones. |
| 0044 | 2027-01-01 | computational-curriculum-studies-sandbox-vocabulary | `curriculum-studies-glossary-2027-01-01` (open PR) | lab-manager-openlpm-document | Claimed in the pull request. A direct push to main needs Dustin's word, so none was made. RFC-0039 and RFC-0043 are claimed in open pull requests. A new vocabulary with 37 sandbox concepts. |
