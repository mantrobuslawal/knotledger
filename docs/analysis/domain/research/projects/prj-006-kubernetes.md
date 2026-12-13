# PRJ-006 - Kubernetes Domain Research

## 1. Purpose

This document records an investigation into the engineering knowledge management practices of the Kubernetes project. It contributes evidence to the as-is domain research for KnotLedger.

The investigation concerns how engineering proposals, responsibilities, decisions, implementation evidence and release information are organised, not the domain model of Kubernetes workload management.

## 2. Project Context

| Attribute | Description |
|---|---|
| Project ID | PRJ-006 |
| Project | Kubernetes |
| Primary Sampling Category | Open-source software engineering |
| Product Context | Container orchestration platform |
| Delivery Context | Community development, specialised working groups and recurring releases |
| Investigation Boundary | Enhancement management process, two enhancements featuring in v1.33 (Octarine), three related change requests for one feature, and subsequent progression of the second feature to v1.35. |

The two enhancements were deliberately selected because they reached different maturity stages in v1.33: sidecar containers (KEP-753) and in-place Pod resource updates (KEP-1287). They are not a representative statistical sample of the entire project.

## 3. Evidence Sources

| Source ID | Evidence item | Location / reference | Coverage |
|---|---|---|---|
| SRC-002 | Enhancement tracking repository | [Repository](https://github.com/kubernetes/enhancements) | Enhancement tracking and backlog guidance. |
| SRC-002 | KEP process | [KEP README](https://github.com/kubernetes/enhancements/blob/master/keps/README.md) | Proposal scope and initiation process. |
| SRC-002 | KEP metadata template | [kep.yaml](https://github.com/kubernetes/enhancements/blob/master/keps/NNNN-kep-template/kep.yaml), blob 5dfddc15e7306ad98497dae4b1f39bac9195a302 | Metadata schema conventions and state vocabulary. |
| SRC-002 | Production readiness review guidance | [PRR README](https://github.com/kubernetes/enhancements/blob/master/keps/prod-readiness/README.md) | Operational assurance purpose and reviewing responsibilities. |
| SRC-002 | Sidecar Containers | [KEP-753](https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/753-sidecar-containers/README.md); [metadata](https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/753-sidecar-containers/kep.yaml), blob 7f1b730a03d7818f7d19bfb6c39a168ba782f212 | Proposal, test plan, graduation criteria, operational assurance and metadata. |
| SRC-002 | In-place Update of Pod Resources | [KEP-1287](https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/1287-in-place-update-pod-resources/README.md); [metadata](https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/1287-in-place-update-pod-resources/kep.yaml), blob adc5ba22c4e34d32b6dc9de4ab5ddd1a18cad136 | Proposal, history, criteria evolution and release progression. |
| SRC-002 | Production readiness approval records | [753.yaml](https://github.com/kubernetes/enhancements/blob/master/keps/prod-readiness/sig-node/753.yaml), blob 2c3d3cf725acc0022b768b37ce88da9dbc4dafea; [1287.yaml](https://github.com/kubernetes/enhancements/blob/master/keps/prod-readiness/sig-node/1287.yaml), blob fceb140fd03cf7eb63918d4cca479afb6d17d0c7 | Stage-specific named PRR approvers. |
| SRC-002 | Enhancement tracking issues | [Issue #753](https://github.com/kubernetes/enhancements/issues/753); [Issue #1287](https://github.com/kubernetes/enhancements/issues/1287) | Milestones, change references and progress discussion. |
| SRC-002 | Sidecar stable graduation proposal change | [PR #5081](https://github.com/kubernetes/enhancements/pull/5081), merged 2025-02-04 | Review history, metadata changes and PRR approval record change. |
| SRC-025 | Kubernetes v1.33 release announcement | [Octarine](https://kubernetes.io/blog/2025/04/23/kubernetes-v1-33-release/), 2025-04-23 | Release-level counts and selected feature outcomes. |
| SRC-026 | Sidecar stable implementation change | [kubernetes/kubernetes PR #129731](https://github.com/kubernetes/kubernetes/pull/129731), merged 2025-02-05 | Code review, changed file inventory and recorded merge. |
| SRC-027 | Sidecar stable documentation change | [kubernetes/website PR #49685](https://github.com/kubernetes/website/pull/49685), merged 2025-04-05 | Release-specific documentation change and links to other records. |
| SRC-028 | In-place Pod Resize stable announcement | [Kubernetes 1.35 feature article](https://kubernetes.io/blog/2025/12/19/kubernetes-v1-35-in-place-pod-resize-ga/), 2025-12-19 | Confirmation of progression to stable and retrospective feature history. |

Access date: 2026-12-13. Repository content on master can evolve. Blob SHAs identify the retrieved metadata contents; the proposal documents and issue descriptions were examined as available on access, not as historical snapshots of v1.33. Dated PR events and published release information establish historical progression.

The complete change history, underlying CI results, production telemetry and every associated implementation PR were not assessed.

## 4. Engineering Artefacts

### 4.1 Artefact Inventory

| Artefact | Availability | Evidence |
|---|---|---|
| Enhancement process guidance | Obtained | SRC-002, repository and KEP README |
| Enhancement proposal | Two examined | SRC-002, KEP-753 and KEP-1287 |
| Proposal metadata | Two YAML records and template examined | SRC-002 |
| Tracking issue | Two examined | SRC-002, issues #753 and #1287 |
| Motivation, goals and non-goals | Sections within proposals | SRC-002, selected KEPs |
| Technical design and alternatives | Sections within proposals | SRC-002, selected KEPs |
| Test plan and graduation criteria | Sections within proposals | SRC-002, selected KEPs |
| Production readiness questionnaire | Sections within proposals | SRC-002, selected KEPs |
| Production readiness approval record | Two YAML records examined | SRC-002 |
| Proposal revision request and review | One examined | SRC-002, PR #5081 |
| Implementation change request and review | One examined; other requests referenced | SRC-026 |
| Implementation and test files | Changed file inventory examined | SRC-026 |
| Documentation change request | One examined | SRC-027 |
| Release announcement | Obtained | SRC-025 |
| Subsequent feature announcement | Obtained | SRC-028 |
| Test execution and production evidence | Not independently examined | References and criteria appear in SRC-002 |

A section in a proposal is a knowledge element, not automatically a separately maintained document.

### 4.2 Proposal Knowledge Structure

| Research category | Information represented in the selected proposals |
|---|---|
| Motivation and boundaries | Problem context, goals and exclusions |
| Solution | Proposed design, trade-offs and alternatives |
| Risks and mitigations | Potential adverse effects and treatment considerations |
| Verification | Tests, scenarios and promotion conditions |
| Operational assurance | Enablement, rollback, upgrades, monitoring, dependencies, scaling and troubleshooting |
| Implementation history | Dated changes to plans and design |
| Supporting knowledge | References to discussions, change requests and other proposals |

The accompanying structured metadata records identity, named roles, ownership, related or replaced proposals, proposal status, feature maturity, release milestones and feature gate information. Production readiness approvals are maintained in another structured record linked by KEP number.

### 4.3 Release-level Counts

Kubernetes reported 64 enhancements in its v1.33 release announcement.

| Reported category | Count |
|---|---:|
| Graduated to stable | 18 |
| Entering beta | 20 |
| Entering alpha | 24 |
| Deprecated or withdrawn (combined category) | 2 |
| Total | 64 |

Source: SRC-025. These are the project's published enhancement counts, not counts of all project requirements, proposals, commits or test cases.

### 4.4 Examined Metadata Counts

| Recorded information | KEP-753 | KEP-1287 |
|---|---:|---:|
| KEP identifier | 753 | 1287 |
| Listed authors | 4 | 6 |
| Owning SIG | 1 | 1 |
| Participating SIGs | 2 | 2 |
| Listed reviewers | 4 | 9 |
| Listed approvers | 2 | 5 |
| Recorded maturity milestones | 3 | 3 |
| Stage-specific PRR approver entries | 3 | 3 |
| Listed feature gates | 1 | 2 |

Source: SRC-002, retrieved KEP metadata and PRR records. SIG means Special Interest Group. Counts are entries in the observed files; they are not counts of everyone involved or of every actual review event. A person may occupy several roles or approve multiple stages.

### 4.5 Concrete Trace: Sidecar Containers

| Record / event | Observed evidence |
|---|---|
| Enhancement tracking | Issue #753 links the proposal and groups related changes by alpha, beta and stable stages. |
| Proposal and readiness change | Enhancements PR #5081 merged on 2025-02-04; three files changed (proposal text, metadata and PRR record). |
| Implementation change | Kubernetes PR #129731 merged on 2025-02-05, adding stable graduation changes; 17 files changed, including code and tests. |
| Documentation change | Website PR #49685 merged on 2025-04-05 into dev-1.33; references the tracking issue and implementation PR. |
| Published release | v1.33 announcement on 2025-04-23 identifies KEP-753 as stable. |
| Tracking closure | Follow-up discussion on issue #753 records a release lead's reason for closure: stable graduation and metadata marked implemented. |

Evidence: SRC-002, issue #753 and PR #5081; SRC-025; SRC-026; SRC-027.

The proposal change patch records three separate changes in metadata: status implementable to implemented; stage beta to stable; latest milestone v1.29 to v1.33. Its PRR patch adds a named stable-stage approver, distinct from the existing alpha and beta entries.

The proposal change merged before the code promotion and public release. Consequently a metadata update alone is not evidence that the feature was already publicly released.

## 5. Domain Concepts

| Concept | Description within the research context | Evidence |
|---|---|---|
| Project | Organised software undertaking. | SRC-002 |
| Special Interest Group | Community group with engineering responsibility or participation. | SRC-002 |
| Enhancement | Proposed or ongoing improvement to the product. | SRC-002 |
| Proposal | Document recording the design and rationale for an enhancement. | SRC-002 |
| Proposal metadata | Structured information identifying and contextualising a proposal. | SRC-002 |
| Goal | Intended outcome of proposed work. | SRC-002, KEPs |
| Non-goal | Explicitly excluded outcome. | SRC-002, KEPs |
| Alternative | Other considered approach. | SRC-002, KEPs |
| Risk / mitigation | Potential adverse consequence and associated treatment. | SRC-002, KEPs |
| Tracking issue | Record coordinating related work for an enhancement. | SRC-002 |
| Release | Identified version of the product. | SRC-025; SRC-028 |
| Milestone | Release context targeted or recorded for work. | SRC-002 |
| Proposal status | State of the proposal, distinct from feature maturity. | SRC-002, metadata template |
| Maturity stage | Level of feature progression, such as alpha, beta or stable. | SRC-002; SRC-025 |
| Graduation criterion | Condition associated with progression to a target maturity stage. | SRC-002 |
| Test plan | Intended verification approach. | SRC-002 |
| Test artefact | Recorded implementation of verification logic. | SRC-026 |
| Production readiness review | Operational assurance assessment of an enhancement. | SRC-002 |
| Approval record | Recorded decision or named authorisation associated with a stage or review. | SRC-002 |
| Feature gate | Mechanism associated with controlling feature availability. | SRC-002 |
| Change request / pull request | Identified proposed repository change and review record. | SRC-002; SRC-026; SRC-027 |
| Implementation history | Recorded evolution of design and delivery. | SRC-002 |
| Dependency | Relationship to another capability, work item or system. | SRC-002 |
| Release announcement | Published account of a release and its changes. | SRC-025 |
| Documentation change | Modification of user-facing information. | SRC-027 |

These are preliminary conceptual nouns and information elements, not final classes, object categories or implementation commitments for KnotLedger.

## 6. Actors and Activities

| Actor / role | Activities | Evidence |
|---|---|---|
| Sponsoring SIG | Discuss proposed work and establish support for it. | SRC-002, KEP process |
| Owning SIG | Hold recorded responsibility for an enhancement proposal. | SRC-002, metadata |
| Participating SIG | Contribute expertise or coordinate affected areas. | SRC-002, metadata |
| Author / contributor | Develop proposals and implementation changes. | SRC-002; SRC-026 |
| Reviewer | Evaluate proposed changes. | SRC-002, PR #5081 |
| Approver | Authorise changes within the established review process. | SRC-002; SRC-026 |
| Production readiness reviewer | Assess operational preparedness from an assurance perspective. | SRC-002, PRR guidance |
| Enhancement / release lead | Track readiness, milestones and outstanding work. | SRC-002, issue #753 |
| Documentation contributor | Prepare and review release-specific documentation. | SRC-027 |
| Automation bot | Record labels and perform repository actions as part of the review workflow. | SRC-002, PR #5081; SRC-026; SRC-027 |

| Finding ID | Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-006-FND-001 | Enhancement proposals combine narrative engineering knowledge with separately maintained structured metadata. | Observed | SRC-002, selected KEPs |
| PRJ-006-FND-002 | Responsibility is recorded at both group and individual role levels. | Observed | SRC-002, metadata |
| PRJ-006-FND-003 | Proposals can have participants from more than one specialist group. | Observed | SRC-002, metadata |
| PRJ-006-FND-004 | Operational assurance is assigned to a distinct reviewing function within SIG Architecture. | Prescribed | SRC-002, PRR guidance |
| PRJ-006-FND-005 | Automated workflow actions, including labels and merges, become part of the recorded engineering history. | Observed | SRC-002, PR #5081; SRC-026 |

## 7. Relationships and Multiplicities

### 7.1 Relationship Findings

| Finding ID | Related concepts | Relationship | Classification | Evidence |
|---|---|---|---|---|
| PRJ-006-FND-006 | Enhancement and proposal | Tracking records identify the proposal for the enhancement. | Observed | SRC-002, issues |
| PRJ-006-FND-007 | Proposal and metadata | Structured record identifies and contextualises the narrative proposal. | Observed | SRC-002 |
| PRJ-006-FND-008 | Proposal and SIG | Proposal records an owning group and participating groups. | Observed | SRC-002, metadata |
| PRJ-006-FND-009 | Proposal and individual | Persons are associated with author, reviewer and approver roles. | Observed | SRC-002, metadata |
| PRJ-006-FND-010 | Maturity stage and release milestone | A feature can have different target or attained milestones for different stages. | Observed | SRC-002; SRC-025; SRC-028 |
| PRJ-006-FND-011 | Proposal and graduation criterion | Criteria establish expectations for advancement in maturity. | Observed / prescribed | SRC-002, KEPs |
| PRJ-006-FND-012 | Proposal and PRR record | Readiness approval records reference the proposal by its identifying number. | Observed | SRC-002, PRR YAML |
| PRJ-006-FND-013 | PRR record and maturity stage | Named approvers are recorded separately by stage. | Observed | SRC-002, PRR YAML |
| PRJ-006-FND-014 | Tracking issue and change request | Tracking issue groups proposal, code and documentation changes by stage. | Observed | SRC-002, issue #753 |
| PRJ-006-FND-015 | Documentation change and implementation change | Documentation PR references the code PR and enhancement issue. | Observed | SRC-027 |
| PRJ-006-FND-016 | Release and enhancement | Release communication identifies delivered maturity outcomes of enhancements. | Observed | SRC-025 |
| PRJ-006-FND-017 | Proposal and related proposal | Metadata provides fields for related and superseded work. | Observed | SRC-002, template and KEP-753 metadata |

### 7.2 Observed Counts

| Association or collection | Count within the examined sample |
|---|---|
| Examined enhancement to proposal | One linked proposal for each examined tracking issue. |
| Proposal to owning SIG | One per examined metadata record. |
| Proposal to participating SIG | Two per examined metadata record. |
| Proposal to maturity milestone entries | Three per examined metadata record. |
| Proposal to named PRR stage entries | Three per examined approval record. |
| KEP-753 stable section to listed change requests | Four: two proposal, one code and one documentation PR. |
| KEP-753 stable proposal PR to changed files | Three. |
| KEP-753 stable code PR to changed files | Seventeen. |

These observations supplement the role counts in section 4.4. They do not establish universal multiplicity constraints. For example, one observed tracking issue may reference multiple code changes per stage and the number of contributors varies. Changed files are not necessarily separate conceptual artefacts.

## 8. Knowledge Lifecycle

### 8.1 Observed Maturity Progression

| Enhancement | Alpha | Beta | Stable |
|---|---|---|---|
| KEP-753 Sidecar Containers | v1.28 | v1.29 | v1.33 |
| KEP-1287 In-place Update of Pod Resources | v1.27 | v1.33 | v1.35 |

Source: SRC-002, KEP metadata; SRC-025; SRC-028. The metadata records historical or targeted milestones; the selected announcements corroborate the v1.33 outcomes and the subsequent stable outcome of KEP-1287.

### 8.2 Lifecycle Findings

| Finding ID | Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-006-FND-018 | Proposal status and feature maturity are represented as separate metadata fields. | Observed | SRC-002, template and KEP-753 PR patch |
| PRJ-006-FND-019 | Selected features progress across several releases rather than being completed in one delivery cycle. | Observed | SRC-002; SRC-025; SRC-028 |
| PRJ-006-FND-020 | The KEP-753 stable proposal and readiness record were merged before the stable code promotion and public release. | Observed | SRC-002, PR #5081; SRC-026; SRC-025 |
| PRJ-006-FND-021 | Documentation changes occur through a separate review and merge before the release. | Observed in the selected trace | SRC-027; SRC-025 |
| PRJ-006-FND-022 | Enhancement issue closure is a distinct recorded action following stable graduation and metadata update. | Observed | SRC-002, issue #753 |
| PRJ-006-FND-023 | KEP-1287 records a separate earlier proposal being incorporated into it (KEP-2273, 2022-05-01). | Observed account | SRC-002, KEP-1287 implementation history |
| PRJ-006-FND-024 | KEP-1287 history records amendments to align design documentation with actual implementation in April 2023 and September 2025. | Observed account | SRC-002, KEP-1287 implementation history |
| PRJ-006-FND-025 | Graduation criteria can evolve; KEP-1287 documents two items removed from stable criteria and explains why. | Observed | SRC-002, KEP-1287 stable graduation criteria |

The recorded evolution demonstrates that design, verification expectations and status can change during delivery. The history may include work consolidation, amendment and correction rather than a strictly linear sequence.

## 9. Domain Rules and Constraints

| Finding ID | Rule or convention | Classification | Evidence |
|---|---|---|---|
| PRJ-006-FND-026 | Non-trivial proposals normally undergo the enhancement process; very small changes can fall outside it. | Prescribed | SRC-002, KEP process |
| PRJ-006-FND-027 | Proposals should be discussed with a sponsoring SIG before progression. | Prescribed | SRC-002, KEP process |
| PRJ-006-FND-028 | The metadata template provides a defined proposal-status vocabulary, including deferred, rejected, withdrawn and replaced states. | Prescribed | SRC-002, template |
| PRJ-006-FND-029 | Release readiness requires documented design, test planning, graduation criteria and production readiness assessment. | Prescribed | SRC-002, KEP checklists |
| PRJ-006-FND-030 | Production readiness assessment considers operational concerns beyond functional behaviour, including observability, rollback and scalability. | Prescribed | SRC-002, PRR guidance and questionnaires |
| PRJ-006-FND-031 | GA test requirements include conformance coverage applicable to relevant endpoints and evidence of test stability. | Prescribed | SRC-002, KEP checklists |
| PRJ-006-FND-032 | The enhancement tracking description is expected to remain updated as work progresses. | Prescribed | SRC-002, issue #753 |

These are project-specific conventions. The investigation does not establish their applicability as universal rules or that every requirement was satisfied for every enhancement.

## 10. Knowledge Management Challenges

| Finding ID | Challenge or implication | Classification | Evidence |
|---|---|---|---|
| PRJ-006-FND-033 | The state of a proposal, maturity of a feature, completion of a review, merge of implementation and public release convey different information. A single undifferentiated status could obscure these distinctions. | Inferred | SRC-002; SRC-025; SRC-026 |
| PRJ-006-FND-034 | Knowledge distributed across narrative proposals, metadata, issues and readiness records may require reconciliation as work evolves. | Inferred | SRC-002, KEP-1287 history and issue #1287 |
| PRJ-006-FND-035 | Changes to graduation criteria can alter the basis of assessment; historical records are needed to understand which expectations applied. | Inferred | SRC-002, KEP-1287 history and stable criteria |
| PRJ-006-FND-036 | Related work exists across several repositories and identifier namespaces. A bare PR number without repository context may be ambiguous. | Inferred | SRC-002; SRC-026; SRC-027 |
| PRJ-006-FND-037 | A recorded approver or declared implemented status does not substitute for underlying test results or production evidence. | Inferred evidence limitation | SRC-002; SRC-025 |

These analytical findings do not claim that Kubernetes has an ineffective knowledge management process. They identify concerns relevant to understanding the existing domain.

## 11. Research Objective Coverage

| Objective | Coverage | Commentary |
|---|---|---|
| ROBJ-001 | Supported | Narrative and structured proposals, issues, readiness approvals, change requests and release communication identified. |
| ROBJ-002 | Supported | Group ownership, individual contributor, review and release responsibilities identified. |
| ROBJ-003 | Supported | Proposal, readiness, implementation, documentation and release workflow evidenced by a concrete trace. |
| ROBJ-004 | Supported | Relationships and observed counts established within the bounded sample. |
| ROBJ-005 | Supported | Multiple maturity stages, revision, consolidation, criteria amendment and closure evidenced. |
| ROBJ-006 | Supported | Proposal conventions, approval, promotion and verification expectations identified. |
| ROBJ-007 | Pending comparative analysis | Cross-project synthesis remains outstanding. |
| ROBJ-008 | Partially supported | Potential challenges concerning state semantics, criteria evolution and distributed records identified. |

Coverage describes the contribution of this investigation, not achievement of the overall research objectives.

## 12. Findings and Outstanding Questions

### 12.1 Summary

Kubernetes provides evidence of a long-lived engineering proposal whose design, ownership, readiness, implementation and maturity information is distributed across related records.

The two sampled enhancements demonstrate multi-release delivery and the significance of separate status and maturity fields. The examined sidecar change requests provide evidence of explicit connections between design, production readiness approval, code, tests, documentation and release.

In-place Pod resize provides additional evidence of requirements and verification expectations evolving during a feature's lifecycle, including the incorporation of another proposal and amendments to align documentation with implementation.

This investigation extends the open-source evidence obtained from Nova without assuming that the two projects' artefact names, states or governance rules are equivalent.

### 12.2 Outstanding Questions

- How are individual graduation criteria linked to specific test cases, results and decisions?
- What evidence supported removal of the selected stable criteria, beyond the explanation recorded in the KEP?
- How are earlier proposal revisions reconstructed for a particular release?
- How are changes to participating groups or named roles recorded and reviewed?
- What rules determine whether a feature needs a separate proposal rather than extending an existing one?
- How are delayed, withdrawn or rejected enhancements represented through their full histories?
- How are automated checks and human review decisions reconciled when assessing release readiness?

These questions remain open for comparative research. No KnotLedger data model, architecture or implementation decision is established by this investigation.
