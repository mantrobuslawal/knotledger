# PRJ-005 - OpenStack Nova Domain Research

## 1. Purpose

This document records the investigation of engineering knowledge management practices within OpenStack Nova, contributing evidence to the as-is domain research for KnotLedger.

The investigation concerns the management of engineering knowledge, not the conceptual or implementation model of cloud computing itself.

## 2. Project Context

| Attribute | Description |
|---|---|
| Project ID | PRJ-005 |
| Project | OpenStack Nova |
| Primary Sampling Category | Open-source software engineering |
| Product Context | Compute service within OpenStack |
| Delivery Context | Community-developed software with recurring releases |
| Investigation Boundary | Nova specifications process and the 2025.1 Epoxy release, including three selected specifications and one implementation commit. |

The completed release was selected to permit examination of both delivered and undelivered proposals. The three specifications were purposefully sampled to examine implementation traceability, reprioritisation and revision history. They are not a statistically representative sample of all Nova work.

## 3. Evidence Sources

| Source ID | Evidence item | Location / revision | Coverage |
|---|---|---|---|
| SRC-001 | Nova Project Plans | [Index](https://specs.openstack.org/openstack/nova-specs/) | Priorities, release collections, backlog and abandoned specifications. |
| SRC-001 | Specification repository process | [README](https://specs.openstack.org/openstack/nova-specs/readme.html) | Specification submission, approval, implementation, deferral and review rules. |
| SRC-001 | Epoxy specification index | [2025.1 index](https://specs.openstack.org/openstack/nova-specs/specs/2025.1/index.html) | Release-specific collection and status categories. |
| SRC-001 | Epoxy template | [2025.1 template](https://specs.openstack.org/openstack/nova-specs/specs/2025.1/template.html) | Required document structure and author guidance. |
| SRC-001 | Scheduler hints specification | [Implemented specification](https://specs.openstack.org/openstack/nova-specs/specs/2025.1/implemented/show-scheduler-hints-in-server-details.html) | Problem, proposed solution, tasks and trace to blueprint. |
| SRC-001 | Unset unified limits specification | [Implemented specification](https://specs.openstack.org/openstack/nova-specs/specs/2025.1/implemented/unified-limits-nova-unset-limits.html) | Alternatives, risk considerations, related specification and revision history. |
| SRC-001 | Per-process health checks specification | [Approved specification](https://specs.openstack.org/openstack/nova-specs/specs/2025.1/approved/per-process-healthchecks.html) | Unimplemented release plan, assignments and repeat proposals. |
| SRC-023 | Scheduler hints implementation commit | [Nova commit](https://github.com/openstack/nova/commit/2db8af71dd67779295c8d128d4197eba98ed3dae), SHA 2db8af71dd67779295c8d128d4197eba98ed3dae, 2025-02-26 | Commit message, changed file inventory and patch; GitHub mirror of Nova repository. |
| SRC-024 | Nova 2025.1 series release notes | [Release notes](https://docs.openstack.org/releasenotes/nova/2025.1.html), 31.0.0 section | Published feature descriptions. |

Access date: 2026-12-13. Specification pages are identified by release and path; the implementation commit is pinned by SHA. The rendered specification collection and release notes may evolve.

The individual blueprint page could not be retrieved. Its identity and association with the specification and code change were established from the retrieved records, but its actual approval fields and event history were not independently examined. Individual Gerrit review histories and CI execution results were not obtained.

## 4. Engineering Artefacts

### 4.1 Artefact Inventory

| Artefact | Availability | Evidence |
|---|---|---|
| Project priorities / themes | Collection identified; detailed contents not sampled | SRC-001, index |
| Specification process guidance | Obtained | SRC-001, README |
| Release plan / specification index | Obtained | SRC-001, Epoxy index |
| Specification template | Obtained | SRC-001, Epoxy template |
| Design specification | Three examined | SRC-001, selected specifications |
| Blueprint | Referenced; standalone record not retrieved | SRC-001, scheduler hints; SRC-023 |
| Review record | Referenced; review history not retrieved | SRC-001, README and selected specifications |
| Commit | One examined | SRC-023 |
| Source code changes | Patch available in examined commit | SRC-023 |
| Unit and functional test changes | Present in examined commit | SRC-023 |
| API examples / schemas | Changes present in examined commit | SRC-023 |
| API reference and version history | Changes present in examined commit | SRC-023 |
| Release note source | One file added in examined commit | SRC-023 |
| Published release notes | Obtained for the selected release | SRC-024 |
| CI execution / test result | Not obtained | SRC-001, template refers to gate testing |

### 4.2 Specification Structure

The Epoxy template assembles several kinds of engineering information in one document:

| Knowledge category (research categorisation) | Examples of content |
|---|---|
| Problem and stakeholder needs | Motivation and usage scenarios |
| Solution and decision rationale | Proposed solution and alternatives |
| Impact assessment | Effects on data, APIs, security, notifications, users, performance, deployment, development and upgrades |
| Delivery planning | Assigned people, liaison and work items |
| Dependencies | Related proposals, projects and libraries |
| Verification planning | Test scenarios, environments and limitations |
| Documentation | Affected documentation and audiences |
| Provenance | References and optional revision history |

These categories describe the content of a specification, not necessarily separate artefacts or formally defined Nova object types.

### 4.3 Release Collection Counts

| Category in Epoxy index | Count |
|---|---|
| Implemented specifications | 8 |
| Approved but not implemented specifications | 3 |
| Total listed specifications | 11 |
| Release-specific template | 1 |

These are counts of entries in the published specification index at access, not counts of every blueprint, change or feature delivered in the release. Some blueprints can proceed without a specification.

### 4.4 Concrete Trace: Scheduler Hints

| Evidence element | Observed record |
|---|---|
| Design specification | Show Scheduler Hints in Server Details, listed as implemented in Epoxy. |
| Problem | API consumers could not readily retrieve existing placement hints. |
| Blueprint identifier | show-scheduler-hints-in-server-details |
| Implementation commit | 2db8af71dd67779295c8d128d4197eba98ed3dae |
| Review identity in commit message | If0070cfbc218e0515bf3b58fc8c5067ae22c7072 |
| Delivered API microversion | 2.100, recorded in the commit patch. |
| Test changes | Unit test and functional API sample test files. |
| Documentation changes | API reference, API samples and version history. |
| Release note | Source file added in the commit; a corresponding feature description appears in the 31.0.0 release notes. |

Evidence: SRC-001, scheduler hints specification; SRC-023; SRC-024, 31.0.0 New Features.

The specification describes returning the information in two GET responses in its REST API impact section, whereas the commit and published release notes describe four response contexts, additionally including update and rebuild. This is evidence of a difference in documented scope, not proof of an unauthorised change or an explanation of how the difference arose.

The commit changes 30 files. A changed file count is not a count of independent requirements, test cases or artefacts of conceptual importance.

## 5. Domain Concepts

| Concept | Description in this research context | Evidence |
|---|---|---|
| Project | Organised undertaking maintaining the product. | SRC-001 |
| Release | Identified delivery cycle / version context. | SRC-001; SRC-024 |
| Priority | Agreed area of focus for a cycle. | SRC-001, index |
| Blueprint | Identified feature proposal and tracking record. | SRC-001, README |
| Specification | Reviewed description of a proposed engineering change. | SRC-001 |
| Problem | Situation motivating an engineering change. | SRC-001, template |
| Use case | Desired interaction or capability from an actor perspective. | SRC-001, template |
| Proposed change | Intended technical approach. | SRC-001, template |
| Alternative | Other possible approach considered. | SRC-001, selected specifications |
| Impact | Anticipated consequence of a proposed change. | SRC-001, template |
| Approval | Decision concerning technical definition or release direction. | SRC-001, README |
| Review | Evaluation of proposed engineering work. | SRC-001, README |
| Work item | Planned portion of feature implementation. | SRC-001, template |
| Dependency | Relationship to other work or enabling capability. | SRC-001, template |
| Assignment | Association of a person with responsibility for work. | SRC-001, template |
| Test scenario | Situation intended to be verified. | SRC-001, template |
| Test artefact | Implementation of a verification activity. | SRC-023 |
| Commit | Identifiable recorded repository change. | SRC-023 |
| Code change | Modification of implementation files. | SRC-023 |
| Release note | Communication of changes associated with a release. | SRC-023; SRC-024 |
| Revision | Recorded evolution of a specification. | SRC-001, selected specifications |
| Backlog | Collection of proposals not currently allocated for delivery. | SRC-001, README |
| Reference | Link to another source of relevant information. | SRC-001; SRC-023 |

These are candidate conceptual nouns and information elements for later consolidation, not proposed software classes or an approved KnotLedger taxonomy.

## 6. Actors and Activities

| Actor or role | Activities | Evidence |
|---|---|---|
| Community / project team | Discuss priorities and release direction. | SRC-001, index and README |
| Specification author | Describe a problem, proposal, impacts and delivery plan; submit for review. | SRC-001, template and README |
| Specification core reviewer | Evaluate proposed design and participate in approval. | SRC-001, README |
| Primary assignee | Lead implementation of assigned work. | SRC-001, template |
| Other contributor | Participate in implementation. | SRC-001, template; health checks |
| Feature liaison | Support contributors, advocate for work and facilitate reviews. | SRC-001, README |
| Nova maintainer | Record implementation status after feature code is merged. | SRC-001, README |
| Operator / cloud administrator | Express operational needs and consume feature documentation. | SRC-001, scheduler hints and unified limits |
| External project contributor | Participate in work affecting related components. | SRC-001, template and scheduler hints |

| Finding ID | Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-005-FND-001 | A structured release collection is maintained separately from the product source repository. | Observed | SRC-001; SRC-023 |
| PRJ-005-FND-002 | The specification includes several kinds of engineering knowledge in one reviewed document. | Observed | SRC-001, template and samples |
| PRJ-005-FND-003 | Feature planning records identify a primary assignee and can list additional contributors. | Observed | SRC-001, health checks |
| PRJ-005-FND-004 | A feature liaison can support delivery and review without being a separate person from the assignee. | Observed / prescribed | SRC-001, unified limits and README |
| PRJ-005-FND-005 | Different stakeholder roles provide the context for feature use cases. | Observed | SRC-001, scheduler hints |
| PRJ-005-FND-006 | Both testing and documentation work can appear within implementation planning. | Observed | SRC-001, scheduler hints |

## 7. Relationships and Multiplicities

### 7.1 Relationship Findings

| Finding ID | Related concepts | Relationship | Classification | Evidence |
|---|---|---|---|---|
| PRJ-005-FND-007 | Project and release | Project maintains specifications across release cycles. | Observed | SRC-001, index |
| PRJ-005-FND-008 | Release and specification | A release index groups proposals by implementation outcome. | Observed | SRC-001, Epoxy index |
| PRJ-005-FND-009 | Specification and blueprint | Specification references the blueprint identifier. | Observed | SRC-001, scheduler hints |
| PRJ-005-FND-010 | Blueprint and commit | Commit explicitly identifies the implemented blueprint. | Observed | SRC-023 |
| PRJ-005-FND-011 | Specification and work item | Planned work is decomposed into multiple entries. | Observed | SRC-001, scheduler hints |
| PRJ-005-FND-012 | Specification and related specification | A proposal can refer to an earlier or related proposal. | Observed | SRC-001, unified limits |
| PRJ-005-FND-013 | Specification and review | A proposed specification is evaluated through a review process. | Prescribed | SRC-001, README |
| PRJ-005-FND-014 | Commit and test artefact | Implementation changes can be recorded with related test changes. | Observed | SRC-023 |
| PRJ-005-FND-015 | Commit and release note | A code commit may also introduce release communication content. | Observed | SRC-023 |
| PRJ-005-FND-016 | Release note source and published release note | The examined source entry corresponds to a feature description in published release documentation. | Observed correspondence | SRC-023; SRC-024 |

### 7.2 Observed Counts

| Collection or association | Count within examined evidence | Interpretation |
|---|---|---|
| Epoxy release to listed specifications | 11 | Eight implemented and three approved but not implemented. |
| Scheduler hints specification to explicitly identified blueprint | 1 | This example does not establish a universal one-to-one rule. |
| Scheduler hints specification to listed work items | 5 | Entries may encompass multiple implementation changes. |
| Unified limits specification to listed work items | 2 | Demonstrates variation in planning granularity. |
| Health checks specification to listed work items | 7 | Planned items are not verified completed tasks. |
| Health checks specification to named implementation contributors | 2 | One primary assignee and one other named contributor. |
| Health checks specification to recorded release-history entries | 5 | Initial introduction and four subsequent proposals. |
| Scheduler hints commit to changed files | 30 | Includes code, tests, API documentation and release note. |

No universal multiplicities are inferred from these counts. For example, the process allows a blueprint without a full specification in particular circumstances, and a feature may require multiple code reviews.

## 8. Knowledge Lifecycle

| Finding ID | Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-005-FND-017 | A proposed specification progresses through design review and can enter the approved collection. | Prescribed | SRC-001, README |
| PRJ-005-FND-018 | Technical design approval and commitment to implement in a specific release are separately recorded decisions. | Prescribed | SRC-001, README |
| PRJ-005-FND-019 | Blueprint implementation status is updated after feature code is merged. | Prescribed | SRC-001, README |
| PRJ-005-FND-020 | The health checks proposal remained in the approved but not implemented Epoxy collection despite repeated presentation in earlier cycles. | Observed | SRC-001, health checks history and index |
| PRJ-005-FND-021 | Unified limits was introduced in 2024.2 and re-proposed with changes in 2025.1 before appearing in the implemented collection. | Observed | SRC-001, unified limits history |
| PRJ-005-FND-022 | Implemented specifications are relocated at cycle end, with redirects intended to preserve earlier references. | Prescribed | SRC-001, README |
| PRJ-005-FND-023 | The scheduler hints specification, commit and release note record a trace from proposal to published delivery description. | Observed | SRC-001; SRC-023; SRC-024 |

The documented lifecycle includes backlog and abandonment routes as well as progression toward implementation. A proposal may return for review, rather than advancing monotonically. The health checks example is limited to its observed Epoxy status; its eventual outcome in later releases was not assessed.

## 9. Domain Rules and Constraints

| Finding ID | Rule or convention | Classification | Evidence |
|---|---|---|---|
| PRJ-005-FND-024 | Specification file naming is aligned with the associated blueprint identifier. | Prescribed | SRC-001, template |
| PRJ-005-FND-025 | Specification sections are retained even where their content is not applicable. | Prescribed | SRC-001, template |
| PRJ-005-FND-026 | Previously approved but unfinished specifications require renewed approval for a subsequent release. | Prescribed | SRC-001, README |
| PRJ-005-FND-027 | Small eligible changes can proceed using a blueprint without a full specification following discussion and approval. | Prescribed | SRC-001, README |
| PRJ-005-FND-028 | Certain cross-project dependencies can prevent a specification from merging until enabling code is merged. | Prescribed | SRC-001, README |
| PRJ-005-FND-029 | API changes receive additional scrutiny and must address API consequences explicitly. | Prescribed | SRC-001, template |
| PRJ-005-FND-030 | Backlog abandonment should record the reason and update history; old references are preserved through redirects. | Prescribed | SRC-001, README |

These are Nova-specific governance conventions, not established general software engineering rules.

## 10. Knowledge Management Challenges

| Finding ID | Challenge or implication | Classification | Evidence |
|---|---|---|---|
| PRJ-005-FND-031 | Understanding a feature's evolution may require joining knowledge across the specification repository, blueprint tracker, code repository and release documentation. | Inferred | SRC-001; SRC-023; SRC-024 |
| PRJ-005-FND-032 | Approval alone is insufficient evidence of delivery; release context and the type of approval matter. | Inferred | SRC-001, README and Epoxy index |
| PRJ-005-FND-033 | Re-proposed specifications can create multiple release-specific records for continuing work, making identity and revision interpretation important. | Inferred | SRC-001, health checks and previously approved specifications policy |
| PRJ-005-FND-034 | A difference exists between described API scope in the scheduler hints specification and the implementation/release records; reconciliation may require review history. | Observed difference; inferred implication | SRC-001, scheduler hints; SRC-023; SRC-024 |
| PRJ-005-FND-035 | Explicitly absent impacts or dependencies must be interpreted differently from missing information. | Inferred | SRC-001, template and selected specifications |

These are analytical observations, not claims that Nova has an ineffective knowledge management process.

## 11. Research Objective Coverage

| Objective | Coverage | Commentary |
|---|---|---|
| ROBJ-001 | Supported | Specifications, templates, commits, tests and release notes identified. |
| ROBJ-002 | Supported | Author, reviewer, assignee, liaison, maintainer and stakeholder roles identified. |
| ROBJ-003 | Supported | Prescribed review and delivery workflow and concrete cross-artefact implementation trace identified. |
| ROBJ-004 | Supported | Associations and observed counts established for a bounded sample. |
| ROBJ-005 | Supported | Release-specific approval, re-proposal and implementation progression evidenced; full approval history unavailable. |
| ROBJ-006 | Supported | Naming, structured documentation, reapproval and dependency rules identified. |
| ROBJ-007 | Pending comparative analysis | Comparison with other investigated projects remains outstanding. |
| ROBJ-008 | Partially supported | Potential challenges concerning distributed knowledge, identity, status and divergence identified. |

Coverage describes the contribution of this investigation, not achievement of the overall research objectives.

## 12. Findings and Outstanding Questions

### 12.1 Summary

Nova provides an example of enhancement-driven software development where a single design specification captures problem context, intended behaviour, alternatives, impacts, ownership, planning and verification intentions. Related records are maintained across several distinct systems.

The sampled release illustrates that design approval and delivery are different states, and that a feature can be re-proposed across release cycles. An actual implementation commit provides direct evidence of explicit blueprint traceability and of code, test and documentation changes recorded together.

The investigation does not establish that every proposed test was implemented or passed, that every work item was completed, or that a published release note proves successful operation in all environments.

### 12.2 Outstanding Questions

- What are the actual blueprint approval events and review decisions for the scheduler hints feature?
- How are revisions across successive release-specific copies linked in practice?
- How do review comments and rejected alternatives inform later changes to an approved design?
- How many commits and external project changes ultimately implement each selected feature?
- Where are test execution results retained and how do they relate to the particular change?
- How was the difference in scheduler hints API scope between specification and implementation agreed?
- How are requirements and fixes handled when no full specification is required?

These questions remain open. Findings are retained for subsequent cross-project comparison before developing the consolidated as-is conceptual domain model.
