# SRC-009 - NASA Software Engineering Handbook Reference Review

## 1. Purpose

This document records a targeted review of NASA's Software Engineering and Assurance Handbook (NASA-HDBK-2203, Version D). It supplements KnotLedger's as-is domain research by examining established engineering work products, their informational content, relationships, ownership and lifecycle controls.

It is a reference review, not an investigation of an individual NASA software project. Its findings will inform subsequent cross-project analysis but will not be counted as a tenth project or used to imply that all software projects follow NASA practices.

## 2. Reference Context

| Attribute | Description |
|---|---|
| Source ID | SRC-009 |
| Reference | NASA Software Engineering and Assurance Handbook |
| Organisation | NASA Office of the Chief Engineer |
| Identifier | NASA-HDBK-2203 |
| Version | D |
| Reference type | Engineering and assurance guidance collection |
| Access date | 2026-12-13 |
| Investigation boundary | Selected guidance on traditional work products, requirements, traceability, changes, configuration, verification, release records and milestone reviews |

The handbook supports NASA's software engineering and assurance requirements, including NPR 7150.2D and NASA-STD-8739.8B. It contains excerpts of mandatory requirements alongside explanatory guidance and recommended practices. This distinction matters: a recommendation in the handbook is not necessarily a requirement from the governing standard, and neither is necessarily applicable to every software classification.

This is not a complete review of the handbook, its linked standards, historical revisions or internal NASA procedures. No project-specific records of execution were examined.

## 3. Evidence Sources

All entries are constituent pages of SRC-009. Page references will remain associated with this identifier; numbered SWE entries below refer to the NASA handbook's own requirement identifiers.

| Item | Location | Scope examined |
|---|---|---|
| Book A, Introduction | [Handbook overview](https://swehb.nasa.gov/spaces/SWEHBVD/overview) | Purpose and governing reference context. |
| Book C, Project Software Requirements | [Requirement index](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695222/C.+Project+Software+Requirements) | Selected requirements for analysis, design, implementation, testing, configuration and release. |
| Topic 5.00 | [Documentation index](https://swehb.nasa.gov/spaces/SWEHBVD/pages/135334283/5.00%2B-%2BDoc%2BGuidance) | Numbered work-product guidance entries. |
| Topic 7.18 | [Documentation guidance](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695654/7.18%2B-%2BDocumentation%2BGuidance) | Status of recommended document content. |
| Topic 5.01 | [Change request / problem report](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695655/5.01%2B-%2BCR-PR%2B-%2BSoftware%2BChange%2BRequest%2B-%2BProblem%2BReport) | Recommended information for recording problems and changes. |
| Topic 5.08 | [Development and management plan](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695668/5.08%2B-%2BSDP-SMP%2B-%2BSoftware%2BDevelopment%2B-%2BManagement%2BPlan) | Selected planning, verification and validation content. |
| Topic 5.09 | [Requirements specification](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification) | Product context and requirement categories. |
| Topic 5.11 | [Test report](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695672/5.11%2B-%2BSTR%2B-%2BSoftware%2BTest%2BReport) | Test outcomes, execution context and supporting evidence. |
| Topic 5.16 | [Version description](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695677/5.16%2B-%2BVDD%2B-%2BVersion%2BDescription%2BDocument) | Release composition and change information. |
| SWE-052 | [Bidirectional traceability](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695427/SWE-052%2B-%2BBidirectional%2BTraceability) | Requirement table, guidance on trace links and multiplicity. |
| SWE-053 | [Requirement change management](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695435/SWE-053%2B-%2BManage%2BRequirements%2BChanges) | Change assessment, decisions and documentation maintenance. |
| SWE-083 | [Configuration status accounting](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695465/SWE-083%2B-%2BStatus%2BAccounting) | Configuration knowledge and queries. |
| Topic 7.08 | [Product maturity at reviews](https://swehb.nasa.gov/spaces/SWEHBVD/pages/140640370/7.8%2B-%2BMaturity%2Bof%2BLife%2BCycle%2BProducts%2Bat%2BMilestone%2BReviews) | Maturity definitions and selected rows of the matrix. |
| Topic 7.09 | [Review entrance and exit criteria](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695639/7.09%2B-%2BEntrance%2Band%2BExit%2BCriteria) | Review tailoring and the purpose of progression criteria. |

The handbook is an evolving online collection. Version D identifies the collection, not an immutable snapshot of every constituent page. Findings refer to sections accessed on the date above. Linked templates and internal institutional process assets were not independently sampled.

## 4. Engineering Artefacts

### 4.1 Work Product Inventory

Topic 5.00 lists 26 numbered guidance entries (5.01–5.26). The following inventory groups them for analytical readability; these groupings are the researcher's, not NASA's formal taxonomy.

| Analytical grouping | Document or record topics |
|---|---|
| Planning | Maintenance (5.04), configuration management (5.06), development and management (5.08), test (5.10), personnel training (5.15) |
| Requirements and design | Interface design (5.02), data dictionary (5.07), requirements specification (5.09), software design (5.13) |
| Evaluation and verification | Inspection/peer review (5.03), metrics reporting (5.05), test reporting (5.11), test procedures (5.14) |
| Change and delivery | Problem/change record (5.01), user instructions (5.12), version description (5.16) |
| Assurance and safety | Assurance plan (5.17), safety plan (5.18), assurance status (5.19), independent V&V execution plan (5.20), requirements analysis (5.21), design analysis (5.22), test analysis (5.23), hazard (5.24), audit (5.25), code quality analysis (5.26) |

The inventory is a count of guidance topics, not a minimum compulsory set of 26 files. Additional records, e.g. schedules, estimates and traceability matrices, appear elsewhere. Individual project applicability and packaging differ. The detailed contents of only the pages listed in Section 3 were sampled.

Topic 7.18 explains that the minimum-content material is guidance. The presence of a document template or guidance entry alone cannot establish that a particular project produced a separate document of that name.

### 4.2 Information within Work Products

| Work product | Selected information elements | Evidence |
|---|---|---|
| Requirements specification | Product context, users, dependencies, constraints, functional and non-functional requirements, interface and user requirements. | 5.09, sections 3.1–3.2 |
| Development and management plan | Verification and validation strategies, selected products, evidence locations, risk, review, delivery and management processes. | 5.08, section 1 |
| Change / problem record | Origin, affected item and configuration, timing, priority, impact, assignment, disposition, correction and verification. | 5.01, section 1 |
| Test report | Test identity, outcomes, associated requirements, anomalies, deviations, version, execution environment and decision rationale. | 5.11, section 1 |
| Version description | Release identity, constituent software and data, reproducibility information, unresolved and implemented changes. | 5.16, sections 1–2 |
| Traceability matrix | Identifiers, origins and links between relevant engineering elements. | SWE-052, section 3.3 |
| Configuration status records | Item revisions, changes, status and affected product versions. | SWE-083, section 3.1 |

This distinction between a work product and the domain information contained in it will be important during comparative analysis. A test report may contain individual results, execution context and decisions; those are not necessarily synonymous with the report itself.

## 5. Candidate Domain Concepts

| Area | Candidate concepts |
|---|---|
| Organisation and governance | Project, customer, project manager, authority, role, procedure, standard, applicability, tailoring decision |
| Intent and specification | Objective, user need, requirement, constraint, assumption, dependency, requirement source |
| Solution | Architecture, design element, interface, code, configuration item, software product |
| Verification and assurance | Verification activity, validation activity, method, criterion, test plan, test procedure, test execution, result, evidence, non-conformance, hazard |
| Change management | Problem report, change request, impact assessment, decision, corrective action, assignment |
| Lifecycle and delivery | Phase, milestone, review, maturity, baseline, revision, release, configuration |
| Information management | Work product, document, record, identifier, relationship, status, history |

These nouns are a preliminary reference-derived inventory. They are not mutually exclusive categories, not a count of adopted domain types and not KnotLedger software classes. Later analysis must determine where the domain distinguishes concepts, roles, values, events and associations.

## 6. Actors and Activities

| Actor / role | Activity | Evidence |
|---|---|---|
| Project manager | Accountable for applicable engineering requirements, traceability and configuration records. | Book C; SWE-052, SWE-083 |
| Customer / acquirer | Provides needs and receives delivered software and supporting records. | Book C, SWE-055, SWE-077 |
| Originator | Raises a change or records a problem. | 5.01 |
| Engineering team | Develops artefacts, evaluates proposed changes and updates affected work. | SWE-053 |
| Authorising authority | Determines whether changes may proceed at designated control levels. | Book C, SWE-082 |
| Assigned investigator / implementer | Investigates problems and implements approved resolution work. | 5.01 |
| Tester | Executes assessments and records activity and results. | 5.11 |
| Assurance personnel | Participate in review of evidence and traceability gaps. | SWE-052 |
| Technical authorities / reviewers | Assess tailored review criteria and evidence of readiness. | 7.09 |

These are described or prescribed roles, not a roster of actors observed carrying out a particular project.

## 7. Relationships and Multiplicities

### 7.1 Traceability Relationships

SWE-052 identifies six kinds of bidirectional trace relationships. Applicability varies by software classification. The following table uses compact research labels rather than reproducing the standard's wording.

| Related elements | Relationship meaning |
|---|---|
| Higher-level and software requirements | Derivation / lineage |
| Requirements and hazards | Hazard mitigation or safety relevance |
| Requirements and design | Satisfaction by design |
| Design and code | Implementation |
| Requirements and verification | Verification coverage |
| Requirements and non-conformances | Recorded deviations or deficiencies |

Evidence: SWE-052, section 1 (NPR 7150.2D, clause 3.12.1). Classes A, B and C have all six listed relationships marked. The applicable subset differs for classes D and F. The trace relationship types are not asserted as universal obligations outside NASA.

SWE-052 explicitly discusses both multiple design elements addressing a requirement and a design element addressing multiple requirements. It makes a parallel point about requirements and verification procedures. This supports possible many-to-many associations; it does not give a complete universal lower-bound multiplicity or dictate how the relationships must be stored.

### 7.2 Other Relationships

| Related concepts | Relationship | Evidence |
|---|---|---|
| Requirement and source | Origin attribution | SWE-052, section 3.3 |
| Design decision and derived requirement | A decision may produce additional requirements | SWE-052, section 3.4 |
| Change request and affected item | Proposed modification refers to affected knowledge/products | 5.01 |
| Change and impact assessment | Assessment informs disposition | SWE-053, section 3 |
| Change and corrective action | Decision may lead to assigned resolution work | 5.01; SWE-053 |
| Product version and constituent items | Version contains identified configurations | 5.16; SWE-083 |
| Test execution and software version | Evidence is specific to the tested configuration | 5.11 |
| Test result and evaluated requirement | Result supports or challenges verification claims | 5.11 |
| Review and artefact maturity | Expected maturity differs by review point | 7.08 |
| Review criterion and tailoring decision | Applicability is justified in context | 7.09 |

### 7.3 Counts and Multiplicity Limits

| Collection | Count / qualifying observation |
|---|---|
| Documentation guidance index | 26 entries |
| SWE-052 trace relationship categories | 6 |
| SRS requirement groupings identified in section 3.2 | 4 |
| Requirements and design elements | Many on either side possible |
| Requirements and test procedures | Many on either side possible |

These counts refer to guidance structure, not actual project instances. No overall statistical frequency, project object count or universal cardinality is inferred.

## 8. Knowledge Lifecycle

Topic 7.08 describes preparation, formal control and subsequent updating of work products. Its matrix illustrates expected maturation across different review points. Preliminary artefacts may persist through several reviews before baseline, and updates to controlled artefacts remain subject to approval. The matrix is guidance, not a single compulsory workflow.

An analytical summary of the described knowledge lifecycle is:

1. Capture initial needs, requirements and planning knowledge.
2. Develop and review engineering work products.
3. Establish an approved baseline where applicable.
4. Capture change proposals and problems against the relevant configuration.
5. Assess impacts and obtain the appropriate disposition.
6. Implement authorised changes and maintain related evidence and links.
7. Identify the configuration associated with verification and release.
8. Retain historical records for subsequent operation and maintenance.

The activities overlap and repeat; this is not a strictly sequential NASA lifecycle model. Evidence: SWE-053; 5.01; 5.16; 7.08; Book C, SWE-079–085.

A review date, artefact revision, baseline decision, verification outcome and release are different temporal facts. The handbook's recommended review criteria are adaptable to software class and project context (7.09).

## 9. Domain Rules and Constraints

| Rule or constraint within the reference context | Classification | Evidence |
|---|---|---|
| The project maintains the subset of prescribed traces applicable to its software classification. | NASA requirement (paraphrased) | SWE-052 |
| Software requirements change must be managed. | NASA requirement (paraphrased) | SWE-053 |
| Applicable configuration controls identify controlled items and versions, responsible people and authority for changes. | NASA requirements (paraphrased) | Book C, SWE-081/082 |
| Configuration status and consistency with defining records must be maintained and audited. | NASA requirements (paraphrased) | Book C, SWE-083/084 |
| Testing is performed against requirements and results are evaluated and recorded. | NASA requirements (paraphrased) | Book C, SWE-065/066/068 |
| Release description is required for each applicable release. | NASA requirement (paraphrased) | Book C, SWE-063 |
| Review criteria and expected work products are tailored according to project context. | Guidance | 7.09 |
| Changes to formally controlled baselines require the appropriate approval process. | Guidance | 7.08 |

This investigation does not establish what regulations or standards apply to KnotLedger. It does not impose NASA's assurance burden on independent projects.

## 10. Findings and Knowledge Management Challenges

| Finding ID | Finding | Classification | Evidence |
|---|---|---|---|
| SRC-009-FND-001 | A reference may combine governing requirements, recommended practices and explanatory rationale. | Observed reference structure | Book A; Book C; 7.18 |
| SRC-009-FND-002 | Work product guidance spans multiple engineering disciplines and extends beyond requirements specifications. | Observed | 5.00 |
| SRC-009-FND-003 | A single work product can describe multiple kinds of engineering knowledge. | Guidance; inferred distinction | 5.01, 5.08, 5.11 |
| SRC-009-FND-004 | Specifications provide product context in addition to requirement statements. | Guidance | 5.09 |
| SRC-009-FND-005 | Verification and validation plans identify both methods and locations of eventual evidence. | Guidance | 5.08 |
| SRC-009-FND-006 | Requirement origin and identity are important elements of traceability. | Guidance | SWE-052, section 3.3 |
| SRC-009-FND-007 | Traceability comprises several semantically different associations. | Prescribed within applicable NASA scope | SWE-052, section 1 |
| SRC-009-FND-008 | A requirement may correspond to several design elements, and the reverse is possible. | Guidance | SWE-052, section 3.4 |
| SRC-009-FND-009 | A requirement may correspond to several test procedures, and the reverse is possible. | Guidance | SWE-052, section 3.5 |
| SRC-009-FND-010 | Requirements can emerge during design; origin is not exclusively upstream decomposition. | Guidance | SWE-052, section 3.4 |
| SRC-009-FND-011 | Applicable traceability includes non-conformance and hazard relationships. | Prescribed within applicable NASA scope | SWE-052 |
| SRC-009-FND-012 | Change initiation, impact assessment, authorisation, implementation and verification are distinguishable activities. | Guidance | 5.01; SWE-053 |
| SRC-009-FND-013 | Impact of change is broader than the directly modified item. | Guidance | SWE-053, section 3.3 |
| SRC-009-FND-014 | Changed work may invalidate associated documents and verification records until reconciled. | Guidance; inferred implication | SWE-053 |
| SRC-009-FND-015 | Decision authority and the person implementing a change need not be the same role. | Prescribed distinction | Book C, SWE-082 |
| SRC-009-FND-016 | Configuration status accounting supports queries concerning item history, affected product versions and unresolved problems. | Guidance | SWE-083 |
| SRC-009-FND-017 | The configuration of a product at test execution is relevant to interpreting results. | Guidance | 5.11 |
| SRC-009-FND-018 | Execution outcomes and subsequent evaluations or decisions are distinct information. | Prescribed / guidance | Book C, SWE-068; 5.11 |
| SRC-009-FND-019 | A release description identifies constituent artefacts and the disposition of change/problem records. | Guidance | 5.16 |
| SRC-009-FND-020 | Artefacts can have different maturity levels at the same review point. | Guidance | 7.08 |
| SRC-009-FND-021 | Formal baseline control is distinguishable from an artefact merely having a revision or being present. | Guidance; inferred distinction | 7.08; SWE-083 |
| SRC-009-FND-022 | Review criteria and work-product expectations are adapted to the project and classification. | Guidance | 7.09 |
| SRC-009-FND-023 | Trace coverage and navigation depend on maintaining reliable and current associations. | Guidance | SWE-052; SWE-053 |
| SRC-009-FND-024 | The document index does not define the complete set of knowledge objects or imply one file per concept. | Inferred | 5.00; 7.18; 7.08 |

The challenges above arise from the described practices and their implications. They are not observations of failure in an actual NASA project.

## 11. Research Objective Coverage

| Objective | Contribution |
|---|---|
| ROBJ-001 | Supplementary reference for conventional work-product names and content. |
| ROBJ-002 | Roles and prescribed responsibilities. |
| ROBJ-003 | Reference guidance on engineering activities and progression. |
| ROBJ-004 | Explicit trace categories and possible many-to-many associations. |
| ROBJ-005 | Baselines, change records, configuration history and release information. |
| ROBJ-006 | Illustrates conditional rules, governance obligations and recommended practices. |
| ROBJ-007 | Comparative analysis pending. |
| ROBJ-008 | Reference-derived challenges concerning consistency, provenance, applicability and impact analysis. |

This coverage is supplementary and does not replace empirical project findings. NASA is not included in project-frequency denominators.

## 12. Summary and Outstanding Questions

The handbook provides vocabulary and a comparatively explicit account of relationships that may be difficult to recover from public project records. It helps distinguish project-level work products from their individual information elements and highlights the separate meanings of maturity, version, approval, verification and release.

It also supports the distinction between the traditional management of engineering knowledge and the technical solution used to manage it. For example, a traceability matrix is a representation of relationships; it is not necessarily the underlying domain concept itself.

Questions for subsequent cross-project analysis:

- Which concepts recur in the nine observed projects, and which are present only in prescriptive guidance?
- Where are the same concepts embedded in different document or repository artefacts?
- Which links identify origin, satisfy an intent, implement a design, record verification or govern change?
- What multiplicities are demonstrated by actual cases, and which remain possible or prescribed only?
- Which distinctions in maturity, approval, configuration and release appear across different engineering settings?
- Which practices depend on organisational context and which are more general?

No architecture, conceptual UML diagram, software classes, mandatory KnotLedger artefact types or implementation decisions are established here.

### Source Register Maintenance

On acceptance of this review, update SRC-009 to Reviewed, retaining its existing identifier and non-project-specific classification. Suggested research value: conventional work products, requirement lineage, traceability, change management, configuration status, verification and review maturity. Suggested limitation: selective review of an evolving guidance collection; prescriptive rather than observed project execution; NASA-specific applicability and tailoring.

The total then becomes 34 reviewed registered sources, of which 33 are associated with the nine project cases and one is a cross-project reference. Project coverage counts remain unchanged.
