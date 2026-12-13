# Domain Research Review Notes

## 1. Purpose

This document records observations and agreed considerations arising from the review of the nine project investigations and the supplementary NASA Software Engineering and Assurance Handbook reference review.

Its purpose is to preserve these considerations for subsequent analysis and requirements engineering without prematurely establishing the KnotLedger domain model, product requirements or architecture.

## 2. Review Context

The review covered PRJ-001 to PRJ-009 and SRC-009. All ten investigation and reference review documents were reviewed by the project owner, with no outstanding clarification questions raised.

Different projects exhibit different approaches to capturing, managing and communicating engineering knowledge. Technical and non-technical participants may use different artefacts, terminology and working practices while addressing similar engineering concerns. Traceability and consistency challenges recur within the sampled evidence, although their extent and nature vary.

The review does not establish that every project experiences the same challenges or that every concept identified is universally applicable.

## 3. Review Observations

| ID | Subject | Observation | Agreed consideration |
|---|---|---|---|
| REV-001 | Temporal characteristics | Engineering knowledge and activities have temporal characteristics, including timestamps, deadlines, effective dates and historical changes. | Investigate the meaning and applicability of temporal information during lifecycle analysis. Distinguish when an event occurred, when information was recorded, when it became applicable and when an activity is expected to occur. |
| REV-002 | Domain concepts and presentation | Different artefacts may contain or represent the same underlying engineering knowledge. | Focus on common domain concepts rather than using document structures as the basis of the conceptual model. Preserve the distinction between underlying knowledge, authoritative records and representations used for reporting. |
| REV-003 | End-to-end traceability | Traditional engineering concepts must be considered in relation to implementation and verification evidence. | Investigate relationships between objectives, requirements, design, work items, commits, test artefacts, results and releases. Distinguish implementation, verification, work completion, merge and release events. |
| REV-004 | Contractual knowledge | Contracts and statements of work can contain authoritative obligations, deliverables and acceptance conditions. | Investigate contractual concepts and their relationships to project and engineering knowledge. Consider the identity and provenance of authoritative records. Representation of or references to original files remain later design considerations. |
| REV-005 | Knowledge discovery | Users may need to discover relevant engineering knowledge without knowing a specific identifier or the exact terminology used to describe it. | Consider identity lookup, structured queries, textual retrieval, relevance ranking, semantic search and relationship traversal during future product requirements and technical investigation. |
| REV-006 | Retrospective project onboarding | Established projects may contain valuable engineering knowledge despite not having been structured for KnotLedger. | Retain retrospective onboarding as a long-term GraphKeeper use case: examine existing repositories, discover and classify knowledge, propose relationships, enable human review and prepare suitable knowledge for use in KnotLedger. |

## 4. Additional Considerations

### 4.1 Temporal Information

Candidate temporal characteristics include creation, modification, approval, effective and expiry dates, deadlines, completion and verification timestamps.

Not every domain concept is expected to possess each characteristic. Temporal semantics and applicable multiplicities remain subject to analysis.

### 4.2 Reporting and Representation

The reporting capabilities of Google Ads and Microsoft Advertising provide a useful analogy: users select and organise dimensions and measures to produce views of underlying information.

For KnotLedger, candidate considerations include selecting relevant engineering knowledge, filtering and grouping it, traversing relationships, deriving measures and presenting information in different reporting contexts.

This is an illustrative analogy, not a commitment to a particular interface, reporting implementation or data model. Documents that are themselves authoritative records must retain their identity and provenance.

### 4.3 Search and Discovery

The following resources have been identified for future investigation:

- [Relevant Search](https://www.manning.com/books/relevant-search) — Doug Turnbull and John Berryman.
- [AI-Powered Search](https://www.manning.com/books/ai-powered-search) — Trey Grainger, Doug Turnbull and Max Irwin.

These are prospective technical study resources, not reviewed evidence for the current as-is investigation. No search technology or architectural approach has been selected.

### 4.4 Retrospective Project Onboarding

An illustrative future scenario is to select an established open-source project, clone its repository, use GraphKeeper to identify candidate engineering knowledge and relationships, review the extracted and inferred information, and make the validated knowledge available to KnotLedger.

The process should distinguish:

- Explicitly documented knowledge.
- Mechanically extracted facts.
- Inferred concepts and relationships.
- Conflicting information.
- Missing or unavailable knowledge.

Inferences should not be presented as established requirements, historical decisions or verified facts without supporting evidence. Where project information resides outside the cloned repository, additional authorised evidence sources may be necessary.

Retrospective onboarding remains a prospective GraphKeeper capability rather than an approved expansion of the current KnotLedger delivery scope.

## 5. Disposition

| Review observation | Subsequent analysis or activity |
|---|---|
| REV-001 | Lifecycle analysis |
| REV-002 | Concept inventory, terminology and concept classification |
| REV-003 | Concept inventory and relationship analysis |
| REV-004 | Concept inventory, concept classification and relationship analysis |
| REV-005 | Future KnotLedger requirements engineering and technical investigation |
| REV-006 | Future GraphKeeper requirements engineering and technical investigation |

The agreed immediate next step is the cross-project concept inventory.

The nine project investigations remain the basis for project comparison. SRC-009 remains supplementary prescriptive guidance and must not be treated as a tenth project when assessing concept frequency.

These notes do not alter the approved project objectives, scope, existing research findings or architecture. Candidate concepts, relationships, attributes and capabilities remain subject to the appropriate subsequent analysis and approval.
