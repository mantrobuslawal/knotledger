# Cross-Project Concept Inventory

## 1. Purpose

This document establishes an initial inventory of candidate domain concepts and information elements identified during the KnotLedger as-is research investigation. It supports ROBJ-001 and ROBJ-007 and provides the input to subsequent terminology, classification, relationship and lifecycle analysis.

It is an inventory of recorded analytical candidates, not an approved conceptual domain model, a list of software classes or a proposed KnotLedger schema.

## 2. Evidence and Method

The inventory uses the committed investigation records at KnotLedger repository revision `a3e42c71108dcb1937b810c72d40a55f13963f94` (2026-12-13). Source identifiers resolve through the [source register](../source-register.md). The analysis follows the [research methodology](../methodology.md) and [research review notes](../research-review-notes.md).

| Investigation | Candidate entries in Section 5 | Actor / role entries in Section 6 |
|---|---:|---:|
| [PRJ-001 — SIMRS](../projects/prj-001-simrs.md) | 16 | 7 |
| [PRJ-002 — HFEA Transformation Project](../projects/prj-002-hfea.md) | 18 | 10 |
| [PRJ-003 — Restaurant Software Development](../projects/prj-003-restaurant-software.md) | 11 | 5 |
| [PRJ-004 — Luvulis Currency Conversion Service](../projects/prj-004-luvulis.md) | 18 | 4 |
| [PRJ-005 — OpenStack Nova](../projects/prj-005-nova.md) | 23 | 9 |
| [PRJ-006 — Kubernetes](../projects/prj-006-kubernetes.md) | 25 | 10 |
| [PRJ-007 — RTEMS](../projects/prj-007-rtems.md) | 25 | 7 |
| [PRJ-008 — Craterstats](../projects/prj-008-craterstats.md) | 26 | 10 |
| [PRJ-009 — DEFRA Digital Waste Tracking](../projects/prj-009-digital-waste-tracking.md) | 35 | 12 |
| **Project subtotal** | **197** | **74** |
| [SRC-009 — NASA reference](../projects/references/src-009-nasa.md) | 54 | 9 |

### 2.1 Extraction and comparison rules

1. Extract every entry in the nine project investigations' Section 5 concept tables, preserving its recorded label, context and evidence reference.
2. Extract the comma-separated candidate labels from the seven groupings in the NASA reference Section 5. Preserve the grouping as provenance; do not treat it as an adopted taxonomy.
3. Index labels by case-insensitive exact match only. Do not split slash-delimited alternatives, combine singular and plural forms, merge apparent synonyms, or treat matching labels as demonstrated semantic equivalence.
4. Count a label at most once per project in which it is explicitly listed in Section 5. The NASA reference is tracked separately and contributes no project occurrence.
5. Preserve actors and roles from Section 6 in a separate inventory, including named organisations and tooling where the investigation records them. These entries have not been merged into the main label register.
6. Record selected additional candidates from other sections as a follow-up queue. These are not included in the main register counts until systematically assessed.

Identifiers in the form INV-NNN identify inventory entries, not established domain object types. Assignments in this baseline are alphabetical; retain identifiers during subsequent refinement and maintain traceability when terms are merged or separated. ROL rows are exact recorded actor/role entries, not an assertion that every label describes a distinct type of actor.

A project with no occurrence of a term in the main register may still contain relevant material elsewhere in its investigation, or describe the concept using different terminology. No absence of a domain concept is inferred. The source-specific context, modality and limitations remain authoritative. Where the original concept table explicitly provides an evidence classification it is retained below; remaining entries are not assigned a new classification merely by extraction.

## 3. Initial Inventory Summary

| Measure | Count |
|---|---:|
| Project investigation records | 9 |
| Candidate entries extracted from project Section 5 tables | 197 |
| Distinct exact project labels (case-insensitive) | 160 |
| Project labels occurring in two or more project Section 5 tables | 24 |
| Project labels appearing in one project Section 5 table | 136 |
| NASA supplementary candidate labels | 54 |
| NASA labels exactly matching a project label | 17 |
| NASA-only exact labels | 37 |
| Total distinct exact labels in main register | 197 |
| Project actor/role entries (separate) | 74 |
| NASA actor/role entries (separate) | 9 |

The two totals of 197 happen to coincide; one is the number of project concept-table entries and the other the number of distinct labels across both project and reference sources. Neither is a count of distinct concepts or observed domain instances.

### 3.1 Exact label frequency

| Project occurrence count | Number of exact labels |
|---|---:|
| 5 | 2 |
| 4 | 1 |
| 3 | 5 |
| 2 | 16 |
| 1 | 136 |
| 0 (NASA-only) | 37 |

Counts refer only to the bounded extraction methodology. They are descriptive of this purposive sample, not estimates of industry-wide prevalence.

## 4. Main Candidate Inventory

The following register retains the original concept-table labels, including artefact names, attributes, roles, states and events pending classification. Each evidence entry gives the project ID, the case-specific description, and the supporting original source locator recorded in the investigation. P001–P009 are shorthand for PRJ-001–PRJ-009. A NASA entry refers to SRC-009, Section 5 (the original grouped inventory), unless otherwise stated.

### 4.1 Labels recurring across project concept tables

| Inventory ID | Recorded label | Project evidence and context | Project count (of 9) | NASA reference |
|---|---|---|---:|---|
| INV-121 | Project | P001: Purpose, customer, supplier, delivery expectations (SRC-012; SRC-014; Observed); P002: Purpose, scope, customer and supplier (SRC-011; Observed); P005: Organised undertaking maintaining the product. (SRC-001); P006: Organised software undertaking. (SRC-002); P008: Bounded undertaking delivering a software capability. (SRC-004) | 5 | Organisation and governance |
| INV-138 | Requirement | P001: Reference number, statement, explanatory information, priority (SRC-005; Observed); P002: Desired capability, process improvement or applicable condition (SRC-011, pp. 117–135; Observed); P004: Expected system capability or condition (SRC-008, Section 6); P007: Specialised specification item expressing required properties or behaviour. (SRC-003; SRC-029); P008: Needed behaviour, property or condition. (SRC-004) | 5 | Intent and specification |
| INV-098 | Milestone | P001: Planned event or outcome associated with a date (SRC-012; SRC-014; Observed); P004: Contractually relevant delivery grouping or event (SRC-008, Section 3); P006: Release context targeted or recorded for work. (SRC-002); P008: Planned point in delivery progression. (SRC-004, requirements) | 4 | Lifecycle and delivery |
| INV-002 | Alternative | P005: Other possible approach considered. (SRC-001, selected specifications); P006: Other considered approach. (SRC-002, KEPs); P008: Candidate technical approach. (SRC-004, feasibility) | 3 | — |
| INV-006 | Approval | P005: Decision concerning technical definition or release direction. (SRC-001, README); P007: Acceptance of engineering content by an authorised party in a context. (SRC-003); P009: Authorisation from an accountable authority. (SRC-006) | 3 | — |
| INV-114 | Problem | P005: Situation motivating an engineering change. (SRC-001, template); P008: Existing situation motivating development. (SRC-004, requirements); P009: Situation motivating engineering and policy work. (SRC-019) | 3 | — |
| INV-135 | Release | P005: Identified delivery cycle / version context. (SRC-001; SRC-024); P006: Identified version of the product. (SRC-025; SRC-028); P008: Identified published product version. (SRC-031) | 3 | Lifecycle and delivery |
| INV-162 | Specification | P002: Collection of project context and required system capabilities (SRC-011, Schedule 4; Observed); P003: Contractually incorporated technical expectations (SRC-007, Appendix A); P005: Reviewed description of a proposed engineering change. (SRC-001) | 3 | — |
| INV-001 | Acceptance | P003: Customer decision associated with delivery progression (SRC-007, Section 3); P004: Contractual recognition of delivery (SRC-008, Section 2) | 2 | — |
| INV-040 | Contract | P001: Agreement governing supplier delivery obligations (SRC-012; Referenced in observed evidence); P002: Agreement governing the relationship and obligations of contracting parties (SRC-011; Observed) | 2 | — |
| INV-053 | Dependency | P005: Relationship to other work or enabling capability. (SRC-001, template); P006: Relationship to another capability, work item or system. (SRC-002) | 2 | Intent and specification |
| INV-056 | Development agreement | P003: Commercial parties and obligations (SRC-007); P004: Parties and commercial obligations (SRC-008) | 2 | — |
| INV-064 | Evaluation criterion | P001: Identifier, assessment subject and assessment area (SRC-010, Section 2; Observed); P008: Basis used to compare alternatives. (SRC-004, feasibility) | 2 | — |
| INV-073 | Functional requirement | P001: Requirement classification concerning system functionality (SRC-005, Table 2; Observed); P007: Required behaviour or functionality. (SRC-029) | 2 | — |
| INV-087 | Interface specification | P007: Description of an exposed software interface. (SRC-029); P009: Defined contract for interactions with external software. (SRC-006, SRC-034) | 2 | — |
| INV-102 | Non-functional requirement | P001: Requirement classification covering qualities, constraints and other obligations (SRC-005, Table 1; Observed); P007: Required design or other non-functional property. (SRC-029) | 2 | — |
| INV-113 | Priority | P001: Mandatory or desirable classification (SRC-005, p. 1; Observed); P005: Agreed area of focus for a cycle. (SRC-001, index) | 2 | — |
| INV-128 | Prototype | P008: Early implementation used to evaluate design options. (SRC-004); P009: Trial representation used to investigate alternatives. (SRC-019) | 2 | — |
| INV-148 | Revision | P005: Recorded evolution of a specification. (SRC-001, selected specifications); P007: Recorded evolution of a specification or implementation. (SRC-003) | 2 | Lifecycle and delivery |
| INV-149 | Risk | P008: Potential adverse event or consequence. (SRC-004, requirements); P009: Potential adverse consequence requiring investigation or mitigation. (SRC-006, SRC-020) | 2 | — |
| INV-165 | Standard | P002: External reference informing system or delivery expectations (SRC-011, p. 135; Observed); P009: External reference for evaluating a service. (SRC-033) | 2 | Organisation and governance |
| INV-173 | Test artefact | P005: Implementation of a verification activity. (SRC-023); P006: Recorded implementation of verification logic. (SRC-026) | 2 | — |
| INV-176 | Test plan | P006: Intended verification approach. (SRC-002); P008: Intended approach to software assessment. (SRC-004) | 2 | Verification and assurance |
| INV-179 | Test scenario | P005: Situation intended to be verified. (SRC-001, template); P008: Described condition or interaction to assess. (SRC-004, test plan) | 2 | — |

### 4.2 Labels recorded in one project concept table

The following entries have a single exact project-table occurrence. This does not establish that their underlying concepts are project-specific.

| Inventory ID | Recorded label | Project evidence and context | Project count (of 9) | NASA reference |
|---|---|---|---:|---|
| INV-004 | Applicability condition | P007: Expression determining inclusion under a configuration. (SRC-003; SRC-029) | 1 | — |
| INV-005 | Application component | P003: Organisational grouping for functionality (SRC-007, Appendix A) | 1 | — |
| INV-007 | Approval record | P006: Recorded decision or named authorisation associated with a stage or review. (SRC-002) | 1 | — |
| INV-009 | Assessment | P009: Evaluation of scoped work against an applicable standard. (SRC-006) | 1 | — |
| INV-010 | Assessment area | P001: Named evaluation grouping and associated weighting (SRC-010, Section 2; Observed) | 1 | — |
| INV-011 | Assessment criterion | P009: Individual numbered point evaluated during assessment. (SRC-006) | 1 | — |
| INV-012 | Assessment outcome | P009: Overall recorded result or decision. (SRC-006) | 1 | — |
| INV-013 | Assessment score | P001: Proposed numerical result of criterion evaluation (SRC-010, Sections 1 and 3; Prescribed) | 1 | — |
| INV-014 | Asset | P001: Software identified within organisational asset reporting (SRC-013; Observed) | 1 | — |
| INV-015 | Asset register | P002: Records of assets and their ownership status (SRC-011, Schedule 12, 4.2.1; Prescribed) | 1 | — |
| INV-016 | Assignment | P005: Association of a person with responsibility for work. (SRC-001, template) | 1 | Change management |
| INV-017 | Assumption | P009: Unverified proposition relevant to service development. (SRC-020) | 1 | Intent and specification |
| INV-018 | Attribute | P007: Named information associated with a specification item. (SRC-003) | 1 | — |
| INV-020 | Backlog | P005: Collection of proposals not currently allocated for delivery. (SRC-001, README) | 1 | — |
| INV-022 | Blueprint | P005: Identified feature proposal and tracking record. (SRC-001, README) | 1 | — |
| INV-023 | Business driver | P002: Reason for undertaking the transformation (SRC-011, pp. 97–98; Observed) | 1 | — |
| INV-024 | Business process | P002: Process area, activity and current implementation (SRC-011, pp. 117–135; Observed) | 1 | — |
| INV-025 | Business rule | P009: Condition governing accepted data or behaviour. (SRC-034) | 1 | — |
| INV-026 | Change record | P009: Documented modification to an engineering artefact. (SRC-034) | 1 | — |
| INV-027 | Change request | P003: Proposed amendment to the specification (SRC-007, Section 6) | 1 | Change management |
| INV-028 | Change request / pull request | P006: Identified proposed repository change and review record. (SRC-002; SRC-026; SRC-027) | 1 | — |
| INV-030 | Code change | P005: Modification of implementation files. (SRC-023) | 1 | — |
| INV-031 | Commit | P005: Identifiable recorded repository change. (SRC-023) | 1 | — |
| INV-032 | Completion date | P004: Planned delivery target (SRC-008, Exhibit A) | 1 | — |
| INV-033 | Confidential information | P003: Information subject to disclosure restrictions (SRC-007, Section 7) | 1 | — |
| INV-036 | Constraint | P007: Limitation associated with engineering behaviour or applicability. (SRC-003; SRC-029) | 1 | Intent and specification |
| INV-037 | Consultation | P009: Structured activity for collecting views on proposals. (SRC-016) | 1 | — |
| INV-038 | Consultation response | P009: Submitted feedback on a proposal. (SRC-016) | 1 | — |
| INV-039 | Content fingerprint | P007: Recorded hash identifying particular content. (SRC-003; SRC-029) | 1 | — |
| INV-041 | Contractual obligation | P002: Responsibility or condition imposed by the contract (SRC-011, Schedules 2 and 12; Prescribed) | 1 | — |
| INV-043 | Cost | P004: Monetary amount associated with work (SRC-008, Exhibit A) | 1 | — |
| INV-045 | Criterion rating | P009: Recorded evaluation for a particular point. (SRC-006) | 1 | — |
| INV-047 | Customer input | P004: Information, resources or approval needed for delivery (SRC-008, Section 6) | 1 | — |
| INV-048 | Decision | P008: Selection or revision of an engineering approach. (SRC-004) | 1 | Change management |
| INV-049 | Deliverable | P004: Result of contracted work (SRC-008, Section 5) | 1 | — |
| INV-050 | Delivery activity | P003: Grouping of planned engineering work (SRC-007, Appendix A) | 1 | — |
| INV-051 | Delivery plan | P001: Proposed implementation and delivery information (SRC-010, EC7; Prescribed) | 1 | — |
| INV-052 | Demonstration | P004: Pre-commercial version used for evaluation (SRC-015) | 1 | — |
| INV-054 | Design | P008: Representation of intended software structure or interaction. (SRC-004, design) | 1 | — |
| INV-057 | Distribution artefact | P008: Downloadable file representing a release. (SRC-031) | 1 | — |
| INV-059 | Documentation change | P006: Modification of user-facing information. (SRC-027) | 1 | — |
| INV-060 | Domain-level requirement | P008: Higher-level requirement grouping functional detail. (SRC-004, requirements) | 1 | — |
| INV-061 | Effort estimate | P004: Planned hours associated with work (SRC-008, Exhibit A) | 1 | — |
| INV-062 | Engineering record | P003: Knowledge produced or maintained during development (SRC-007, Section 2) | 1 | — |
| INV-063 | Enhancement | P006: Proposed or ongoing improvement to the product. (SRC-002) | 1 | — |
| INV-065 | Evaluation score | P008: Recorded judgement against a criterion. (SRC-004, feasibility) | 1 | — |
| INV-067 | Evidence tracking record | P009: Continuing record of remediation progress prescribed in assurance guidance. (SRC-033) | 1 | — |
| INV-068 | Existing system | P002: Name, description, dependencies and scope position (SRC-011, pp. 101–116; Observed) | 1 | — |
| INV-069 | Exit plan | P002: Planned arrangements for transferring services and supporting knowledge (SRC-011, Schedule 12, 3.1; Prescribed) | 1 | — |
| INV-070 | External reference | P007: Association with an object outside the specification collection. (SRC-003; SRC-029) | 1 | — |
| INV-071 | Feature gate | P006: Mechanism associated with controlling feature availability. (SRC-002) | 1 | — |
| INV-072 | Feedback | P008: Information from evaluation or product usage. (SRC-004; SRC-032) | 1 | — |
| INV-074 | Functionality | P003: Described software capability (SRC-007, Appendix A) | 1 | — |
| INV-075 | Generated artefact | P007: File or document derived from specification knowledge. (SRC-003; SRC-030) | 1 | — |
| INV-076 | Goal | P006: Intended outcome of proposed work. (SRC-002, KEPs) | 1 | — |
| INV-077 | Goal / outcome | P009: Intended effect of the service. (SRC-019) | 1 | — |
| INV-078 | Governance decision | P002: Recorded determination concerning project or programme oversight (SRC-017, 7.11–7.12; Observed) | 1 | — |
| INV-079 | Graduation criterion | P006: Condition associated with progression to a target maturity stage. (SRC-002) | 1 | — |
| INV-082 | Identifier | P007: Value distinguishing an item in a defined namespace. (SRC-003) | 1 | Information management |
| INV-083 | Impact | P005: Anticipated consequence of a proposed change. (SRC-001, template) | 1 | — |
| INV-085 | Implementation history | P006: Recorded evolution of design and delivery. (SRC-002) | 1 | — |
| INV-088 | Issue | P008: Persistently recorded problem or proposed improvement. (SRC-032) | 1 | — |
| INV-089 | Item type | P007: Classification determining applicable attributes and rules. (SRC-003) | 1 | — |
| INV-090 | Launch | P004: Commencement of commercial service availability (SRC-015; SRC-022) | 1 | — |
| INV-091 | Licence / use entitlement | P004: Permission to use delivered software (SRC-008, Section 5) | 1 | — |
| INV-092 | Link | P007: Directed association to another item. (SRC-003; SRC-029) | 1 | — |
| INV-093 | Link role | P007: Meaning assigned to a link. (SRC-003; SRC-029) | 1 | — |
| INV-094 | Material deficiency | P004: Condition potentially preventing contractual acceptance (SRC-008, Section 2) | 1 | — |
| INV-096 | Maturity stage | P006: Level of feature progression, such as alpha, beta or stable. (SRC-002; SRC-025) | 1 | — |
| INV-099 | Mitigation | P008: Proposed action to reduce risk exposure. (SRC-004, requirements) | 1 | — |
| INV-100 | Module | P004: Grouping of planned technical work (SRC-008, Exhibit A) | 1 | — |
| INV-103 | Non-goal | P006: Explicitly excluded outcome. (SRC-002, KEPs) | 1 | — |
| INV-104 | Notice | P004: Written communication of a condition or decision (SRC-008, Sections 2 and 13) | 1 | — |
| INV-105 | Objective | P008: Desired project or technical outcome. (SRC-004) | 1 | Intent and specification |
| INV-106 | Obsolescence | P007: Retained identity of a requirement no longer applicable. (SRC-003, Section 5.4) | 1 | — |
| INV-107 | Payment | P004: Commercial obligation associated with specified events or dates (SRC-008, Section 3) | 1 | — |
| INV-108 | Payment milestone | P003: Payment associated with a contractual event (SRC-007, Section 3) | 1 | — |
| INV-109 | Performance measure | P009: Indicator of service usage, outcome or efficiency. (SRC-019) | 1 | — |
| INV-111 | Policy proposal | P009: Proposed direction subject to consultation or revision. (SRC-016) | 1 | — |
| INV-112 | Pre-condition / post-condition | P007: State before or after a defined action. (SRC-029) | 1 | — |
| INV-117 | Process stage | P002: Constituent activity within a business process (SRC-011, pp. 117–135; Observed) | 1 | — |
| INV-118 | Production readiness review | P006: Operational assurance assessment of an enhancement. (SRC-002) | 1 | — |
| INV-119 | Programme / initiative | P009: Wider coordinated undertaking spanning service areas. (SRC-006, SRC-020) | 1 | — |
| INV-120 | Progression condition | P009: Condition attached to moving into a later phase. (SRC-006) | 1 | — |
| INV-123 | Project risk | P002: Uncertainty or condition associated with delivery and existing technology (SRC-011, p. 98; SRC-017, 7.4; Referenced in observed evidence) | 1 | — |
| INV-124 | Proposal | P006: Document recording the design and rationale for an enhancement. (SRC-002) | 1 | — |
| INV-125 | Proposal metadata | P006: Structured information identifying and contextualising a proposal. (SRC-002) | 1 | — |
| INV-126 | Proposal status | P006: State of the proposal, distinct from feature maturity. (SRC-002, metadata template) | 1 | — |
| INV-127 | Proposed change | P005: Intended technical approach. (SRC-001, template) | 1 | — |
| INV-129 | Qualification baseline | P007: Defined technical information relevant to qualification of a system. (SRC-003, Chapter 4 and Section 5.4) | 1 | — |
| INV-130 | Rationale | P007: Explanation for a requirement or technical decision. (SRC-003) | 1 | — |
| INV-131 | Recommendation | P009: Advice or requested improvement following evaluation. (SRC-006, SRC-019) | 1 | — |
| INV-133 | Reference | P005: Link to another source of relevant information. (SRC-001; SRC-023) | 1 | — |
| INV-136 | Release announcement | P006: Published account of a release and its changes. (SRC-025) | 1 | — |
| INV-137 | Release note | P005: Communication of changes associated with a release. (SRC-023; SRC-024) | 1 | — |
| INV-140 | Requirement specification | P001: Collection of classified requirements and associated information (SRC-005; Observed) | 1 | — |
| INV-141 | Research activity | P009: Investigation to understand users, needs or assumptions. (SRC-019, SRC-020) | 1 | — |
| INV-142 | Research finding / evidence | P009: Information informing engineering or policy judgement. (SRC-019, SRC-020) | 1 | — |
| INV-143 | Research gap | P009: Information or user coverage still lacking. (SRC-020) | 1 | — |
| INV-145 | Retrospective | P008: Account of prior project practices and opportunities for improvement. (SRC-004, reflection) | 1 | — |
| INV-146 | Review | P005: Evaluation of proposed engineering work. (SRC-001, README) | 1 | Lifecycle and delivery |
| INV-147 | Review period | P004: Time available for customer assessment (SRC-008, Section 2) | 1 | — |
| INV-150 | Risk / mitigation | P006: Potential adverse consequence and associated treatment. (SRC-002, KEPs) | 1 | — |
| INV-151 | Risk management information | P001: Information used to demonstrate risk management arrangements (SRC-010, EC15; Prescribed) | 1 | — |
| INV-153 | Schema constraint | P009: Representation of an information restriction in an interface contract. (SRC-034) | 1 | — |
| INV-154 | Scope | P009: Included and excluded concerns of an assessment or undertaking. (SRC-006) | 1 | — |
| INV-155 | Scope position | P002: Intended disposition of a system within the project (SRC-011, p. 116; Observed) | 1 | — |
| INV-156 | Service | P009: Bounded capability delivered for users. (SRC-006) | 1 | — |
| INV-157 | Service component | P009: Separately scoped portion of a larger service. (SRC-006, SRC-020) | 1 | — |
| INV-158 | Service phase | P009: Stage of delivery or maturation. (SRC-006, SRC-033) | 1 | — |
| INV-159 | Shared component | P009: Reusable technical capability supporting more than one service. (SRC-006, SRC-020) | 1 | — |
| INV-161 | Special Interest Group | P006: Community group with engineering responsibility or participation. (SRC-002) | 1 | — |
| INV-163 | Specification item | P007: Identifiable structured engineering knowledge entry. (SRC-003; SRC-029) | 1 | — |
| INV-164 | Sponsor | P008: Party commissioning or supporting the work and providing feedback. (SRC-004) | 1 | — |
| INV-166 | Statement of work | P004: Agreed delivery scope (SRC-008, Exhibit A) | 1 | — |
| INV-168 | Status report | P002: Information communicated to a governance or management body (SRC-017, 7.5; Referenced in observed evidence) | 1 | — |
| INV-169 | System dependency | P002: Related systems and description of their interaction (SRC-011, p. 107; Observed) | 1 | — |
| INV-171 | Technical design | P001: Proposed technical solution design information (SRC-010, EC4; Prescribed) | 1 | — |
| INV-172 | Tender response | P001: Supplier response to procurement requirements (SRC-010; Referenced in observed evidence) | 1 | — |
| INV-174 | Test definition | P007: Instructions and expected checks for verification. (SRC-029) | 1 | — |
| INV-178 | Test result | P008: Reported or recorded outcome of testing. (SRC-004, final report) | 1 | — |
| INV-180 | Tracking issue | P006: Record coordinating related work for an enhancement. (SRC-002) | 1 | — |
| INV-181 | Transition | P007: Association of input conditions with expected outcomes. (SRC-029) | 1 | — |
| INV-182 | Use case | P005: Desired interaction or capability from an actor perspective. (SRC-001, template) | 1 | — |
| INV-183 | User | P008: Intended consumer of the product. (SRC-004) | 1 | — |
| INV-184 | User group | P009: People or organisations with shared needs or roles. (SRC-006, SRC-019) | 1 | — |
| INV-185 | User guide | P008: Instructions for installing or using the product. (SRC-004) | 1 | — |
| INV-186 | User journey | P009: Representation of interactions and activities across a service. (SRC-019) | 1 | — |
| INV-187 | User need | P009: Need motivating service design. (SRC-006, SRC-019) | 1 | Intent and specification |
| INV-189 | Validation evidence | P007: Information supporting assessment of a requirement. (SRC-003; SRC-029) | 1 | — |
| INV-190 | Validation method | P007: Approach used to obtain or express validation evidence. (SRC-003) | 1 | — |
| INV-191 | Variation | P002: Proposed or agreed amendment to a contract (SRC-011, pp. 52–53, 184–185; Observed / prescribed in template and governing conditions) | 1 | — |
| INV-193 | Version | P009: Identified state of an artefact or interface. (SRC-006, SRC-034) | 1 | — |
| INV-194 | Vision | P008: Intended future outcome or solution direction. (SRC-004, requirements) | 1 | — |
| INV-195 | Warranty | P003: Continuing obligation associated with conformity to specifications (SRC-007, Section 9) | 1 | — |
| INV-196 | Work item | P005: Planned portion of feature implementation. (SRC-001, template) | 1 | — |

### 4.3 Supplementary reference-only labels

These labels occur in the NASA Section 5 inventory but have no exact match in the nine curated project concept tables. They are not necessarily absent from project evidence and must not be treated as mandatory or new requirements.

| Inventory ID | Recorded label | NASA grouping (SRC-009, Section 5) | Exact project count |
|---|---|---|---:|
| INV-003 | Applicability | Organisation and governance | 0 |
| INV-008 | Architecture | Solution | 0 |
| INV-019 | Authority | Organisation and governance | 0 |
| INV-021 | Baseline | Lifecycle and delivery | 0 |
| INV-029 | Code | Solution | 0 |
| INV-034 | Configuration | Lifecycle and delivery | 0 |
| INV-035 | Configuration item | Solution | 0 |
| INV-042 | Corrective action | Change management | 0 |
| INV-044 | Criterion | Verification and assurance | 0 |
| INV-046 | Customer | Organisation and governance | 0 |
| INV-055 | Design element | Solution | 0 |
| INV-058 | Document | Information management | 0 |
| INV-066 | Evidence | Verification and assurance | 0 |
| INV-080 | Hazard | Verification and assurance | 0 |
| INV-081 | History | Information management | 0 |
| INV-084 | Impact assessment | Change management | 0 |
| INV-086 | Interface | Solution | 0 |
| INV-095 | Maturity | Lifecycle and delivery | 0 |
| INV-097 | Method | Verification and assurance | 0 |
| INV-101 | Non-conformance | Verification and assurance | 0 |
| INV-110 | Phase | Lifecycle and delivery | 0 |
| INV-115 | Problem report | Change management | 0 |
| INV-116 | Procedure | Organisation and governance | 0 |
| INV-122 | Project manager | Organisation and governance | 0 |
| INV-132 | Record | Information management | 0 |
| INV-134 | Relationship | Information management | 0 |
| INV-139 | Requirement source | Intent and specification | 0 |
| INV-144 | Result | Verification and assurance | 0 |
| INV-152 | Role | Organisation and governance | 0 |
| INV-160 | Software product | Solution | 0 |
| INV-167 | Status | Information management | 0 |
| INV-170 | Tailoring decision | Organisation and governance | 0 |
| INV-175 | Test execution | Verification and assurance | 0 |
| INV-177 | Test procedure | Verification and assurance | 0 |
| INV-188 | Validation activity | Verification and assurance | 0 |
| INV-192 | Verification activity | Verification and assurance | 0 |
| INV-197 | Work product | Information management | 0 |

## 5. Actor and Role Inventory

The following is a separate transcription of the actor/role tables. The labels mix organisations, groups, positions, generic roles and tools. Their conceptual status and potential equivalences remain unresolved. Entries are listed in project order and source order; they are not included in the Section 4 frequencies.

| Role entry ID | Investigation | Recorded actor / role | Activity or context | Evidence |
|---|---|---|---|---|
| ROL-001 | PRJ-001 | ONR | Customer organisation responsible for establishing requirements, selecting suppliers and receiving the delivered solution. | SRC-005; SRC-012; SRC-014 |
| ROL-002 | PRJ-001 | Tender applicant | Potential supplier responsible for preparing a proposal addressing procurement requirements. | SRC-005; SRC-010 |
| ROL-003 | PRJ-001 | Selected supplier | Organisation contracted to deliver the system and associated services. | SRC-012 |
| ROL-004 | PRJ-001 | Supplier partner | Organisation collaborating with the selected supplier in delivering the solution. | SRC-012 |
| ROL-005 | PRJ-001 | Tender response contact | Contact responsible for receiving procurement-related questions. | SRC-005, p. 1; SRC-010, Section 3 |
| ROL-006 | PRJ-001 | ONR personnel | Intended system users and potential participants in requirements refinement and training. | SRC-005, NF3, NF21 |
| ROL-007 | PRJ-001 | ONR procurement assessment personnel | Actors undertaking or coordinating supplier evaluation; specific individuals and roles not identified. | Inferred from SRC-010; SRC-012 |
| ROL-008 | PRJ-002 | HFEA | Customer organisation responsible for commissioning the transformation. | SRC-011, pp. 1–3 |
| ROL-009 | PRJ-002 | Ceox Services Ltd | Selected delivery partner responsible for supplying contracted services. | SRC-011, pp. 1–3 |
| ROL-010 | PRJ-002 | DHSC commercial team | Supports procurement activities. | SRC-017, 7.3 |
| ROL-011 | PRJ-002 | HFEA business departments | Represent existing business processes and operational knowledge relevant to requirements. | SRC-011, pp. 99–100, 117–135 |
| ROL-012 | PRJ-002 | HFEA IT team | Provides internal technology support and is expected to coordinate support escalation. | SRC-011, pp. 100, 136 |
| ROL-013 | PRJ-002 | Authority members | Participate in governance and oversight decisions. | SRC-017, 7.7–7.12 |
| ROL-014 | PRJ-002 | Programme Board | Participates in the wider programme governance structure. | SRC-017, 7.5 |
| ROL-015 | PRJ-002 | Audit and Governance Committee | Receives programme reporting and is assigned oversight responsibility. | SRC-017, 7.5, 7.11–7.12 |
| ROL-016 | PRJ-002 | Authorised representatives | Provide contractual authorisation where required. | SRC-011, Schedule 2, 20.2; Schedule 9 |
| ROL-017 | PRJ-002 | Exit managers | Coordinate contractual exit and service transfer arrangements. | SRC-011, Schedule 12, 4.1 |
| ROL-018 | PRJ-003 | Buyer | Commissions development and makes relevant commercial decisions. | SRC-007 |
| ROL-019 | PRJ-003 | Developer | Responsible for delivering the contracted software. | SRC-007 |
| ROL-020 | PRJ-003 | Developer personnel | Undertake contracted engineering activities. | SRC-007, Section 5 |
| ROL-021 | PRJ-003 | Buyer management | Receives findings and recommendations. | SRC-007, Section 1 |
| ROL-022 | PRJ-003 | Buyer personnel | Intended recipients of user training. | SRC-007, Section 8 |
| ROL-023 | PRJ-004 | Luvulis Corporation | Customer, source of required inputs and reviewer of delivery | SRC-008, Sections 2 and 6 |
| ROL-024 | PRJ-004 | Centuno Company Limited | Contracted developer | SRC-008, Section 1 |
| ROL-025 | PRJ-004 | Customer management | Decision-making following evaluation of the demonstration | SRC-015 |
| ROL-026 | PRJ-004 | Third-party service providers | Referenced in customer input obligations; specific responsibilities not established | SRC-008, Section 6 |
| ROL-027 | PRJ-005 | Community / project team | Discuss priorities and release direction. | SRC-001, index and README |
| ROL-028 | PRJ-005 | Specification author | Describe a problem, proposal, impacts and delivery plan; submit for review. | SRC-001, template and README |
| ROL-029 | PRJ-005 | Specification core reviewer | Evaluate proposed design and participate in approval. | SRC-001, README |
| ROL-030 | PRJ-005 | Primary assignee | Lead implementation of assigned work. | SRC-001, template |
| ROL-031 | PRJ-005 | Other contributor | Participate in implementation. | SRC-001, template; health checks |
| ROL-032 | PRJ-005 | Feature liaison | Support contributors, advocate for work and facilitate reviews. | SRC-001, README |
| ROL-033 | PRJ-005 | Nova maintainer | Record implementation status after feature code is merged. | SRC-001, README |
| ROL-034 | PRJ-005 | Operator / cloud administrator | Express operational needs and consume feature documentation. | SRC-001, scheduler hints and unified limits |
| ROL-035 | PRJ-005 | External project contributor | Participate in work affecting related components. | SRC-001, template and scheduler hints |
| ROL-036 | PRJ-006 | Sponsoring SIG | Discuss proposed work and establish support for it. | SRC-002, KEP process |
| ROL-037 | PRJ-006 | Owning SIG | Hold recorded responsibility for an enhancement proposal. | SRC-002, metadata |
| ROL-038 | PRJ-006 | Participating SIG | Contribute expertise or coordinate affected areas. | SRC-002, metadata |
| ROL-039 | PRJ-006 | Author / contributor | Develop proposals and implementation changes. | SRC-002; SRC-026 |
| ROL-040 | PRJ-006 | Reviewer | Evaluate proposed changes. | SRC-002, PR #5081 |
| ROL-041 | PRJ-006 | Approver | Authorise changes within the established review process. | SRC-002; SRC-026 |
| ROL-042 | PRJ-006 | Production readiness reviewer | Assess operational preparedness from an assurance perspective. | SRC-002, PRR guidance |
| ROL-043 | PRJ-006 | Enhancement / release lead | Track readiness, milestones and outstanding work. | SRC-002, issue #753 |
| ROL-044 | PRJ-006 | Documentation contributor | Prepare and review release-specific documentation. | SRC-027 |
| ROL-045 | PRJ-006 | Automation bot | Record labels and perform repository actions as part of the review workflow. | SRC-002, PR #5081; SRC-026; SRC-027 |
| ROL-046 | PRJ-007 | RTEMS user | Consume operating system and supporting technical information; may adopt and approve requirements for a downstream system. | SRC-003, Chapter 4 and Section 5.4 |
| ROL-047 | PRJ-007 | RTEMS developer | Propose and maintain changes to code, requirements, tests and documentation. | SRC-003, Section 5.4 |
| ROL-048 | PRJ-007 | Maintainer | Review significant changes in the documented approval process. | SRC-003, Section 5.4 |
| ROL-049 | PRJ-007 | Independent reviewer | Provide a review perspective sufficiently separate from the author for significant requirement changes. | SRC-003, Section 5.4 |
| ROL-050 | PRJ-007 | Qualification contributor / consultant | Tailor technical information and assist system-specific assessment. | SRC-003, Chapter 4 |
| ROL-051 | PRJ-007 | Independent verification authority | May use user-specific requirement approval information. | SRC-003, Section 5.4 |
| ROL-052 | PRJ-007 | Specification tooling | Derive views, check item structure and generate source or documentation files. | SRC-003, Section 5.6; SRC-029 |
| ROL-053 | PRJ-008 | Project sponsor | Supply needs, guide development, review prototypes and provide feedback. | SRC-004 |
| ROL-054 | PRJ-008 | Team lead | Coordinate team activity. | SRC-004, project site |
| ROL-055 | PRJ-008 | Customer communicator | Facilitate communication with sponsor and users. | SRC-004, project site |
| ROL-056 | PRJ-008 | Architect | Contribute to design and technical decisions. | SRC-004, project site and design |
| ROL-057 | PRJ-008 | Release manager | Role concerned with delivery and release. | SRC-004, project site |
| ROL-058 | PRJ-008 | Recorder | Role concerned with recording team information. | SRC-004, project site |
| ROL-059 | PRJ-008 | Faculty mentor | Provide guidance and review project progression. | SRC-004 |
| ROL-060 | PRJ-008 | Capstone faculty | Oversee educational project deliverables. | SRC-004 |
| ROL-061 | PRJ-008 | Developer / tester | Implement, prototype, investigate and test the software. | SRC-004 |
| ROL-062 | PRJ-008 | Astrogeologist / external contributor | Evaluate the product and provide feedback. | SRC-004; SRC-032 |
| ROL-063 | PRJ-009 | Policy team | Establish and revise proposals using consultation and research evidence. | SRC-016, SRC-020 |
| ROL-064 | PRJ-009 | Consultation respondent | Supply views on proposed changes. | SRC-016 |
| ROL-065 | PRJ-009 | Service delivery team | Research, design, develop and progressively evaluate the service. | SRC-006 |
| ROL-066 | PRJ-009 | Researcher / designer | Study users, investigate journeys and evaluate potential service approaches. | SRC-019 |
| ROL-067 | PRJ-009 | Technical team | Develop APIs, investigate security and compatibility, and integrate shared services. | SRC-006 |
| ROL-068 | PRJ-009 | Software supplier | Provide software through which collection operators interact with the service. | SRC-006 |
| ROL-069 | PRJ-009 | Waste operator | Participate in research and use the relevant service capability. | SRC-006, SRC-020 |
| ROL-070 | PRJ-009 | Regulator | Consume reported information and undertake regulatory work within its remit. | SRC-006, SRC-019 |
| ROL-071 | PRJ-009 | Related service team | Own adjacent service activities and coordinate across scope boundaries. | SRC-006, SRC-020 |
| ROL-072 | PRJ-009 | Assessment panel | Evaluate evidence against standard points and record findings. | SRC-006, SRC-033 |
| ROL-073 | PRJ-009 | Spend control authority | Provide separate progression-related financial approval where required. | SRC-006 |
| ROL-074 | PRJ-009 | GOV.UK content team | Coordinate necessary publication-related content changes. | SRC-006 |
| ROL-075 | SRC-009 | Project manager | Accountable for applicable engineering requirements, traceability and configuration records. | Book C; SWE-052, SWE-083 |
| ROL-076 | SRC-009 | Customer / acquirer | Provides needs and receives delivered software and supporting records. | Book C, SWE-055, SWE-077 |
| ROL-077 | SRC-009 | Originator | Raises a change or records a problem. | 5.01 |
| ROL-078 | SRC-009 | Engineering team | Develops artefacts, evaluates proposed changes and updates affected work. | SWE-053 |
| ROL-079 | SRC-009 | Authorising authority | Determines whether changes may proceed at designated control levels. | Book C, SWE-082 |
| ROL-080 | SRC-009 | Assigned investigator / implementer | Investigates problems and implements approved resolution work. | 5.01 |
| ROL-081 | SRC-009 | Tester | Executes assessments and records activity and results. | 5.11 |
| ROL-082 | SRC-009 | Assurance personnel | Participate in review of evidence and traceability gaps. | SWE-052 |
| ROL-083 | SRC-009 | Technical authorities / reviewers | Assess tailored review criteria and evidence of readiness. | 7.09 |

## 6. Evidence-Backed Follow-up Candidates

The extraction boundary is intentionally reproducible but not exhaustive. Selected evidence outside the Section 5 tables illustrates why a second pass is required before establishing consolidated concept frequencies. The labels below are analytical prompts, not validated new objects; some already occur in Section 4 under a related label. No project frequencies are calculated here.

| Follow-up ID | Candidate information | Evidence outside the main project concept tables | Reason to investigate |
|---|---|---|---|
| SUP-001 | Repository and identifier namespace | PRJ-005-FND-001, PRJ-005-FND-031; PRJ-006-FND-036; PRJ-007-FND-039; SRC-001, SRC-023, SRC-002, SRC-026, SRC-027, SRC-029, SRC-030 | Context for identities, code and cross-repository links. |
| SUP-002 | Deadline and completion-relative deadline | PRJ-004-FND-025, PRJ-008-FND-025; SRC-008, SRC-004 | Distinguish planned and relative temporal obligations from actual events; REV-001. |
| SUP-003 | Approval, publication and modification dates | PRJ-008-FND-033, PRJ-009-FND-024; SRC-004, SRC-032, SRC-006, SRC-016, SRC-034 | Distinguish effective engineering state, recorded history and actual events; REV-001. |
| SUP-004 | Package version and distribution-file identity | PRJ-008-FND-029, PRJ-008-FND-036; SRC-031 | Release, version, file identity and integrity may differ; REV-003. |
| SUP-005 | Scope and requirement approval context | PRJ-007-FND-004, PRJ-007-FND-019; SRC-003 | Distinguish approval context and evidence/content version from general project status. |
| SUP-006 | Contract order of precedence and continuing provisions | PRJ-002-FND-025, PRJ-002-FND-027, PRJ-002-FND-031, PRJ-002-FND-034; SRC-011 | Authoritative knowledge, change and applicability; REV-004. |
| SUP-007 | Test execution and verification evidence | PRJ-008, Section 8.2; SRC-004, final report and test plan; SRC-009, Topic 5.11 | Planned test, reported execution, result and associated evidence require separate investigation; REV-003. |
| SUP-008 | Actual entry to development phase and permission to progress | PRJ-009-FND-022, PRJ-009-FND-027; SRC-006, SRC-019, SRC-020 | Phase progression and governance authorisation may be different concepts/events. |

## 7. Terminology Review Queue

Some labels clearly warrant comparison before they can be counted as conceptual equivalents. The following is a starting queue for the next activity, not a proposed classification, synonym map or hierarchy.

| Candidate labels to compare | Question for terminology analysis |
|---|---|
| Objective; Goal; Goal / outcome; Vision | Are these comparable expressions of intent at different levels, or different concepts? |
| Contract; Development agreement; Statement of work; Contractual obligation; Specification | Which are authoritative instruments, their constituents or the obligations they convey? |
| Requirement; Functional requirement; Non-functional requirement; Domain-level requirement; User need; Functionality | Which labels describe required behaviour or conditions, and which describe needs or classifications? |
| Blueprint; Enhancement; Proposal; Proposed change; Change request; Change request / pull request; Variation | Which represent engineering intent, formal requests, product changes or mechanisms for review? |
| Work item; Tracking issue; Issue; Problem report; Non-conformance; Material deficiency | Which refer to planned work, reported problems, deviations or their tracking representations? |
| Evaluation criterion; Assessment criterion; Graduation criterion; Criterion; Assessment score; Criterion rating; Evaluation score | Are the conditions, evaluation events and results conceptually distinct? |
| Approval; Approval record; Acceptance; Governance decision; Decision; Assessment outcome | Which are decisions and which are records, evaluations or events? What authority and scope apply? |
| Test plan; Test scenario; Test definition; Test procedure; Test artefact; Test execution; Test result; Validation evidence | Which describe intent, method, implementation, performance, outcome or supporting evidence? |
| Milestone; Payment milestone; Phase; Service phase; Maturity stage; Release; Version; Revision; Completion date | Which are time-related events, lifecycle states, targets or version identities? |
| Link; Link role; Dependency; System dependency; Reference; External reference; Relationship | Which are semantic associations and which are references or descriptions of associations? |
| Project; Programme / initiative; Service; Service component; Module; Application component; Shared component | What are the relevant boundaries and part-whole relationships without prematurely imposing a programme model on every project? |
| Risk; Project risk; Risk / mitigation; Mitigation; Hazard | Which are contextual variants and which are different concepts? |
| Specification item; Work product; Document; Record; Engineering record; Generated artefact | Where does the domain distinguish the underlying information from its representation? |

These candidate comparisons arise from recorded labels and their case-specific contexts, not a prior KnotLedger model. Additional role-related terminology must also be examined. Similar labels may have different meanings (for example, priority means mandatory/desirable classification in SIMRS but cycle focus in Nova).

## 8. Limitations and Next Step

- The extraction is complete for the specified Section 5 and Section 6 tables but does not constitute a line-by-line inventory of every source artefact.
- Individual project investigators already interpreted source material when naming candidate concepts. Labels are analytical representations, not necessarily verbatim terms in primary sources.
- Project frequencies at this stage measure exact label recurrence only. A meaningful concept frequency requires reviewed terminology mapping and evidence coverage checks across the full case records.
- The nine project cases were purposively sampled. Prescribed, observed, reported and inferred material must not be conflated.
- Neither low label frequency nor absence of an exact match establishes low importance or non-applicability.
- NASA's guidance is supplementary and is excluded from project frequencies.
- No domain class, hierarchy, attribute selection, multiplicity, storage structure or architecture is approved by this inventory.

Following review of this document, proceed to terminology analysis: investigate apparent synonyms, ambiguous labels and meaningful distinctions, validate evidence across the project records, and derive provisional concept identities with traceable mappings to the inventory entries. Classification and conceptual UML follow later.
