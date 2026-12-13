# PRJ-007 - RTEMS Domain Research

## 1. Purpose

This document records an investigation into requirements engineering, specification management and qualification-related knowledge within the RTEMS project.

It contributes evidence to the as-is domain research for KnotLedger. It distinguishes documented practices, actual repository records and analytical findings. It does not establish an RTEMS qualification assessment or propose a KnotLedger implementation.

## 2. Project Context

| Attribute | Description |
|---|---|
| Project ID | PRJ-007 |
| Project | Real-Time Executive for Multiprocessor Systems (RTEMS) |
| Primary Sampling Category | Formal requirements engineering and open-source software pre-qualification |
| Product Context | Real-time operating system |
| Delivery Context | Open-source product development, with reusable technical evidence supporting downstream qualification |
| Investigation Boundary | RTEMS Software Engineering documentation; selected specification items and tooling in the rtems-central repository; two corresponding files in the RTEMS source repository. |

The pre-qualification effort aims to make reusable technical information available for subsequent system-specific qualification. It does not itself establish that RTEMS is qualified for any particular target system or standard.

Two deliberately selected examples were examined:

- A board-specific hardware erratum and its inspection evidence.
- A timer creation action requirement and its generated validation test.

These cases illustrate different validation approaches and relationships. They are not statistically representative of the complete RTEMS specification.

## 3. Evidence Sources

| Source ID | Evidence item | Location / revision | Investigation coverage |
|---|---|---|---|
| SRC-003 | RTEMS Software Engineering | [Engineering manual](https://docs.rtems.org/docs/main/eng/), 7.5ece2a4, 2026-06-12 | Overall engineering guidance and qualification context. |
| SRC-003 | Pre-qualification | [Chapter 4](https://docs.rtems.org/docs/main/eng/prequalification.html) | Purpose, responsibilities and qualification boundaries. |
| SRC-003 | Requirements for Requirements | [Section 5.1](https://docs.rtems.org/docs/main/eng/req/req-for-req.html) | Identification, wording, justification and validation rules. |
| SRC-003 | Specification Items | [Section 5.2](https://docs.rtems.org/docs/main/eng/req/items.html) | Types, attributes, specialised links, validation evidence and external references. |
| SRC-003 | Traceability | [Section 5.3](https://docs.rtems.org/docs/main/eng/req/traceability.html) | History, directional traceability and links to architecture and design. |
| SRC-003 | Requirement Management | [Section 5.4](https://docs.rtems.org/docs/main/eng/req/management.html) | Change review, user approvals and obsolescence. |
| SRC-003 | Tooling | [Section 5.5](https://docs.rtems.org/docs/main/eng/req/tooling.html) | Tool requirements, alternatives, limitations and decision. |
| SRC-003 | How-To | [Section 5.6](https://docs.rtems.org/docs/main/eng/req/howto.html) | Graph views, specification verification, configuration and generated artefacts. |
| SRC-003 | Core Qualification Artifacts | [Appendix 14](https://docs.rtems.org/docs/main/eng/appendix-a.html) | Conventional engineering document categories and the rationale for consolidation. |
| SRC-029 | RTEMS specification and qualification tooling | [rtems-central repository](https://github.com/RTEMS/rtems-central); official location identified by SRC-003: https://gitlab.rtems.org/rtems/prequal/rtems-central.git | Repository README, nine specification items, graph viewing and specification checking tools. |
| SRC-030 | RTEMS source repository | [RTEMS source repository](https://github.com/RTEMS/rtems) | Generated timer validation test and board-specific assembly source file. |

Access date: 2026-12-13. The manual has an identified documentation version; the retrieved repository records are identified individually by path and Git blob SHA below.

The accessed GitHub repositories are public project repositories; the official GitLab repository was identified through the manual but not independently compared. The retrieved records come from different repositories and default-branch snapshots. Their common qualification baseline, release alignment and submodule revision were not established.

The rtems-central README describes its specification as a prototype / partial specification. Documentation itself describes qualification work as ongoing. Findings must not be generalised to all current RTEMS development or qualification activities.

## 4. Engineering Artefacts

### 4.1 Artefact Inventory

| Artefact | Availability | Evidence |
|---|---|---|
| Engineering process guidance | Obtained | SRC-003 |
| Pre-qualification approach | Obtained | SRC-003, Chapter 4 |
| Requirement item | Examined in YAML | SRC-029 |
| Interface specification item | Examined in YAML | SRC-029 |
| Validation evidence item | One inspection record examined | SRC-029 |
| Functional action specification and test definition | One examined | SRC-029 |
| Source code | One referenced assembly file examined | SRC-030 |
| Generated validation test | One source file examined | SRC-030 |
| Specification type definitions | Documented schema examined | SRC-003, Section 5.2 |
| Tool evaluation and decision rationale | Obtained | SRC-003, Section 5.5 |
| Graph viewing and specification checking tool | Source files examined; tools not executed | SRC-029 |
| Qualification artefact outline | Obtained | SRC-003, Appendix 14 |
| Actual independent qualification assessment | Not obtained | SRC-003, Chapter 4 outlines distinction |
| Test execution results | Not obtained for the examined test | SRC-030 |

### 4.2 Conventional Qualification Artefacts

Appendix 14 identifies a subset of conventional qualification artefacts, grouped in four categories. The following are paraphrased descriptions of the listed entries.

| Category | Listed entries |
|---|---|
| Requirements | Requirements specification and management; requirements traceability matrix; validation |
| Design and implementation | Development or management plan; configuration management plan; implementation; coding standards report; release version description |
| Testing and assurance | Test plan; assurance/testing procedures; change/problem report; schedule; test report or verification results |
| Usability | User manual |

There are 14 rows in the source table across these four categories (3, 5, 5 and 1 respectively). These are selected artefact categories, not an inventory of fourteen completed project documents, and not a complete qualification baseline.

The appendix describes consolidating the information purposes into one evolving qualification outline to reduce the maintenance burden for an open-source project. This is documentation of an intended approach, not confirmation that every required artefact has been completed.

### 4.3 Sampled Specification Items

All paths below are relative to the rtems-central repository (SRC-029). The UID is derived from the documented specification base path convention.

| Repository path | Absolute UID | Git blob SHA |
|---|---|---|
| spec/req/root.yml | /req/root | 0cb3ba691ccbc131c08f10b6c001c8d5b7542be4 |
| spec/req/errata.yml | /req/errata | 27697b37022daeb8cfc4093b47645e855ee2e401 |
| spec/bsp/sparc/leon3/req/errata-gr712rc-08.yml | /bsp/sparc/leon3/req/errata-gr712rc-08 | 2cc40d93fdc94c0ca492b68f225d4457c0ba04da |
| spec/bsp/sparc/leon3/req/idle-task-power-down.yml | /bsp/sparc/leon3/req/idle-task-power-down | a1c0b806283d5e8297b9efdec44eef070491aa7d |
| spec/bsp/sparc/leon3/req/idle-task-power-down-errata.yml | /bsp/sparc/leon3/req/idle-task-power-down-errata | 5dcd760c536aae9a5f142dce0ce09ed3c3371b6f |
| spec/bsp/sparc/leon3/if/group.yml | /bsp/sparc/leon3/if/group | 6a2c6e5202bedd3e5a868b932903f34de844fc82 |
| spec/bsp/sparc/leon3/val/errata-gr712rc-08.yml | /bsp/sparc/leon3/val/errata-gr712rc-08 | c545ca8c7fd56cf9a3ffe704fc5fea708cba1680 |
| spec/rtems/timer/req/create.yml | /rtems/timer/req/create | ad8474686c25c874aba90c8937761a9591666aaa |
| spec/rtems/timer/if/create.yml | /rtems/timer/if/create | 9b09d3fe7bacbcaf8affa2e34dc06711bed1359c |

The nine sampled items comprise seven requirement items, one interface item and one validation item, according to their actual type attributes. Directory names alone do not identify their types: the sampled group under an interface directory declares itself a non-functional requirement.

### 4.4 Concrete Trace A: Hardware Erratum and Inspection

The following associations were observed in the YAML records:

| Source item | Relationship | Target |
|---|---|---|
| /req/errata | requirement-refinement | /req/root |
| /bsp/sparc/leon3/req/errata-gr712rc-08 | requirement-refinement | /req/errata |
| /bsp/sparc/leon3/req/errata-gr712rc-08 | requirement-refinement | /bsp/sparc/leon3/if/group |
| /bsp/sparc/leon3/val/errata-gr712rc-08 | validation | /bsp/sparc/leon3/req/errata-gr712rc-08 |
| /bsp/sparc/leon3/val/errata-gr712rc-08 | validation | /bsp/sparc/leon3/req/idle-task-power-down |
| /bsp/sparc/leon3/val/errata-gr712rc-08 | validation | /bsp/sparc/leon3/req/idle-task-power-down-errata |
| /bsp/sparc/leon3/val/errata-gr712rc-08 | external file reference | bsps/sparc/leon3/start/bspidle.S |

Relative UIDs have been resolved to absolute UIDs for this table. Other links and referenced concepts exist; this is a partial trace, not an exhaustive graph.

The validation record declares inspection as the method and provides explanatory evidence. Its external file reference includes a path and a recorded SHA-256 content fingerprint.

A current copy of the referenced assembly file was located in SRC-030. The source describes the applicable workaround but its implementation differs in detail from the earlier inspection description. No conclusion about correctness or suitability of either version is made.

#### Content Fingerprint Check

| Attribute | Value |
|---|---|
| Referenced file | bsps/sparc/leon3/start/bspidle.S |
| Recorded SHA-256 (URL-safe Base64) | gmJydgDbHmV9_F0Ru0dQ_v78f8_UXwEKnAp5LpQVn98= |
| Retrieved source Git blob SHA | 46101c4c26be79279cc807253ddbdb851f788e86 |
| Retrieved file length | 3020 bytes |
| Computed SHA-256 (URL-safe Base64) | Y0u9jn2xKDBO0RjFkojUezUuQmBqcmpP6MV7n20aIIM= |
| Comparison result | Different |

Method: retrieve the source file using Base64 transport, decode the complete 3020-byte payload, verify its Git blob SHA against the returned SHA, calculate SHA-256 over those raw bytes and encode in URL-safe Base64. Compare against the inspection record's stored value.

This establishes a mismatch between the retrieved file and the recorded fingerprint. It does not determine whether the inspection was stale within its original baseline, whether the record was superseded, or whether the currently retrieved file is compliant. The exact referenced historical file revision was not recovered.

### 4.5 Concrete Trace B: Timer Creation Action Requirement

| Element | Observed evidence |
|---|---|
| Interface specification | /rtems/timer/if/create, identifies the timer creation function. |
| Action requirement | /rtems/timer/req/create, links to that interface using the interface-function role. |
| Pre-conditions | Three condition groups, with two named states in each. |
| Post-conditions | Three condition groups containing four, two and two named states respectively. |
| Transition map | One top-level descriptor with conditional outcome mapping. |
| Verification definition | Test action, setup, checks, support and cleanup embedded in the action requirement. |
| Generated test target | testsuites/validation/tc-timer-create.c |
| Retrieved test source | [RTEMS generated test](https://github.com/RTEMS/rtems/blob/main/testsuites/validation/tc-timer-create.c), blob 29ecf7aefd55b086f3f720ced7a9b308b558af65 |

Evidence: SRC-029 sampled timer items; SRC-030 first 100 lines of generated test source; SRC-003 Section 5.6.

The generated source identifies itself as generated and contains a Doxygen group reference to the exact requirement UID. The pre-condition state identifiers in the retrieved excerpt correspond to those in the YAML. The entire test was not examined or run, and generation was not reproduced.

The action requirement illustrates a single structured item that combines multiple individual behavioural statements and test information. One file therefore cannot automatically be equated with one atomic natural-language requirement or one test case.

## 5. Domain Concepts

| Concept | Description within this investigation | Evidence |
|---|---|---|
| Specification item | Identifiable structured engineering knowledge entry. | SRC-003; SRC-029 |
| Item type | Classification determining applicable attributes and rules. | SRC-003 |
| Requirement | Specialised specification item expressing required properties or behaviour. | SRC-003; SRC-029 |
| Functional requirement | Required behaviour or functionality. | SRC-029 |
| Non-functional requirement | Required design or other non-functional property. | SRC-029 |
| Interface specification | Description of an exposed software interface. | SRC-029 |
| Constraint | Limitation associated with engineering behaviour or applicability. | SRC-003; SRC-029 |
| Attribute | Named information associated with a specification item. | SRC-003 |
| Identifier | Value distinguishing an item in a defined namespace. | SRC-003 |
| Link | Directed association to another item. | SRC-003; SRC-029 |
| Link role | Meaning assigned to a link. | SRC-003; SRC-029 |
| Applicability condition | Expression determining inclusion under a configuration. | SRC-003; SRC-029 |
| Rationale | Explanation for a requirement or technical decision. | SRC-003 |
| External reference | Association with an object outside the specification collection. | SRC-003; SRC-029 |
| Validation evidence | Information supporting assessment of a requirement. | SRC-003; SRC-029 |
| Validation method | Approach used to obtain or express validation evidence. | SRC-003 |
| Pre-condition / post-condition | State before or after a defined action. | SRC-029 |
| Transition | Association of input conditions with expected outcomes. | SRC-029 |
| Test definition | Instructions and expected checks for verification. | SRC-029 |
| Generated artefact | File or document derived from specification knowledge. | SRC-003; SRC-030 |
| Content fingerprint | Recorded hash identifying particular content. | SRC-003; SRC-029 |
| Revision | Recorded evolution of a specification or implementation. | SRC-003 |
| Approval | Acceptance of engineering content by an authorised party in a context. | SRC-003 |
| Qualification baseline | Defined technical information relevant to qualification of a system. | SRC-003, Chapter 4 and Section 5.4 |
| Obsolescence | Retained identity of a requirement no longer applicable. | SRC-003, Section 5.4 |

These concepts are research candidates. RTEMS implements a formal type system, but the table does not prescribe a KnotLedger type hierarchy, software class structure, storage format or API.

## 6. Actors and Activities

| Actor / role | Activities | Evidence |
|---|---|---|
| RTEMS user | Consume operating system and supporting technical information; may adopt and approve requirements for a downstream system. | SRC-003, Chapter 4 and Section 5.4 |
| RTEMS developer | Propose and maintain changes to code, requirements, tests and documentation. | SRC-003, Section 5.4 |
| Maintainer | Review significant changes in the documented approval process. | SRC-003, Section 5.4 |
| Independent reviewer | Provide a review perspective sufficiently separate from the author for significant requirement changes. | SRC-003, Section 5.4 |
| Qualification contributor / consultant | Tailor technical information and assist system-specific assessment. | SRC-003, Chapter 4 |
| Independent verification authority | May use user-specific requirement approval information. | SRC-003, Section 5.4 |
| Specification tooling | Derive views, check item structure and generate source or documentation files. | SRC-003, Section 5.6; SRC-029 |

The role of a tool is included as an automated participant in the described workflow, not as a human stakeholder.

| Finding ID | Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-007-FND-001 | Conventional qualification artefact purposes can be consolidated into a single evolving document outline. | Observed documented approach | SRC-003, Appendix 14 |
| PRJ-007-FND-002 | Pre-qualification knowledge and qualification of a specific system are different undertakings. | Prescribed scope | SRC-003, Chapter 4 |
| PRJ-007-FND-003 | Requirements are treated as one specialisation of a broader specification item concept. | Observed / prescribed | SRC-003, Sections 5.2–5.3; SRC-029 |
| PRJ-007-FND-004 | A user of a shared product may maintain downstream approvals independently of project-level approval. | Prescribed / envisaged | SRC-003, Section 5.4 |
| PRJ-007-FND-005 | Different human and automated participants contribute to requirement changes, review, validation and generated documentation. | Prescribed and supported by observed artefacts | SRC-003; SRC-029; SRC-030 |
| PRJ-007-FND-006 | Item type is explicitly represented and is not necessarily inferable from the containing directory name. | Observed | SRC-029, LEON3 group item |

## 7. Relationships and Multiplicities

### 7.1 Relationship Findings

| Finding ID | Related concepts | Relationship | Classification | Evidence |
|---|---|---|---|---|
| PRJ-007-FND-007 | Requirement and parent requirement | Lower-level requirement refines higher-level requirement. | Observed | SRC-029, errata items |
| PRJ-007-FND-008 | Requirement and multiple parent items | A sampled requirement links to two higher-level items using the refinement role. | Observed | SRC-029, specific erratum |
| PRJ-007-FND-009 | Validation item and requirement | Inspection evidence links to requirement items with the validation role. | Observed | SRC-029, LEON3 validation |
| PRJ-007-FND-010 | Validation item and external file | Inspection record references source file and recorded content hash. | Observed | SRC-029, LEON3 validation |
| PRJ-007-FND-011 | Action requirement and interface | Action requirement is associated with an interface operation by a typed link. | Observed | SRC-029, timer items |
| PRJ-007-FND-012 | Interface and constraints | Timer interface references five constraint items. | Observed | SRC-029, timer interface |
| PRJ-007-FND-013 | Action requirement and generated test | Requirement declares a test target; corresponding generated source identifies the requirement UID. | Observed | SRC-029; SRC-030 |
| PRJ-007-FND-014 | Item and attribute reference | An item can reference an attribute within another item, not only the item as a whole. | Observed | SRC-029, timer items |
| PRJ-007-FND-015 | Requirement and architecture/design | Documentation prescribes a mechanism for connecting code documentation to requirement identifiers. | Prescribed | SRC-003, Section 5.3.4 |
| PRJ-007-FND-016 | Child and parent traversal | Reverse traversal can be derived from explicitly recorded forward links. | Prescribed | SRC-003, Section 5.3 |

### 7.2 Observed Counts and Documented Multiplicity

| Association | Count or rule | Evidence classification |
|---|---|---|
| Root requirement to stored parent links | 0 | Observed, SRC-029 |
| General errata requirement to refinement links | 1 | Observed, SRC-029 |
| Specific hardware erratum to refinement links | 2 | Observed, SRC-029 |
| Board inspection item to explicit validation links | 3 | Observed, SRC-029 |
| Board inspection item to external file references | 1 | Observed, SRC-029 |
| Timer action requirement to explicit interface links | 1 | Observed, SRC-029 |
| Timer interface to constraint links | 5 | Observed, SRC-029 |
| Timer action requirement to pre-condition groups / post-condition groups | 3 / 3 | Observed, SRC-029 |
| Timer action requirement to named pre-condition states / post-condition states | 6 / 8 | Observed, SRC-029 |
| Timer action requirement to declared generated test target | 1 | Observed, SRC-029 |
| Requirement to validating specification items | One or more | Prescribed, SRC-003 Section 5.1.9 |
| Non-test validation item to validated requirement | Exactly one validation link | Prescribed, SRC-003 Section 5.2.2.49 |

#### Observed Difference from Documented Rules

The inspected validation item has three validation links, while the engineering manual's validation item type states that exactly one such link is required.

Likewise, the identification guidance favours relative link identifiers, but the sampled hardware erratum uses both relative and absolute targets. The link schema permits both absolute and relative UIDs; the distinction between preferred practice and valid representation must be preserved.

These differences are recorded, not resolved. They could reflect version differences, documentation evolution, exceptions or inconsistent practices. The specification verifier was not executed and a shared baseline was not established. No universal multiplicities are inferred from observed counts.

## 8. Knowledge Lifecycle

| Finding ID | Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-007-FND-017 | Specification history is intended to be retained in Git rather than solely in a document history table. | Prescribed | SRC-003, Section 5.3.1 |
| PRJ-007-FND-018 | Requirement creation and modification use the engineering review process. | Prescribed | SRC-003, Section 5.4 |
| PRJ-007-FND-019 | Downstream users may need to associate approval with determinative content of a particular requirement or evidence version. | Prescribed / envisaged | SRC-003, Section 5.4 |
| PRJ-007-FND-020 | Changes in determinative content are intended to invalidate earlier references to that content. | Prescribed | SRC-003, Section 5.4 |
| PRJ-007-FND-021 | A sampled inspection record preserves the source file's path and content fingerprint, allowing comparison with later retrieved content. | Observed | SRC-029; SRC-030 |
| PRJ-007-FND-022 | The computed hash of the retrieved assembly file differs from the fingerprint stored in the inspection record. | Observed through calculation | Section 4.4; SRC-029; SRC-030 |
| PRJ-007-FND-023 | The documented generation workflow propagates changes into source and documentation repositories and subjects those changes to normal review. | Prescribed | SRC-003, Section 5.6 |
| PRJ-007-FND-024 | Requirements are to be marked obsolete rather than removed, protecting identifier history and preventing reuse. | Prescribed | SRC-003, Section 5.4.4 |

The prescribed lifecycle can therefore be characterised as creation, review, configuration-managed change, derivation, validation and eventual obsolescence. This is a description of documented practices, not an observed complete event history of an individual requirement.

## 9. Domain Rules and Constraints

| Finding ID | Rule or convention | Classification | Evidence |
|---|---|---|---|
| PRJ-007-FND-025 | Requirements have unique identifiers derived from the specification path convention. | Prescribed and illustrated | SRC-003, Section 5.1; SRC-029 |
| PRJ-007-FND-026 | Item attributes are governed by the applicable item type. | Prescribed | SRC-003, Section 5.2 |
| PRJ-007-FND-027 | Links have explicitly identified meanings and can carry additional role-specific information. | Prescribed and illustrated | SRC-003, Section 5.2; SRC-029 |
| PRJ-007-FND-028 | Configuration expressions may determine the applicability of an item or of parts of an item. | Prescribed and illustrated | SRC-003, Section 5.6; SRC-029 |
| PRJ-007-FND-029 | Requirements should have traceability in both directions and validation evidence through designated relationships. | Prescribed | SRC-003, Sections 5.1.9 and 5.3 |
| PRJ-007-FND-030 | Validation methods include tests and non-test approaches such as analysis, inspection and design review, represented differently. | Prescribed and illustrated | SRC-003, Section 5.2; SRC-029 |
| PRJ-007-FND-031 | External file references include a SHA-256 hash of the referenced content. | Prescribed and illustrated | SRC-003, Section 5.2.3.43; SRC-029 |
| PRJ-007-FND-032 | Significant changes require maintainer review and should also receive sufficiently independent review. | Prescribed | SRC-003, Section 5.4 |
| PRJ-007-FND-033 | Requirement refinement views are intended to be cycle-free; selected link roles determine the relevant graph view. | Prescribed | SRC-003, Sections 5.5–5.6 |

These rules belong to RTEMS. They are not adopted as universal engineering rules or KnotLedger requirements at this research stage.

## 10. Knowledge Management Challenges

### 10.1 Observations from RTEMS Tool Evaluation

The manual records eight candidate tools considered during an earlier evaluation. Doorstop and rmToo were regarded as leading candidates, with Doorstop selected for initial investigation. RTEMS subsequently decided to develop custom tooling.

Reported limitations included requirements-centric mandatory attributes, insufficient semantic flexibility for links, restrictions on mixing item specialisations, limited type-aware checks and difficulties with identifier structure.

This is the project's historical assessment of its own needs and the tools available at the time. It is not a contemporary product comparison or a finding that the same limitations apply to current versions of those tools.

The how-to describes graph views selected by relationship role, generation of code and documentation and structural checks. The retrieved rtems-central source confirms that graph-viewing and specification-checking utilities exist. These tools were not executed during this investigation.

Examined tooling records (SRC-029):

| File | Git blob SHA |
|---|---|
| README.md | 6c0a69e303fb6823708c8005ebbf833c972ddd8b |
| specview.py | 5ebdd320d9dcebeaf78e3520401028700daf4786 |
| specverify.py | 3d73cfba9c6b8f59d6a5e9b52b5d8c7d548267e3 |

### 10.2 Analytical Findings

| Finding ID | Challenge or implication | Classification | Evidence |
|---|---|---|---|
| PRJ-007-FND-034 | Identical item identifiers across time do not alone establish identical content; version-sensitive references may be necessary to assess evidence relevance. | Inferred | SRC-003, Section 5.4; Section 4.4 |
| PRJ-007-FND-035 | A single item may contain multiple behavioural statements and verification definitions, making file-level counts insufficient for requirement or test coverage analysis. | Inferred | SRC-029, timer action item |
| PRJ-007-FND-036 | Documented cardinality and observed repository links differ in the inspected validation example; a model derived solely from the manual would miss that variation. | Observed difference; inferred implication | SRC-003, Section 5.2.2.49; SRC-029 |
| PRJ-007-FND-037 | The same item collection can support different graph views by selecting link semantics. | Prescribed / inferred implication | SRC-003, Section 5.6; SRC-029, specview.py |
| PRJ-007-FND-038 | Configuration-dependent applicability can affect which requirements, relationships and evidence are relevant to a particular assessment. | Inferred | SRC-003, Section 5.6; SRC-029 |
| PRJ-007-FND-039 | Cross-repository generation and review require knowledge of the relevant input and output versions to reproduce a historical baseline. | Inferred | SRC-003, Section 5.6; SRC-029; SRC-030 |
| PRJ-007-FND-040 | RTEMS documents experience of adapting a requirements-specific tool to broader specification management and ultimately finding that insufficient for its needs. | Observed documented decision | SRC-003, Section 5.5 |

These are observations and implications for subsequent domain comparison, not a conclusion that RTEMS practices are ineffective or that its approach should be copied into KnotLedger.

## 11. Research Objective Coverage

| Objective | Coverage | Commentary |
|---|---|---|
| ROBJ-001 | Supported | Requirement, interface, validation, generated test, conventional artefact and tooling records identified. |
| ROBJ-002 | Supported | Developer, maintainer, reviewer, downstream user and qualification roles identified. |
| ROBJ-003 | Supported | Documented change, validation and generation workflow examined; two concrete traces sampled. |
| ROBJ-004 | Supported | Typed associations and observed counts compared against prescribed cardinalities. |
| ROBJ-005 | Partially supported | Version-sensitive evidence, history and obsolescence rules identified; original historical baseline not recovered. |
| ROBJ-006 | Supported | Identity, applicability, type, relationship and validation conventions identified. |
| ROBJ-007 | Pending comparative analysis | Requires consolidation across investigated projects. |
| ROBJ-008 | Supported | Tool selection rationale, hash mismatch and documented versus observed differences identified within the bounded sample. |

Coverage describes this investigation's contribution, not achievement of the overall research objectives.

## 12. Findings and Outstanding Questions

### 12.1 Summary

RTEMS provides a formally structured example of engineering knowledge management which uses identifiable specification items, typed links, configuration-dependent applicability, generation of derived artefacts and version-sensitive evidence.

The pre-qualification context distinguishes reusable master engineering knowledge from downstream, system-specific decisions and qualification.

Two actual traces were examined. One shows a hardware requirement associated with its parent items and an inspection record referring to a particular source file content. The other links an action requirement to interface information and a generated test artefact.

The research also uncovered differences between prescribed and observed cardinality and between stored validation evidence and currently retrieved source content. These show the value of inspecting actual artefacts in addition to process documentation.

No claim of non-compliance or invalid qualification is made. The repositories were not aligned to a single historical baseline and no qualification tooling or tests were executed.

### 12.2 Outstanding Questions

- Which exact source revision corresponds to the recorded inspection fingerprint?
- Is the multi-requirement validation item an intentional exception, an obsolete representation or a difference between repository and documented schema versions?
- Which relationships and item types are actively checked by the specification verifier?
- How are individual behavioural requirements within an action item identified and assessed?
- How are user-specific approvals represented in actual downstream qualification projects?
- How is a reproducible qualification baseline assembled from the relevant repository revisions, configuration and derived evidence?
- How are obsolescence and path changes handled in the actual specification history?

These questions remain open. The findings will be consolidated with the other project investigations before constructing the as-is conceptual domain model.
