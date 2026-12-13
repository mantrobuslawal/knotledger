# Terminology Analysis

**Status:** Draft for review  
**Research stage:** As-is domain investigation — terminology reconciliation  
**Scope:** Nine project studies (PRJ-001–PRJ-009) and supplemental NASA reference (SRC-009).

## 1. Purpose

This document reconciles terminology discovered in [concept-inventory.md](concept-inventory.md). It identifies where terms express comparable domain meanings, where identical words have different meanings, and where related concepts must remain distinguishable.

It is a working vocabulary for subsequent conceptual domain modelling. It does not define KnotLedger's object types, software classes, attributes, relationship schema, storage structures, interfaces or mandatory project vocabulary.

## 2. Evidence and method

The input is the committed concept inventory (Git blob `86fdc58efaa8a462b85c9213a45113608850f821`), the nine [project analyses](../projects/) and the [NASA reference review](../projects/references/src-009-nasa.md). Each INV and ROL identifier refers to an entry in the inventory, including its original source references and evidence context. The project analyses record the limitations of the underlying source material. The working terms below are analyst interpretations, not newly observed source wording.

The inventory contains 197 combined distinct labels: 160 project-associated labels and 37 reference-only labels. The NASA guide contributes overlapping and additional terminology, but is not a tenth empirical project. All 197 labels and 83 role observations are addressed here.

### 2.1 Decision rules

- Compare meaning in context, not lexical resemblance alone.
- Consolidate only where an identifiable shared sense is supported; retain qualifiers and original labels for provenance.
- Split ambiguous or compound terms where their meanings differ; do not assert that every source records both as separate objects.
- Retain related but non-equivalent terms independently. Retention is provisional, not evidence of eligibility as a standalone conceptual object.
- Preserve observed, prescribed, inferred and reference-only evidence distinctions. An example of required practice is not proof that it was performed.
- Do not resolve uncertainty by imposing an assumed commercial, agile, open-source or KnotLedger-specific vocabulary.
- Count distinct sampled projects, not repeated mentions, documents, instances or NASA references; missing evidence does not signify absence from a project.

### 2.2 Mapping dispositions

| Disposition | Meaning |
|---|---|
| Consolidate | Proposed shared working terminology for a common contextual meaning. |
| Qualify / contextual | A related or narrower usage whose qualifier or context is important. |
| Split | Distinct meanings are present or a compound label combines distinguishable concepts. |
| Retain | No sufficiently supported equivalence established; preserve provisionally. |
| Reference only | Identified from NASA, without a matching project-associated label in the inventory. |
| Normalise wording | Minor wording change without a substantive semantic merger. |

A single working term may cover more than one source label, but must not be interpreted as a final conceptual class. Conversely, a split does not establish separate classes.

## 3. Semantic comparison decisions

The following decisions address the most consequential overlaps and ambiguities. The inventory IDs provide the source-level trace.

### T01 — Intended outcomes

**Inventory references:** INV-076, INV-077, INV-105.

**Working vocabulary:** Goal; intended outcome (in DEFRA); objective.

These describe desired results in their recorded contexts. Use Objective / goal as a shared working term for comparison, not as evidence of identical granularity or a hierarchy. Actual achieved outcomes, vision and non-goals remain distinct.

### T02 — Contract terminology

**Inventory references:** INV-040, INV-056, INV-041, INV-166, INV-191, INV-195, INV-091.

**Working vocabulary:** Contract / development agreement; obligation; statement of work; contract variation; warranty; licence / entitlement.

The agreements in PRJ-001–004 establish parties and obligations. A statement of work defines agreed work; a variation changes the agreement; an obligation is imposed by it. Licence/entitlement describes permission, not automatically the instrument granting it. Keep each separate.

### T03 — Requirements and specifications

**Inventory references:** INV-138, INV-060, INV-073, INV-102, INV-140, INV-162, INV-163, INV-074, INV-187, INV-025.

**Working vocabulary:** Requirement with qualified labels; requirements specification; change specification; specification item; functionality; user need; business rule.

PRJ-001 defines requirements individually; PRJ-007 expresses them as specialised specification items; PRJ-002 and PRJ-003 use requirements-bearing specifications; Nova uses a reviewed change proposal specification. A collection or proposal is not an individual requirement. Functionality, user needs and business rules may motivate or express requirements but are not automatically equivalent. Domain-level, functional and non-functional are meaningful source qualifiers, not yet classes.

### T04 — Evaluation terminology

**Inventory references:** INV-009, INV-010, INV-011, INV-044, INV-064, INV-013, INV-065, INV-045, INV-012, INV-079, INV-120, INV-118.

**Working vocabulary:** Assessment / evaluation criterion; assessment/evaluation score; criterion rating; assessment outcome; graduation criterion; progression condition.

SIMRS uses proposed numerical assessment scores; Craterstats scores alternatives; DEFRA rates standard criteria. Shared criterion meaning: a basis of judgement. Numerical scores, categorical ratings and results are distinguishable. Graduation measures and progression conditions may govern transitions; do not equate them with all evaluation criteria. Production readiness review is an activity.

### T05 — Decisions, approvals and acceptance

**Inventory references:** INV-001, INV-006, INV-007, INV-048, INV-078, INV-130, INV-131, INV-170.

**Working vocabulary:** Acceptance; approval; approval record; decision; governance decision; rationale; recommendation; tailoring decision.

A determination, authorisation and contractual acceptance have related but different effects. Evidence of approval is not the approval itself. A recommendation is not an approved decision; rationale explains a decision. Governance and tailoring qualifiers retain the decision context.

### T06 — Risk and treatment

**Inventory references:** INV-123, INV-149, INV-150, INV-099, INV-151, INV-080, INV-042.

**Working vocabulary:** Risk (project risk); mitigation; risk management information; hazard; corrective action.

Risks concern uncertain adverse consequences. The KEP combined heading includes the risk and its mitigation, not one concept by necessity. Mitigation describes treatment; SIMRS risk management information does not establish an independently recorded risk instance. Hazard and corrective action are not automatically risks.

### T07 — Change terminology

**Inventory references:** INV-026, INV-027, INV-028, INV-030, INV-031, INV-059, INV-127, INV-148, INV-191.

**Working vocabulary:** Change record; change request; pull request; code change; commit; documentation change; proposed change; revision; contract variation.

PRJ-003 contractual change request is not the Kubernetes repository pull request. A proposal does not establish an implemented change; a commit records a repository change, while revision denotes recorded evolution. Change records and contract variations retain their contexts. Do not infer merge/implementation or approval solely from a request.

### T08 — Time and delivery

**Inventory references:** INV-032, INV-098, INV-108, INV-110, INV-117, INV-135, INV-136, INV-137, INV-147, INV-158, INV-193, INV-090, INV-181, INV-085, INV-081.

**Working vocabulary:** Completion date; delivery milestone / release milestone; payment milestone; phase / service phase; process stage; release cycle / product release; version; review period; launch; transition; history.

A milestone can mark planned or actual achievement; payment is conditioned on contract events; release may mean a target cycle or a product release. Version identifies a state; it is not an event or date. A phase spans work; a period is a duration or interval. The source date, target date and recorded event time need not coincide. Do not invent timestamps, cardinalities or lifecycle states.

### T09 — Priority and requiredness

**Inventory references:** INV-113.

**Working vocabulary:** Requirement requiredness (PRJ-001); release-cycle priority (PRJ-005).

Mandatory/desirable distinguishes requiredness in the procurement specification; Nova prioritises a cycle’s work. Neither establishes a universal priority scale.

### T10 — Design, components and interfaces

**Inventory references:** INV-054, INV-171, INV-005, INV-100, INV-157, INV-159, INV-086, INV-087, INV-008, INV-055.

**Working vocabulary:** Design / technical design; application component; module; service component; shared component; interface; interface specification; architecture; design element.

The SIMRS proposed technical design and Craterstats design share a representation-of-solution sense, with different evidence maturity. Components/module labels carry different decomposition contexts; no structural equivalence yet. Interface and description of interface are not identical.

### T11 — Proposals, work and problems

**Inventory references:** INV-022, INV-063, INV-124, INV-125, INV-126, INV-127, INV-020, INV-016, INV-088, INV-180, INV-196, INV-114, INV-115, INV-111, INV-172.

**Working vocabulary:** Blueprint; enhancement; proposal; proposal metadata/status; proposed change; backlog; assignment; issue; tracking issue; work item; problem; problem report; policy proposal; tender response.

Nova blueprint tracks work; Kubernetes enhancement proposal records intent and tracking issue tracks readiness; commercial tenders respond to procurement; DEFRA policy proposals concern policy changes. These are related but not synonyms. Issue is not necessarily defect or problem, and metadata/status are descriptions of a proposal rather than proposals.

### T12 — Evidence and research

**Inventory references:** INV-066, INV-067, INV-142, INV-141, INV-143, INV-189, INV-190, INV-144, INV-072, INV-038, INV-070, INV-133.

**Working vocabulary:** Evidence; evidence tracking record; research finding / evidence; research activity; research gap; validation evidence; validation method; result; feedback; consultation response; external reference; reference.

A finding is a conclusion or observation; evidence supports a claim. A finding can serve as evidence in a context. A record or link locating evidence is distinct from the evidence. Method, activity and result remain separate. Feedback and consultation responses can inform work without being validated requirements.

### T13 — Testing and assurance

**Inventory references:** INV-173, INV-174, INV-175, INV-176, INV-177, INV-178, INV-179, INV-188, INV-192, INV-101.

**Working vocabulary:** Test artefact; test definition; test execution; test plan; test procedure; test result; test scenario; validation activity; verification activity; non-conformance.

A broad artefact label does not establish a specific test plan, definition, execution or result. PRJ-007 has defined tests; PRJ-008 has scenario and result evidence. NASA distinguishes verification and validation; do not assume project terminology follows that distinction or that a test proves both.

### T14 — Identity, relationships and configuration

**Inventory references:** INV-082, INV-092, INV-093, INV-134, INV-039, INV-018, INV-089, INV-004, INV-003, INV-034, INV-035, INV-053, INV-169, INV-153.

**Working vocabulary:** Identifier; link; link role; relationship; fingerprint; attribute; item type; applicability condition; applicability; configuration; configuration item; dependency (system dependency); schema constraint.

RTEMS links use roles to express meaning. A link record is not necessarily the semantic relationship itself; a fingerprint identifies content state rather than stable entity identity. System dependency is a qualified dependency concept; schema constraints and applicability expressions serve different purposes. Do not make configuration/customisation decisions here.

### T15 — Status, maturity and reporting

**Inventory references:** INV-095, INV-096, INV-167, INV-168, INV-015, INV-109.

**Working vocabulary:** Maturity; maturity stage; status; status report; asset register; performance measure.

A maturity stage is a contextual classification; status represents a state; a report or register assembles information about other things. A performance measure defines what is measured, not necessarily a measurement result. Retain reporting artefacts as observed, without making document headings object types.

### T16 — Scope and organisation

**Inventory references:** INV-121, INV-119, INV-154, INV-155, INV-156, INV-160, INV-152, INV-161, INV-046, INV-164, INV-183, INV-184, INV-122.

**Working vocabulary:** Project; programme / initiative; scope; scope position; service; software product; role; Special Interest Group; customer; sponsor; user; user group; project manager.

The DEFRA programme spans service areas; a project is not automatically the programme, a service, or the resulting software product. Named actor groups and roles can overlap (including user and customer) without being equivalent. Scope and scope position are distinct expressions of boundary.

### T17 — Representations and artefacts

**Inventory references:** INV-058, INV-062, INV-132, INV-197, INV-049, INV-057, INV-075, INV-029, INV-185, INV-051, INV-069, INV-129, INV-021.

**Working vocabulary:** Document; engineering record; record; work product; deliverable; distribution artefact; generated artefact; code; user guide; delivery plan; exit plan; qualification baseline; baseline.

A document or record can carry multiple concepts, a deliverable is an agreed output, a generated artefact arises from a derivation process, and a baseline identifies an established reference state. Preserve the observed terms; these are not all the same simply because they are stored in files.

### T18 — Conditions before and after behaviour

**Inventory reference:** INV-112.

**Working vocabulary:** Pre-condition; post-condition.

RTEMS records conditions in relation to specified behaviour. Conditions applying before and after that behaviour have different meanings even when documented together. Keep both senses; the underlying modelling of conditions is deferred.

## 4. Selected cross-project comparisons

The table compares selected meanings rather than merely matching labels. Counts refer to projects evidenced by the inventory rows shown, with the contextual interpretation in Section 3. They are lower-bound sample coverage under the stated interpretation, not counts of objects or a comprehensive frequency ranking. NASA is reported separately, where relevant.

| Comparable meaning | Evidence (inventory IDs) | Project IDs | Project coverage | Qualification |
|---|---|---|---:|---|
| Contract or development agreement | INV-040, INV-056 | PRJ-001, PRJ-002, PRJ-003, PRJ-004 | 4/9 | PRJ-001 agreement referenced; agreement terminology does not imply comparable contract structures. |
| Requirement (explicit generic label) | INV-138 | PRJ-001, PRJ-002, PRJ-004, PRJ-007, PRJ-008 | 5/9 | PRJ-003 specification contains functional expectations; not counted here as separately evidenced requirement records. |
| Objective / goal (intended outcome) | INV-076, INV-077, INV-105 | PRJ-006, PRJ-008, PRJ-009 | 3/9 | Excludes actual results; NASA also discusses objectives. |
| Criterion used as a basis of assessment/evaluation | INV-011, INV-064 | PRJ-001, PRJ-008, PRJ-009 | 3/9 | Different assessments; graduation criteria not counted in this comparison. NASA general criterion is supplemental. |
| Score from criterion evaluation | INV-013, INV-065 | PRJ-001, PRJ-008 | 2/9 | SIMRS scores prescribed; Craterstats scores recorded. DEFRA categorical ratings excluded. |
| Potential adverse consequence (risk) | INV-123, INV-149, INV-150 | PRJ-002, PRJ-006, PRJ-008, PRJ-009 | 4/9 | SIMRS risk management information excluded; NASA risk reference supplemental. |
| Dependency (including system dependency) | INV-053, INV-169 | PRJ-002, PRJ-005, PRJ-006 | 3/9 | Different dependency targets; no uniform dependency semantics presumed. |
| Design representation | INV-054, INV-171 | PRJ-001, PRJ-008 | 2/9 | Proposed vs documented design; not evidence of implementation. |
| Recorded revision | INV-148 | PRJ-005, PRJ-007 | 2/9 | Evolution of specification/implementation, not all changes or versions. |
| Milestone (original inventory label) | INV-098 | PRJ-001, PRJ-004, PRJ-006, PRJ-008 | 4/9 | Related usages; not asserted to mean the same event type. PRJ-003 payment milestone separately recorded. |
| Product release (clear version/product sense) | INV-135 | PRJ-006, PRJ-008 | 2/9 | Nova also has release terminology, but cycle/target context is distinguished here. |
| Contractual change request | INV-027 | PRJ-003 | 1/9 | Kubernetes pull request excluded; HFEA contract variation is separately evidenced. |
| Repository pull request | INV-028 | PRJ-006 | 1/9 | The inventory also records Nova code changes and commits, not counted as pull requests. |

These are deliberately selected comparisons. No prevalence threshold determines whether a term belongs in the eventual domain model. A relatively uncommon concept such as a statement of work may be important to an end-to-end knowledge system.

## 5. Complete label reconciliation

Original labels and project evidence remain accessible through the inventory identifiers. The project column gives original label occurrences, not counts for proposed shared meanings. A dash in the decision column means no specific equivalence was established in Section 3; the original label is retained for further analysis.

| Inventory ID | Original label | Working term(s) | Disposition | Project count | Decision |
|---|---|---|---|---:|---|
| INV-001 | Acceptance | Acceptance | Retain | 2 | T05 |
| INV-002 | Alternative | Alternative | Retain | 3 | — |
| INV-003 | Applicability | Applicability | Reference only | 0 | T14 |
| INV-004 | Applicability condition | Applicability condition | Retain | 1 | T14 |
| INV-005 | Application component | Application component | Retain | 1 | T10 |
| INV-006 | Approval | Approval | Retain | 3 | T05 |
| INV-007 | Approval record | Approval record | Retain | 1 | T05 |
| INV-008 | Architecture | Architecture | Reference only | 0 | T10 |
| INV-009 | Assessment | Assessment | Retain | 1 | T04 |
| INV-010 | Assessment area | Assessment area | Retain | 1 | T04 |
| INV-011 | Assessment criterion | Criterion (assessment) | Qualify | 1 | T04 |
| INV-012 | Assessment outcome | Assessment outcome | Retain | 1 | T04 |
| INV-013 | Assessment score | Score (assessment) | Qualify | 1 | T04 |
| INV-014 | Asset | Asset | Retain | 1 | — |
| INV-015 | Asset register | Asset register | Retain | 1 | T15 |
| INV-016 | Assignment | Assignment | Retain | 1 | T11 |
| INV-017 | Assumption | Assumption | Retain | 1 | — |
| INV-018 | Attribute | Attribute | Retain | 1 | T14 |
| INV-019 | Authority | Authority | Reference only | 0 | — |
| INV-020 | Backlog | Backlog | Retain | 1 | T11 |
| INV-021 | Baseline | Baseline | Reference only | 0 | T17 |
| INV-022 | Blueprint | Blueprint | Retain | 1 | T11 |
| INV-023 | Business driver | Business driver | Retain | 1 | — |
| INV-024 | Business process | Business process | Retain | 1 | — |
| INV-025 | Business rule | Business rule | Retain | 1 | T03 |
| INV-026 | Change record | Change record | Retain | 1 | T07 |
| INV-027 | Change request | Change request | Retain | 1 | T07 |
| INV-028 | Change request / pull request | Pull request (repository change proposal) | Split from contractual change request | 1 | T07 |
| INV-029 | Code | Code | Reference only | 0 | T17 |
| INV-030 | Code change | Code change | Retain | 1 | T07 |
| INV-031 | Commit | Commit | Retain | 1 | T07 |
| INV-032 | Completion date | Completion date | Retain | 1 | T08 |
| INV-033 | Confidential information | Confidential information | Retain | 1 | — |
| INV-034 | Configuration | Configuration | Reference only | 0 | T14 |
| INV-035 | Configuration item | Configuration item | Reference only | 0 | T14 |
| INV-036 | Constraint | Constraint | Retain | 1 | — |
| INV-037 | Consultation | Consultation | Retain | 1 | — |
| INV-038 | Consultation response | Consultation response | Retain | 1 | T12 |
| INV-039 | Content fingerprint | Content fingerprint | Retain | 1 | T14 |
| INV-040 | Contract | Contract / agreement | Consolidate | 2 | T02 |
| INV-041 | Contractual obligation | Contractual obligation | Retain | 1 | T02 |
| INV-042 | Corrective action | Corrective action | Reference only | 0 | T06 |
| INV-043 | Cost | Cost | Retain | 1 | — |
| INV-044 | Criterion | Criterion (general) | Reference only | 0 | T04 |
| INV-045 | Criterion rating | Criterion rating | Retain | 1 | T04 |
| INV-046 | Customer | Customer | Reference only | 0 | T16 |
| INV-047 | Customer input | Customer input | Retain | 1 | — |
| INV-048 | Decision | Decision | Retain | 1 | T05 |
| INV-049 | Deliverable | Deliverable | Retain | 1 | T17 |
| INV-050 | Delivery activity | Delivery activity | Retain | 1 | — |
| INV-051 | Delivery plan | Delivery plan | Retain | 1 | T17 |
| INV-052 | Demonstration | Demonstration | Retain | 1 | — |
| INV-053 | Dependency | Dependency | Retain | 2 | T14 |
| INV-054 | Design | Design | Consolidate | 1 | T10 |
| INV-055 | Design element | Design element | Reference only | 0 | T10 |
| INV-056 | Development agreement | Contract / agreement (development agreement) | Consolidate | 2 | T02 |
| INV-057 | Distribution artefact | Distribution artefact | Retain | 1 | T17 |
| INV-058 | Document | Document | Reference only | 0 | T17 |
| INV-059 | Documentation change | Documentation change | Retain | 1 | T07 |
| INV-060 | Domain-level requirement | Requirement (domain-level) | Qualify | 1 | T03 |
| INV-061 | Effort estimate | Effort estimate | Retain | 1 | — |
| INV-062 | Engineering record | Engineering record | Retain | 1 | T17 |
| INV-063 | Enhancement | Enhancement | Retain | 1 | T11 |
| INV-064 | Evaluation criterion | Criterion (evaluation) | Qualify | 2 | T04 |
| INV-065 | Evaluation score | Score (evaluation) | Qualify | 1 | T04 |
| INV-066 | Evidence | Evidence | Reference only | 0 | T12 |
| INV-067 | Evidence tracking record | Evidence tracking record | Retain | 1 | T12 |
| INV-068 | Existing system | Existing system | Retain | 1 | — |
| INV-069 | Exit plan | Exit plan | Retain | 1 | T17 |
| INV-070 | External reference | External reference | Retain | 1 | T12 |
| INV-071 | Feature gate | Feature gate | Retain | 1 | — |
| INV-072 | Feedback | Feedback | Retain | 1 | T12 |
| INV-073 | Functional requirement | Requirement (functional) | Qualify | 2 | T03 |
| INV-074 | Functionality | Functionality | Retain | 1 | T03 |
| INV-075 | Generated artefact | Generated artefact | Retain | 1 | T17 |
| INV-076 | Goal | Objective / goal | Consolidate | 1 | T01 |
| INV-077 | Goal / outcome | Objective / goal (intended outcome only) | Contextual | 1 | T01 |
| INV-078 | Governance decision | Decision (governance) | Qualify | 1 | T05 |
| INV-079 | Graduation criterion | Graduation criterion | Retain | 1 | T04 |
| INV-080 | Hazard | Hazard | Reference only | 0 | T06 |
| INV-081 | History | History | Reference only | 0 | T08 |
| INV-082 | Identifier | Identifier | Retain | 1 | T14 |
| INV-083 | Impact | Impact | Retain | 1 | — |
| INV-084 | Impact assessment | Impact assessment | Reference only | 0 | — |
| INV-085 | Implementation history | Implementation history | Retain | 1 | T08 |
| INV-086 | Interface | Interface | Reference only | 0 | T10 |
| INV-087 | Interface specification | Interface specification | Retain | 2 | T10 |
| INV-088 | Issue | Issue | Retain | 1 | T11 |
| INV-089 | Item type | Item type | Retain | 1 | T14 |
| INV-090 | Launch | Launch | Retain | 1 | T08 |
| INV-091 | Licence / use entitlement | Licence / use entitlement (permission) | Qualify | 1 | T02 |
| INV-092 | Link | Link | Retain | 1 | T14 |
| INV-093 | Link role | Link role | Retain | 1 | T14 |
| INV-094 | Material deficiency | Material deficiency | Retain | 1 | — |
| INV-095 | Maturity | Maturity | Reference only | 0 | T15 |
| INV-096 | Maturity stage | Maturity stage | Retain | 1 | T15 |
| INV-097 | Method | Method | Reference only | 0 | — |
| INV-098 | Milestone | Delivery milestone; release-target milestone (P006) | Qualify | 4 | T08 |
| INV-099 | Mitigation | Mitigation | Retain | 1 | T06 |
| INV-100 | Module | Module | Retain | 1 | T10 |
| INV-101 | Non-conformance | Non-conformance | Reference only | 0 | T13 |
| INV-102 | Non-functional requirement | Requirement (non-functional) | Qualify | 2 | T03 |
| INV-103 | Non-goal | Non-goal | Retain | 1 | — |
| INV-104 | Notice | Notice | Retain | 1 | — |
| INV-105 | Objective | Objective / goal | Consolidate | 1 | T01 |
| INV-106 | Obsolescence | Obsolescence | Retain | 1 | — |
| INV-107 | Payment | Payment | Retain | 1 | — |
| INV-108 | Payment milestone | Payment milestone | Qualify | 1 | T08 |
| INV-109 | Performance measure | Performance measure | Retain | 1 | T15 |
| INV-110 | Phase | Phase | Reference only | 0 | T08 |
| INV-111 | Policy proposal | Policy proposal | Retain | 1 | T11 |
| INV-112 | Pre-condition / post-condition | Pre-condition; post-condition | Split | 1 | T18 |
| INV-113 | Priority | Requirement requiredness (P001); release-cycle priority (P005) | Split | 2 | T09 |
| INV-114 | Problem | Problem | Retain | 3 | T11 |
| INV-115 | Problem report | Problem report | Reference only | 0 | T11 |
| INV-116 | Procedure | Procedure | Reference only | 0 | — |
| INV-117 | Process stage | Process stage | Retain | 1 | T08 |
| INV-118 | Production readiness review | Production readiness review | Retain | 1 | T04 |
| INV-119 | Programme / initiative | Programme / initiative (wider undertaking) | Qualify | 1 | T16 |
| INV-120 | Progression condition | Progression condition | Retain | 1 | T04 |
| INV-121 | Project | Project | Retain | 5 | T16 |
| INV-122 | Project manager | Project manager | Reference only | 0 | T16 |
| INV-123 | Project risk | Risk (project) | Qualify | 1 | T06 |
| INV-124 | Proposal | Proposal | Retain | 1 | T11 |
| INV-125 | Proposal metadata | Proposal metadata | Retain | 1 | T11 |
| INV-126 | Proposal status | Proposal status | Retain | 1 | T11 |
| INV-127 | Proposed change | Proposed change | Retain | 1 | T07, T11 |
| INV-128 | Prototype | Prototype | Retain | 2 | — |
| INV-129 | Qualification baseline | Qualification baseline | Retain | 1 | T17 |
| INV-130 | Rationale | Rationale | Retain | 1 | T05 |
| INV-131 | Recommendation | Recommendation | Retain | 1 | T05 |
| INV-132 | Record | Record | Reference only | 0 | T17 |
| INV-133 | Reference | Reference (specification context) | Qualify | 1 | T12 |
| INV-134 | Relationship | Relationship | Reference only | 0 | T14 |
| INV-135 | Release | Release cycle / target (P005); product release (P006/P008) | Split | 3 | T08 |
| INV-136 | Release announcement | Release announcement | Retain | 1 | T08 |
| INV-137 | Release note | Release note | Retain | 1 | T08 |
| INV-138 | Requirement | Requirement | Retain | 5 | T03 |
| INV-139 | Requirement source | Requirement source | Reference only | 0 | — |
| INV-140 | Requirement specification | Requirements specification | Normalise wording | 1 | T03 |
| INV-141 | Research activity | Research activity | Retain | 1 | T12 |
| INV-142 | Research finding / evidence | Research finding; evidence in a supporting role | Split | 1 | T12 |
| INV-143 | Research gap | Research gap | Retain | 1 | T12 |
| INV-144 | Result | Result | Reference only | 0 | T12 |
| INV-145 | Retrospective | Retrospective | Retain | 1 | — |
| INV-146 | Review | Review | Retain | 1 | — |
| INV-147 | Review period | Review period | Retain | 1 | T08 |
| INV-148 | Revision | Revision | Retain | 2 | T07 |
| INV-149 | Risk | Risk | Retain | 2 | T06 |
| INV-150 | Risk / mitigation | Risk; mitigation | Split | 1 | T06 |
| INV-151 | Risk management information | Risk management information | Retain | 1 | T06 |
| INV-152 | Role | Role | Reference only | 0 | T16 |
| INV-153 | Schema constraint | Schema constraint | Retain | 1 | T14 |
| INV-154 | Scope | Scope | Retain | 1 | T16 |
| INV-155 | Scope position | Scope position | Retain | 1 | T16 |
| INV-156 | Service | Service | Retain | 1 | T16 |
| INV-157 | Service component | Service component | Retain | 1 | T10 |
| INV-158 | Service phase | Phase (service delivery) | Qualify | 1 | T08 |
| INV-159 | Shared component | Shared component | Retain | 1 | T10 |
| INV-160 | Software product | Software product | Reference only | 0 | T16 |
| INV-161 | Special Interest Group | Special Interest Group | Retain | 1 | T16 |
| INV-162 | Specification | Requirements-bearing specification (P002/P003); proposed-change specification (P005) | Split | 3 | T03 |
| INV-163 | Specification item | Specification item | Retain | 1 | T03 |
| INV-164 | Sponsor | Sponsor | Retain | 1 | T16 |
| INV-165 | Standard | Standard | Retain | 2 | — |
| INV-166 | Statement of work | Statement of work | Retain | 1 | T02 |
| INV-167 | Status | Status | Reference only | 0 | T15 |
| INV-168 | Status report | Status report | Retain | 1 | T15 |
| INV-169 | System dependency | Dependency (system) | Qualify | 1 | T14 |
| INV-170 | Tailoring decision | Decision (tailoring) | Reference only | 0 | T05 |
| INV-171 | Technical design | Design (technical solution) | Qualify | 1 | T10 |
| INV-172 | Tender response | Tender response | Retain | 1 | T11 |
| INV-173 | Test artefact | Test artefact | Retain | 2 | T13 |
| INV-174 | Test definition | Test definition | Retain | 1 | T13 |
| INV-175 | Test execution | Test execution | Reference only | 0 | T13 |
| INV-176 | Test plan | Test plan | Retain | 2 | T13 |
| INV-177 | Test procedure | Test procedure | Reference only | 0 | T13 |
| INV-178 | Test result | Test result | Retain | 1 | T13 |
| INV-179 | Test scenario | Test scenario | Retain | 2 | T13 |
| INV-180 | Tracking issue | Issue (tracking purpose) | Qualify | 1 | T11 |
| INV-181 | Transition | Transition | Retain | 1 | T08 |
| INV-182 | Use case | Use case | Retain | 1 | — |
| INV-183 | User | User | Retain | 1 | T16 |
| INV-184 | User group | User group | Retain | 1 | T16 |
| INV-185 | User guide | User guide | Retain | 1 | T17 |
| INV-186 | User journey | User journey | Retain | 1 | — |
| INV-187 | User need | User need | Retain | 1 | T03 |
| INV-188 | Validation activity | Validation activity | Reference only | 0 | T13 |
| INV-189 | Validation evidence | Validation evidence | Retain | 1 | T12 |
| INV-190 | Validation method | Validation method | Retain | 1 | T12 |
| INV-191 | Variation | Contract variation | Qualify | 1 | T02, T07 |
| INV-192 | Verification activity | Verification activity | Reference only | 0 | T13 |
| INV-193 | Version | Version | Retain | 1 | T08 |
| INV-194 | Vision | Vision | Retain | 1 | — |
| INV-195 | Warranty | Warranty | Retain | 1 | T02 |
| INV-196 | Work item | Work item | Retain | 1 | T11 |
| INV-197 | Work product | Work product | Reference only | 0 | T17 |

## 6. Actor and role terminology

The role inventory uses named persons or organisations, organisational units, responsibilities and automation actors. These are not interchangeable categories. Working role phrases below describe the responsibility evidenced in each case; they do not rename or merge actor identities, establish exclusive roles, or define software user roles or permissions. A named organisation may perform multiple responsibilities. Tool actors are not human stakeholders. Original descriptions and evidence (including inferred roles) remain in the inventory.

| Role ID | Evidence context | Original label | Working responsibility / role |
|---|---|---|---|
| ROL-001 | PRJ-001 | ONR | Customer organisation |
| ROL-002 | PRJ-001 | Tender applicant | Prospective supplier |
| ROL-003 | PRJ-001 | Selected supplier | Contracted supplier |
| ROL-004 | PRJ-001 | Supplier partner | Supplier partner |
| ROL-005 | PRJ-001 | Tender response contact | Procurement contact |
| ROL-006 | PRJ-001 | ONR personnel | Intended user / requirements participant |
| ROL-007 | PRJ-001 | ONR procurement assessment personnel | Procurement assessor (inferred) |
| ROL-008 | PRJ-002 | HFEA | Customer organisation |
| ROL-009 | PRJ-002 | Ceox Services Ltd | Contracted delivery partner |
| ROL-010 | PRJ-002 | DHSC commercial team | Procurement support team |
| ROL-011 | PRJ-002 | HFEA business departments | Business domain representative |
| ROL-012 | PRJ-002 | HFEA IT team | IT support team |
| ROL-013 | PRJ-002 | Authority members | Governance member |
| ROL-014 | PRJ-002 | Programme Board | Programme governance body |
| ROL-015 | PRJ-002 | Audit and Governance Committee | Governance oversight body |
| ROL-016 | PRJ-002 | Authorised representatives | Authorised representative |
| ROL-017 | PRJ-002 | Exit managers | Exit manager |
| ROL-018 | PRJ-003 | Buyer | Customer / buyer |
| ROL-019 | PRJ-003 | Developer | Contracted developer |
| ROL-020 | PRJ-003 | Developer personnel | Engineering contributor |
| ROL-021 | PRJ-003 | Buyer management | Customer management |
| ROL-022 | PRJ-003 | Buyer personnel | Intended user / training recipient |
| ROL-023 | PRJ-004 | Luvulis Corporation | Customer organisation |
| ROL-024 | PRJ-004 | Centuno Company Limited | Contracted developer |
| ROL-025 | PRJ-004 | Customer management | Customer management |
| ROL-026 | PRJ-004 | Third-party service providers | External service provider |
| ROL-027 | PRJ-005 | Community / project team | Project team / community |
| ROL-028 | PRJ-005 | Specification author | Specification author |
| ROL-029 | PRJ-005 | Specification core reviewer | Specification reviewer / approver |
| ROL-030 | PRJ-005 | Primary assignee | Implementation assignee |
| ROL-031 | PRJ-005 | Other contributor | Implementation contributor |
| ROL-032 | PRJ-005 | Feature liaison | Feature liaison |
| ROL-033 | PRJ-005 | Nova maintainer | Maintainer |
| ROL-034 | PRJ-005 | Operator / cloud administrator | Operator / administrator |
| ROL-035 | PRJ-005 | External project contributor | External contributor |
| ROL-036 | PRJ-006 | Sponsoring SIG | Sponsoring group |
| ROL-037 | PRJ-006 | Owning SIG | Owning group |
| ROL-038 | PRJ-006 | Participating SIG | Participating group |
| ROL-039 | PRJ-006 | Author / contributor | Proposal / implementation contributor |
| ROL-040 | PRJ-006 | Reviewer | Reviewer |
| ROL-041 | PRJ-006 | Approver | Approver |
| ROL-042 | PRJ-006 | Production readiness reviewer | Readiness reviewer |
| ROL-043 | PRJ-006 | Enhancement / release lead | Enhancement / release lead |
| ROL-044 | PRJ-006 | Documentation contributor | Documentation contributor |
| ROL-045 | PRJ-006 | Automation bot | Automation actor |
| ROL-046 | PRJ-007 | RTEMS user | User / downstream requirement adopter |
| ROL-047 | PRJ-007 | RTEMS developer | Developer |
| ROL-048 | PRJ-007 | Maintainer | Maintainer / reviewer |
| ROL-049 | PRJ-007 | Independent reviewer | Independent reviewer |
| ROL-050 | PRJ-007 | Qualification contributor / consultant | Qualification contributor |
| ROL-051 | PRJ-007 | Independent verification authority | Independent verification authority |
| ROL-052 | PRJ-007 | Specification tooling | Specification tooling (automation actor) |
| ROL-053 | PRJ-008 | Project sponsor | Sponsor |
| ROL-054 | PRJ-008 | Team lead | Team lead |
| ROL-055 | PRJ-008 | Customer communicator | Customer communicator |
| ROL-056 | PRJ-008 | Architect | Architect |
| ROL-057 | PRJ-008 | Release manager | Release manager |
| ROL-058 | PRJ-008 | Recorder | Recorder |
| ROL-059 | PRJ-008 | Faculty mentor | Mentor |
| ROL-060 | PRJ-008 | Capstone faculty | Project oversight body |
| ROL-061 | PRJ-008 | Developer / tester | Developer / tester |
| ROL-062 | PRJ-008 | Astrogeologist / external contributor | External evaluator / contributor |
| ROL-063 | PRJ-009 | Policy team | Policy team |
| ROL-064 | PRJ-009 | Consultation respondent | Consultation respondent |
| ROL-065 | PRJ-009 | Service delivery team | Service delivery team |
| ROL-066 | PRJ-009 | Researcher / designer | Researcher / designer |
| ROL-067 | PRJ-009 | Technical team | Technical team |
| ROL-068 | PRJ-009 | Software supplier | Software supplier |
| ROL-069 | PRJ-009 | Waste operator | Operator / service user |
| ROL-070 | PRJ-009 | Regulator | Regulator / information consumer |
| ROL-071 | PRJ-009 | Related service team | Related service team |
| ROL-072 | PRJ-009 | Assessment panel | Assessment panel |
| ROL-073 | PRJ-009 | Spend control authority | Financial approval authority |
| ROL-074 | PRJ-009 | GOV.UK content team | Publication content team |
| ROL-075 | SRC-009 | Project manager | Project manager |
| ROL-076 | SRC-009 | Customer / acquirer | Customer / acquirer |
| ROL-077 | SRC-009 | Originator | Change / problem originator |
| ROL-078 | SRC-009 | Engineering team | Engineering team |
| ROL-079 | SRC-009 | Authorising authority | Authorising authority |
| ROL-080 | SRC-009 | Assigned investigator / implementer | Investigator / implementer |
| ROL-081 | SRC-009 | Tester | Tester |
| ROL-082 | SRC-009 | Assurance personnel | Assurance personnel |
| ROL-083 | SRC-009 | Technical authorities / reviewers | Technical authority / reviewer |

### 6.1 Distinctions to preserve

- Customer, sponsor, user, operator, supplier and regulator may be the same actor in a particular context, but describe different interests or responsibilities. Customer/buyer/acquirer wording shares a commissioning or acquisition sense only where the evidence supports it.
- Author, contributor, implementer, reviewer and approver describe different participation; review does not necessarily confer approval authority. Independent review adds an independence condition. Maintainers may perform several of these roles.
- A lead may coordinate work without owning all technical decisions. In Kubernetes, sponsoring, owning and participating SIGs express different responsibilities; the SIG itself is an organisational group.
- The automation bot and specification tooling perform documented workflow operations; they must not be interpreted as persons, organisations or authorised human decision-makers.

## 7. Implications and follow-up

The terminology decisions support the next as-is analysis without prematurely prescribing the to-be solution.

| Observation | Follow-up |
|---|---|
| Time is present in dates, review periods, milestones, releases, revisions and histories. | Examine temporal meanings (planned, actual, effective, recorded, start/end time, and deadline) in context when analysing concepts and relationships. Do not assume every concept has all these temporal properties. |
| Documents, records, reports and registers may contain, organise or reference underlying engineering knowledge. | Distinguish knowledge from its representation and investigate what is independently identifiable before deciding how it is grouped for views. |
| Requirements, change proposals, work items, code changes, commits, test definitions and results have distinguishable meanings. | Investigate evidenced end-to-end associations, direction and missing links, not hypothetical universal traceability. |
| Contracts, obligations, statements of work, variations and acceptance have formal meaning. | Preserve their distinction and investigate how they constrain or relate to engineering work. Do not assume every project is contractual or infer that a referenced contract was fully available. |
| Search by meaning or description rather than identifier, report configuration, custom object extensions and retrospective GraphKeeper analysis were raised in the research review. | Preserve as subsequent to-be investigation topics; do not treat them as empirically observed as-is objects or preselected solutions. |
| NASA supplements terminology not encountered explicitly in the nine case inventories. | Retain the 37 reference-only labels and revisit supplemental inventory follow-ups separately; do not inflate project counts or silently convert guide recommendations into project evidence. |

## 8. Limitations and review

The project studies are based on available artefacts rather than comprehensive repository access or stakeholder interviews. Evidence from a prescribed template is not equivalent to a completed activity. Sources may use broad terms differently from the working interpretations; ambiguity remains particularly around milestone, release, specification, evidence, and the scope of general concepts such as record or artefact. This reconciliation is reversible and retains source labels rather than replacing them.

The inventory's supplemental follow-up items remain open. No conceptual hierarchy, relationship multiplicity, ownership model, attribute set, class design or software implementation is established here.

Following review, the next proposed step is conceptual classification: identify candidate domain concepts, distinguish potentially independent concepts from descriptions, roles, states, events and representations, and retain outstanding uncertainty. Classification is not a software class design exercise.

