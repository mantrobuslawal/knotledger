# PRJ-001 - SIMRS Domain Research

## 1. Purpose

This document records the findings of the investigation into
engineering knowledge management practices associated with
the Safeguards Information Management and Reporting System
(SIMRS) project.

The investigation contributes to the establishment of an
evidence-based understanding of the existing domain within
the KnotLedger research scope.

## 2. Project Context

| Attribute | Description |
|---|---|
| Project ID | PRJ-001 |
| Project | Safeguards Information Management and Reporting System (SIMRS) |
| Customer | Office for Nuclear Regulation (ONR) |
| Supplier | Axis 12 Ltd |
| Supplier Partner | NAC International |
| Primary Sampling Category | Traditional public sector |
| Delivery Context | Commissioned software development |

SIMRS was commissioned to support the establishment of the
United Kingdom's domestic nuclear safeguards arrangements
following its withdrawal from Euratom.

The project involved the development and implementation of
an information management and reporting system, together
with associated training, maintenance and ongoing development.

(SRC-005, SRC-012, SRC-014)

### 2.1 Project Timeline

| Date | Event | Evidence Classification | Source |
|---|---|---|---|
| 2018-02-27 | Publication of an announcement inviting suppliers to participate in procurement. | Observed | SRC-014 |
| 2018-05-31 | Publication of the contract award to Axis 12 Ltd. | Observed | SRC-012 |
| 2018-06-15 | Planned completion of project discovery. | Prescribed | SRC-012 |
| 2018-12-31 | Planned completion of development and testing, including delivery of mandatory requirements. | Prescribed | SRC-005, p. 1; SRC-012 |
| 2019-03-29 | Planned operational commencement. | Prescribed | SRC-014 |
| 2019–2020 | Subsequent organisational reporting identifies SIMRS and enhancements to the existing software asset. | Observed | SRC-013, Note 9, Intangible Assets |

The planned milestones do not independently establish that
the associated activities were completed by those dates.

## 3. Evidence Sources

| Source ID | Title | Investigation Coverage |
|---|---|---|
| SRC-005 | SIMRS Annex A - Requirements | Complete 12-page document examined. |
| SRC-010 | SIMRS Annex E - Evaluation Criteria | Both pages examined through indexed document text. Original PDF rendering not obtained. |
| SRC-012 | ONR Signs Contract for Safeguards IT System | Contract award announcement examined. |
| SRC-013 | ONR Annual Report and Accounts 2019–2020 | Relevant SIMRS asset reporting examined. |
| SRC-014 | Provision of a UK Nuclear Safeguards Information Management and Reporting System | Procurement announcement examined. |

## 4. Engineering Artefacts

### 4.1 Artefact Inventory

The following engineering and project-related artefacts
have been identified.

| Artefact | Availability | Evidence |
|---|---|---|
| Invitation to tender | Referenced; complete document not obtained | SRC-005; SRC-014 |
| Requirements specification | Obtained | SRC-005 |
| Evaluation criteria specification | Indexed document text obtained | SRC-010 |
| Tender response | Referenced; not obtained | SRC-010; SRC-012 |
| Supplier technical design | Expected; not obtained | SRC-010, EC4 |
| Delivery plan | Expected; not obtained | SRC-010, EC7 |
| Data migration plan | Expected; not obtained | SRC-010, EC11 |
| Draft system specification | Expected; not obtained | SRC-010, EC12 |
| Risk management information | Expected; not obtained | SRC-010, EC15 |
| Governance and liaison plan | Expected; not obtained | SRC-010, EC17 |
| Contract | Award evidenced; contract document not obtained | SRC-012 |
| User training documentation | Prescribed; not obtained | SRC-005, NF4 |
| System documentation | Prescribed; not obtained | SRC-005, NF5 |
| Contract award announcement | Obtained | SRC-012 |
| Annual report | Obtained | SRC-013 |

Artefacts described as expected or prescribed have not been
established as completed deliverables.

### 4.2 Requirements Specification Analysis

| Requirement Classification | Mandatory | Desirable | Total |
|---|---:|---:|---:|
| Functional | 19 | 21 | 40 |
| Non-functional | 27 | 7 | 34 |
| Total | 46 | 28 | 74 |

The counts represent individual entries identified within
SRC-005, Tables 1 and 2.

### 4.3 Artefact Findings

| Finding ID | Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-001-FND-001 | Individual requirements have unique reference numbers within the specification. | Observed | SRC-005, pp. 1–12 |
| PRJ-001-FND-002 | Requirements are classified as functional or non-functional. | Observed | SRC-005, Tables 1 and 2 |
| PRJ-001-FND-004 | Requirements are recorded using a consistent tabular structure containing identity, statement, explanatory information and priority. | Observed | SRC-005, Tables 1 and 2 |
| PRJ-001-FND-005 | Multiple categories of engineering artefact are expected during supplier proposal and evaluation activities. | Prescribed | SRC-010, EC3–EC17 |
| PRJ-001-FND-006 | Evaluation criteria are individually identified and associated with assessment areas. | Observed | SRC-010, Section 2 |

## 5. Domain Concepts

The following candidate concepts have been identified
within the engineering knowledge management domain.

These concepts preserve the terminology and context of
the examined project. They do not establish the final
KnotLedger conceptual domain model.

| Candidate Concept | Observed or Referenced Characteristics | Evidence Classification | Source |
|---|---|---|---|
| Project | Purpose, customer, supplier, delivery expectations | Observed | SRC-012; SRC-014 |
| Requirement | Reference number, statement, explanatory information, priority | Observed | SRC-005 |
| Functional requirement | Requirement classification concerning system functionality | Observed | SRC-005, Table 2 |
| Non-functional requirement | Requirement classification covering qualities, constraints and other obligations | Observed | SRC-005, Table 1 |
| Requirement specification | Collection of classified requirements and associated information | Observed | SRC-005 |
| Priority | Mandatory or desirable classification | Observed | SRC-005, p. 1 |
| Tender response | Supplier response to procurement requirements | Referenced in observed evidence | SRC-010 |
| Evaluation criterion | Identifier, assessment subject and assessment area | Observed | SRC-010, Section 2 |
| Assessment area | Named evaluation grouping and associated weighting | Observed | SRC-010, Section 2 |
| Assessment score | Proposed numerical result of criterion evaluation | Prescribed | SRC-010, Sections 1 and 3 |
| Technical design | Proposed technical solution design information | Prescribed | SRC-010, EC4 |
| Delivery plan | Proposed implementation and delivery information | Prescribed | SRC-010, EC7 |
| Milestone | Planned event or outcome associated with a date | Observed | SRC-012; SRC-014 |
| Risk management information | Information used to demonstrate risk management arrangements | Prescribed | SRC-010, EC15 |
| Contract | Agreement governing supplier delivery obligations | Referenced in observed evidence | SRC-012 |
| Asset | Software identified within organisational asset reporting | Observed | SRC-013 |

The identification of a candidate concept does not establish
whether it should ultimately be represented as a conceptual
class, attribute, association or specialisation.

## 6. Actors and Activities

### 6.1 Actors

| Actor | Role in the Engineering Context | Evidence |
|---|---|---|
| ONR | Customer organisation responsible for establishing requirements, selecting suppliers and receiving the delivered solution. | SRC-005; SRC-012; SRC-014 |
| Tender applicant | Potential supplier responsible for preparing a proposal addressing procurement requirements. | SRC-005; SRC-010 |
| Selected supplier | Organisation contracted to deliver the system and associated services. | SRC-012 |
| Supplier partner | Organisation collaborating with the selected supplier in delivering the solution. | SRC-012 |
| Tender response contact | Contact responsible for receiving procurement-related questions. | SRC-005, p. 1; SRC-010, Section 3 |
| ONR personnel | Intended system users and potential participants in requirements refinement and training. | SRC-005, NF3, NF21 |
| ONR procurement assessment personnel | Actors undertaking or coordinating supplier evaluation; specific individuals and roles not identified. | Inferred from SRC-010; SRC-012 |

### 6.2 Activities and Findings

| Finding ID | Activity or Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-001-FND-007 | ONR publishes an invitation for suppliers to deliver a system addressing identified needs. | Observed | SRC-014 |
| PRJ-001-FND-008 | ONR provides a requirements specification to prospective suppliers. | Observed | SRC-005 |
| PRJ-001-FND-009 | Tender applicants may communicate questions about requirements and evaluation arrangements. | Prescribed | SRC-005, p. 1; SRC-010, Section 3 |
| PRJ-001-FND-010 | Suppliers are expected to prepare proposals containing technical, delivery, governance and commercial information. | Prescribed | SRC-010, Section 2 |
| PRJ-001-FND-011 | Tender responses are intended to be evaluated using predefined criteria, scoring rules and weightings. | Prescribed | SRC-010, Sections 1–3 |
| PRJ-001-FND-012 | ONR reports completion of a competitive procurement process and selection of a supplier. | Observed | SRC-012 |

## 7. Relationships and Multiplicities

### 7.1 Relationship Findings

| Finding ID | Related Concepts | Relationship | Classification | Evidence |
|---|---|---|---|---|
| PRJ-001-FND-013 | Requirement specification and requirement | Specification contains multiple individual requirements. | Observed | SRC-005 |
| PRJ-001-FND-014 | Requirement and priority | Each recorded requirement has one assigned priority value. | Observed | SRC-005, Tables 1 and 2 |
| PRJ-001-FND-015 | Requirement and requirement | Individual requirements cross-reference other requirements. | Observed | SRC-005, NF2, NF22, F3, F24 |
| PRJ-001-FND-016 | Requirement priority and milestone | Priority influences the expected timeframe for requirement fulfilment. | Prescribed | SRC-005, p. 1 |
| PRJ-001-FND-017 | Assessment area and evaluation criterion | Assessment areas group multiple evaluation criteria. | Observed | SRC-010, Section 2 |
| PRJ-001-FND-018 | Tender response and evaluation criterion | Tender responses are evaluated against defined criteria. | Prescribed | SRC-010, Sections 2 and 3 |
| PRJ-001-FND-019 | Customer and supplier | A customer awards a contract to a selected supplier for system delivery. | Observed | SRC-012 |
| PRJ-001-FND-020 | Supplier and supplier partner | The selected supplier collaborates with another organisation. | Observed | SRC-012 |

### 7.2 Observed Counts

| Relationship | Observed Count | Evidence |
|---|---|---|
| Requirements specification to requirements | One examined specification contains 74 requirements. | SRC-005 |
| Requirement to priority | Each of the 74 requirements contains one priority value. | SRC-005 |
| Evaluation criteria specification to evaluation criteria | One examined specification contains 21 identified criteria. | SRC-010 |
| Evaluation criteria specification to assessment areas | Three assessment areas are identified. | SRC-010 |
| Customer to selected supplier | One selected supplier is named in the award announcement. | SRC-012 |

The observed counts do not independently establish universal
multiplicity restrictions.

No generalised conceptual UML associations or multiplicities
are established at this stage.

## 8. Knowledge Lifecycle

### 8.1 Lifecycle Findings

| Finding ID | Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-001-FND-003 | The draft requirements are expected to be refined with the selected supplier. | Prescribed | SRC-005, p. 1 |
| PRJ-001-FND-021 | ONR retains the ability to amend the initially published requirements. | Prescribed | SRC-005, p. 1 |
| PRJ-001-FND-022 | Information and requirements details are expected to be clarified during discovery. | Prescribed | SRC-005, NF6, NF12, NF13, F8, F9 |
| PRJ-001-FND-023 | The requirements specification is used as an input to supplier proposal preparation and evaluation. | Observed / prescribed as distinguished in the lifecycle account below | SRC-005; SRC-010 |
| PRJ-001-FND-024 | Subsequent organisational reporting records enhancements to the SIMRS software asset. | Observed | SRC-013, Note 9 |

### 8.2 Preliminary Lifecycle Account

The examined evidence supports the following account of
engineering knowledge progression:

1. ONR identifies the need for a software solution.
2. ONR prepares and publishes initial requirements.
3. Prospective suppliers prepare tender responses.
4. Tender responses are assessed against evaluation criteria.
5. ONR selects a supplier.
6. Requirements are expected to be refined during discovery.
7. The supplier is expected to design, implement and test the
   solution against the agreed requirements.
8. The solution subsequently becomes subject to maintenance
   and further development.

The publication of initial requirements, procurement
announcement, contract award and subsequent asset reporting
are directly evidenced.

The intermediate activities and detailed requirements
evolution are primarily prescribed within the available
documentation. Their actual execution and resulting
artefacts have not been independently examined.

## 9. Domain Rules and Constraints

The following rules and conventions apply within the
examined project context.

| Finding ID | Rule or Convention | Classification | Evidence |
|---|---|---|---|
| PRJ-001-FND-025 | Requirements use unique reference numbers within the specification. | Observed | SRC-005, p. 1 |
| PRJ-001-FND-026 | Requirements use mandatory and desirable priority classifications. | Observed | SRC-005, p. 1 |
| PRJ-001-FND-027 | Mandatory requirements define the initial minimum viable delivery scope. | Prescribed | SRC-005, p. 1 |
| PRJ-001-FND-028 | Remaining desirable requirements are expected to be addressed within the initial maintenance and support period, subject to agreed exceptions. | Prescribed | SRC-005, p. 1 |
| PRJ-001-FND-029 | Each tender evaluation criterion is assessed using a defined numerical scoring scale. | Prescribed | SRC-010, Section 1 |
| PRJ-001-FND-030 | Assessment area weightings contribute to the calculation of the overall tender evaluation score. | Prescribed | SRC-010, Section 3 |
| PRJ-001-FND-031 | Low individual criterion scores may result in disqualification of a tender response. | Prescribed | SRC-010, Section 3 |

These findings describe project-specific conventions and
rules. Their applicability across the wider engineering
domain remains subject to comparative investigation.

## 10. Knowledge Management Challenges

| Finding ID | Challenge | Classification | Evidence |
|---|---|---|---|
| PRJ-001-FND-032 | Requirements contain manual cross-references to other requirements, creating a potential need to maintain reference accuracy as requirements evolve. | Inferred | SRC-005, NF2, NF22, F3, F24 |
| PRJ-001-FND-033 | Requirement F34 refers to NF23 when discussing authorised users, although NF23 concerns backups. The intended reference cannot be established from the document alone. | Observed reference mismatch; intended reference unknown | SRC-005, F34, NF23 |
| PRJ-001-FND-034 | Several requirements depend on information or decisions expected to emerge during discovery, creating potential knowledge maintenance obligations. | Prescribed dependency; maintenance implications inferred | SRC-005, NF12, NF13, F8, F9 |
| PRJ-001-FND-035 | Delivery commitments depend on requirement priorities, making priority changes potentially relevant to delivery planning. | Inferred | SRC-005, p. 1 |

These findings identify potential knowledge management
challenges. They do not establish that the challenges
resulted in actual project delays, costs or failures.

## 11. Research Objective Coverage

| Objective | Coverage | Commentary |
|---|---|---|
| ROBJ-001 | Supported | Multiple engineering artefacts and candidate concepts identified. |
| ROBJ-002 | Supported | Customer, supplier and other participant roles identified. |
| ROBJ-003 | Partially supported | Procurement and anticipated delivery workflows identified; detailed execution evidence unavailable. |
| ROBJ-004 | Supported | Multiple associations, dependencies and observed instance counts identified. |
| ROBJ-005 | Partially supported | Requirements refinement and subsequent asset evolution evidenced; detailed change history unavailable. |
| ROBJ-006 | Supported | Requirement conventions and procurement evaluation rules identified. |
| ROBJ-007 | Pending comparative analysis | Requires findings from additional projects. |
| ROBJ-008 | Partially supported | Potential maintenance challenges and a reference mismatch identified; actual operational effects unknown. |

Coverage assessments describe the contribution of this
individual investigation rather than achievement of the
overall domain research objectives.

## 12. Findings and Outstanding Questions

### 12.1 Summary

The SIMRS investigation demonstrates a structured approach
to the capture and use of engineering knowledge during
public-sector software procurement.

The requirements specification contains individually
identifiable, classified and prioritised requirements with
associated explanatory information and cross-references.

The investigation also identifies prescribed relationships
between project requirements, supplier proposals, evaluation
criteria, delivery milestones and contractual commitments.

The available evidence provides limited visibility of the
detailed evolution of engineering knowledge following
supplier selection.

### 12.2 Outstanding Questions

- How were requirements initially elicited and validated?
- How were requirements changes identified, approved and
  recorded during discovery?
- Were individual requirements traced to technical design
  elements and verification artefacts?
- How were requirement priorities and delivery commitments
  maintained when requirements changed?
- What mechanisms were used to maintain cross-reference
  accuracy?
- Which engineering artefacts were actually delivered?
- How was engineering knowledge maintained during ongoing
  support and development?

These questions remain open and may be investigated through
additional SIMRS evidence or comparative analysis of the
remaining projects.
