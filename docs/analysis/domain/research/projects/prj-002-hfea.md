# PRJ-002 - HFEA Domain Research

## 1. Purpose

This document records the findings of the investigation into
engineering knowledge management practices associated with
the HFEA Transformation Project.

The investigation contributes to the establishment of an
evidence-based understanding of the existing domain within
the KnotLedger research scope.

## 2. Project Context

| Attribute | Description |
|---|---|
| Project ID | PRJ-002 |
| Project | HFEA Transformation Project - Dynamics 365 and SharePoint |
| Customer | Human Fertilisation and Embryology Authority (HFEA) |
| Supplier | Ceox Services Ltd |
| Tender Reference | C303636 |
| Primary Sampling Category | Traditional public sector |
| Delivery Context | Commissioned software transformation and integration |

The project was initiated to replace ageing bespoke software
systems and modernise associated business processes.

The transformation involves replacing existing regulatory
management, portal and document management capabilities
with Microsoft Dynamics 365, related portal technologies
and SharePoint.

The identified business drivers include sustainability,
reduced technical complexity, improved operational
processes and reduced dependency on ageing technologies.

SRC-017 provides additional context from the wider Phoenix
Programme within which the transformation is discussed.

(SRC-011, pp. 3, 97–98; SRC-017, Section 7)

### 2.1 Project Timeline

| Date | Event | Classification | Source |
|---|---|---|---|
| 2024-09-04 | Invitation to tender issued. | Observed | SRC-011, p. 3 |
| 2024-10-30 | Selected supplier submitted its tender response. | Observed | SRC-011, p. 3 |
| 2025-02-24 | Contract concluded. | Observed | SRC-011, pp. 1–3; SRC-018, Section V |
| 2025-03-18 | Contract award notice published. | Observed | SRC-018, p. 1 |
| 2025-05-21 | Authority meeting discussed programme progress, governance and oversight. | Observed | SRC-017, Section 7 |

The available evidence does not establish the completion
dates or outcomes of individual implementation activities.

## 3. Evidence Sources

| Source ID | Title | Investigation Coverage |
|---|---|---|
| SRC-011 | HFEA Contract for Services (Redacted) | Readable contract provisions, specification, variation form and exit documentation obligations examined. |
| SRC-017 | Minutes of Authority Meeting, 21 May 2025 | Section 7 examined for relevant programme context, governance, reporting and risk management. |
| SRC-018 | HFEA Transformation Project Contract Award Notice | Relevant indexed notice text examined for procurement and contract award information. |

Substantial portions of the supplier tender response,
pricing schedule and other contractual information in
SRC-011 have been redacted.

## 4. Engineering Artefacts

### 4.1 Artefact Inventory

| Artefact | Availability | Evidence |
|---|---|---|
| Invitation to tender | Referenced; specification incorporated within contract | SRC-011, p. 3 |
| Services contract | Obtained in redacted form | SRC-011 |
| Order form | Obtained in redacted form | SRC-011, pp. 4–8 |
| Contractual definitions | Obtained | SRC-011, Schedule 3 |
| System specification | Obtained | SRC-011, Schedule 4 |
| Current system architecture diagram | Obtained within specification | SRC-011, p. 101 |
| System dependency inventory | Obtained within specification | SRC-011, p. 107 |
| System scope inventory | Obtained within specification | SRC-011, p. 116 |
| As-is business process descriptions | Obtained within specification | SRC-011, pp. 117–135 |
| Functional requirements | Obtained within specification | SRC-011, pp. 117–135 |
| Non-functional requirements | Obtained within specification | SRC-011, p. 135 |
| Supplier tender response | Substantially redacted | SRC-011, Schedule 5 |
| Contract award notice | Indexed text obtained | SRC-018 |
| Contract variation form | Blank template obtained | SRC-011, Schedule 9 |
| Exit plan | Prescribed; completed plan not obtained | SRC-011, Schedule 12 |
| Asset register | Prescribed; completed register not obtained | SRC-011, Schedule 12, 4.2.1 |
| Subcontract and agreement register | Prescribed; completed register not obtained | SRC-011, Schedule 12, 4.2.1 |
| Technical infrastructure records | Prescribed; records not obtained | SRC-011, Schedule 12, 4.2.2 |
| Authority meeting minutes | Obtained | SRC-017 |
| Programme status reports | Referenced; individual reports not obtained | SRC-017, 7.5 |

### 4.2 Requirements Representation

The specification captures functional requirements
alongside descriptions of existing business processes.

The functional requirements are organised into five
business areas:

- Inspections.
- Business Support Inspection Scheduling.
- Licensing.
- Policy.
- Clinical Governance.

The specification uses tables containing:

- Process area or stage.
- Existing process description.
- Proposed requirements.

Several proposed requirements and implementation decisions
are marked as subject to further confirmation.

A precise count of individual functional requirements
has not been assigned because their boundaries are not
consistently distinguishable within the process tables.

(SRC-011, pp. 96, 117–135)

### 4.3 Scope Inventory Analysis

The specification contains 12 entries in its system scope
inventory.

| Scope Position | Number of Entries |
|---|---:|
| Must be replaced | 5 |
| Could be replaced | 2 |
| Will not be replaced | 5 |
| Total | 12 |

These counts represent scope inventory entries rather than
a count of individual functional requirements or necessarily
discrete physical systems.

(SRC-011, p. 116)

### 4.4 Artefact Findings

| Finding ID | Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-002-FND-001 | Project background, business drivers, existing architecture and requirements are captured within a common specification. | Observed | SRC-011, pp. 96–101 |
| PRJ-002-FND-002 | Existing system dependencies are documented using source, destination and process descriptions. | Observed | SRC-011, p. 107 |
| PRJ-002-FND-003 | Project scope is communicated through the proposed disposition of existing systems. | Observed | SRC-011, p. 116 |
| PRJ-002-FND-004 | Functional requirements are recorded alongside descriptions of existing business processes. | Observed | SRC-011, pp. 117–135 |
| PRJ-002-FND-005 | Some requirements and design decisions remain subject to confirmation within the specification. | Observed | SRC-011, pp. 117–135 |
| PRJ-002-FND-006 | Non-functional requirements include references to external standards and guidance. | Observed | SRC-011, p. 135 |

## 5. Domain Concepts

| Candidate Concept | Observed or Referenced Characteristics | Classification | Source |
|---|---|---|---|
| Project | Purpose, scope, customer and supplier | Observed | SRC-011 |
| Business driver | Reason for undertaking the transformation | Observed | SRC-011, pp. 97–98 |
| Existing system | Name, description, dependencies and scope position | Observed | SRC-011, pp. 101–116 |
| Business process | Process area, activity and current implementation | Observed | SRC-011, pp. 117–135 |
| Process stage | Constituent activity within a business process | Observed | SRC-011, pp. 117–135 |
| Requirement | Desired capability, process improvement or applicable condition | Observed | SRC-011, pp. 117–135 |
| Scope position | Intended disposition of a system within the project | Observed | SRC-011, p. 116 |
| System dependency | Related systems and description of their interaction | Observed | SRC-011, p. 107 |
| Specification | Collection of project context and required system capabilities | Observed | SRC-011, Schedule 4 |
| Standard | External reference informing system or delivery expectations | Observed | SRC-011, p. 135 |
| Contract | Agreement governing the relationship and obligations of contracting parties | Observed | SRC-011 |
| Contractual obligation | Responsibility or condition imposed by the contract | Prescribed | SRC-011, Schedules 2 and 12 |
| Variation | Proposed or agreed amendment to a contract | Observed / prescribed in template and governing conditions | SRC-011, pp. 52–53, 184–185 |
| Governance decision | Recorded determination concerning project or programme oversight | Observed | SRC-017, 7.11–7.12 |
| Project risk | Uncertainty or condition associated with delivery and existing technology | Referenced in observed evidence | SRC-011, p. 98; SRC-017, 7.4 |
| Status report | Information communicated to a governance or management body | Referenced in observed evidence | SRC-017, 7.5 |
| Asset register | Records of assets and their ownership status | Prescribed | SRC-011, Schedule 12, 4.2.1 |
| Exit plan | Planned arrangements for transferring services and supporting knowledge | Prescribed | SRC-011, Schedule 12, 3.1 |

These concepts retain their meaning within the examined
project context.

Their ultimate representation within a conceptual domain
model remains undetermined.

## 6. Actors and Activities

### 6.1 Actors

| Actor | Role in the Engineering Context | Evidence |
|---|---|---|
| HFEA | Customer organisation responsible for commissioning the transformation. | SRC-011, pp. 1–3 |
| Ceox Services Ltd | Selected delivery partner responsible for supplying contracted services. | SRC-011, pp. 1–3 |
| DHSC commercial team | Supports procurement activities. | SRC-017, 7.3 |
| HFEA business departments | Represent existing business processes and operational knowledge relevant to requirements. | SRC-011, pp. 99–100, 117–135 |
| HFEA IT team | Provides internal technology support and is expected to coordinate support escalation. | SRC-011, pp. 100, 136 |
| Authority members | Participate in governance and oversight decisions. | SRC-017, 7.7–7.12 |
| Programme Board | Participates in the wider programme governance structure. | SRC-017, 7.5 |
| Audit and Governance Committee | Receives programme reporting and is assigned oversight responsibility. | SRC-017, 7.5, 7.11–7.12 |
| Authorised representatives | Provide contractual authorisation where required. | SRC-011, Schedule 2, 20.2; Schedule 9 |
| Exit managers | Coordinate contractual exit and service transfer arrangements. | SRC-011, Schedule 12, 4.1 |

Governance actors identified from SRC-017 relate to the
wider Phoenix Programme unless their project-specific
responsibilities are otherwise established.

### 6.2 Activity Findings

| Finding ID | Activity or Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-002-FND-007 | HFEA documents business processes and existing system behaviour to establish transformation needs. | Observed | SRC-011, pp. 101–135 |
| PRJ-002-FND-008 | Existing process descriptions are used to contextualise proposed requirements. | Observed | SRC-011, pp. 117–135 |
| PRJ-002-FND-009 | HFEA issues an invitation to tender and receives supplier proposals. | Observed | SRC-011, p. 3; SRC-018, Section V |
| PRJ-002-FND-010 | HFEA selects a supplier and concludes a services contract. | Observed | SRC-011, pp. 1–3; SRC-018, Section V |
| PRJ-002-FND-011 | Programme progress and risks are communicated through governance and management reporting arrangements. | Observed as reported arrangements | SRC-017, 7.4–7.5 |
| PRJ-002-FND-012 | The parties are expected to maintain and transfer knowledge needed for service continuity and supplier transition. | Prescribed | SRC-011, Schedule 12 |

## 7. Relationships and Multiplicities

### 7.1 Relationship Findings

| Finding ID | Related Concepts | Relationship | Classification | Evidence |
|---|---|---|---|---|
| PRJ-002-FND-013 | Business driver and project | Business drivers explain the need for the transformation. | Observed | SRC-011, pp. 97–98 |
| PRJ-002-FND-014 | Business process and requirement | Process descriptions contextualise proposed requirements. | Observed | SRC-011, pp. 117–135 |
| PRJ-002-FND-015 | Existing system and existing system | Systems interact with and depend upon other systems. | Observed as documented current-state relationships | SRC-011, p. 107 |
| PRJ-002-FND-016 | System and scope position | Each examined scope entry has an assigned replacement disposition. | Observed | SRC-011, p. 116 |
| PRJ-002-FND-017 | Requirement and external standard | Non-functional requirements reference external standards or guidance. | Observed | SRC-011, p. 135 |
| PRJ-002-FND-018 | Contract and specification | The specification forms part of the contractual documentation. | Observed | SRC-011, p. 10; Schedule 4 |
| PRJ-002-FND-019 | Variation and contract | A contractual variation amends an existing contract. | Prescribed | SRC-011, Schedule 9 |
| PRJ-002-FND-020 | Governance body and status report | Governance bodies receive information about programme progress. | Observed as reported arrangements | SRC-017, 7.5 |
| PRJ-002-FND-021 | Asset and ownership status | Asset ownership information is to be maintained in a register. | Prescribed | SRC-011, Schedule 12, 4.2.1 |
| PRJ-002-FND-022 | Exit plan and registers | Updated registers are to accompany revised exit plans. | Prescribed | SRC-011, Schedule 12, 4.4 |

### 7.2 Observed Counts

| Relationship or Collection | Observed Count | Evidence |
|---|---|---|
| Specification to functional business areas | Five identified functional business areas. | SRC-011, p. 96 |
| Scope inventory to scope entries | Twelve entries. | SRC-011, p. 116 |
| Scope entry to scope position | One recorded scope position per examined entry. | SRC-011, p. 116 |
| Contract to named contracting parties | Two named parties. | SRC-011, pp. 1–3 |
| Procurement exercise to tender responses | Twenty tender responses reported in the award notice. | SRC-018, Section V |
| Procurement exercise to selected supplier | One selected supplier identified. | SRC-018, Section V |

The observed counts do not establish universal domain
multiplicity restrictions.

## 8. Knowledge Lifecycle

### 8.1 Lifecycle Findings

| Finding ID | Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-002-FND-023 | Existing system and process knowledge is used to establish the context for transformation requirements. | Observed | SRC-011, Schedule 4 |
| PRJ-002-FND-024 | Requirements and implementation arrangements may require confirmation or refinement following preparation of the initial specification. | Observed uncertainty; subsequent refinement not established | SRC-011, pp. 117–135 |
| PRJ-002-FND-025 | The specification and supplier tender become components of the contractual documentation. | Observed | SRC-011, Schedule 1, Clause 2 |
| PRJ-002-FND-026 | Contractual changes require an agreed method of authorisation. | Prescribed | SRC-011, Schedule 2, Clause 20 |
| PRJ-002-FND-027 | Previous contractual provisions and variations remain effective except where subsequently amended. | Prescribed | SRC-011, Schedule 9 |
| PRJ-002-FND-028 | Engineering and service documentation is expected to support maintenance, testing, operation and subsequent transfer. | Prescribed | SRC-011, Schedule 12, 1.1 |
| PRJ-002-FND-029 | Asset records, technical infrastructure information and relevant agreements are expected to be maintained throughout the contract term. | Prescribed | SRC-011, Schedule 12, Clause 4 |

### 8.2 Preliminary Lifecycle Account

The examined evidence supports the following account of
engineering knowledge progression:

1. Existing business and technology challenges are identified.
2. Current systems, dependencies and business processes are
   documented.
3. Expected capabilities and project boundaries are
   established within the specification.
4. The specification informs procurement and supplier proposal
   preparation.
5. Following supplier selection, the specification and tender
   become components of the contractual agreement.
6. Changes are expected to be managed through applicable
   contractual approval arrangements.
7. Engineering and service documentation is expected to be
   maintained throughout delivery and ongoing support.
8. Retained engineering knowledge is expected to facilitate
   future service transition or supplier replacement.

The existing specification, procurement history and
contractual documentation establish evidence for the earlier
activities.

Actual variations, completed service documentation and
subsequent service transfer activities have not been examined.

## 9. Domain Rules and Constraints

| Finding ID | Rule or Convention | Classification | Evidence |
|---|---|---|---|
| PRJ-002-FND-030 | The scope inventory uses replacement, conditional replacement and non-replacement classifications. | Observed | SRC-011, p. 116 |
| PRJ-002-FND-031 | Conflicts between contractual documents are resolved using an established order of precedence. | Prescribed | SRC-011, Schedule 1, Clause 2 |
| PRJ-002-FND-032 | Contractual changes become binding through the applicable agreed approval mechanism. | Prescribed | SRC-011, Schedule 2, Clause 20 |
| PRJ-002-FND-033 | The variation form identifies the contract, amendment details and authorisation by both contracting parties. | Observed template | SRC-011, Schedule 9 |
| PRJ-002-FND-034 | Changes recorded through a variation do not invalidate unaffected contractual provisions. | Prescribed | SRC-011, Schedule 9 |
| PRJ-002-FND-035 | Engineering documentation must provide sufficient information to support a competent replacement service provider. | Prescribed | SRC-011, Schedule 12, 1.1 |
| PRJ-002-FND-036 | Registers and technical infrastructure information are expected to remain current during the contract term. | Prescribed | SRC-011, Schedule 12, Clause 4 |

These rules and conventions are project-specific.
Their wider applicability remains subject to comparative
investigation.

## 10. Knowledge Management Challenges

| Finding ID | Challenge | Classification | Evidence |
|---|---|---|---|
| PRJ-002-FND-037 | Legacy bespoke systems are reported to be difficult to maintain following the departure of original developers. | Observed as a reported challenge | SRC-011, p. 97 |
| PRJ-002-FND-038 | Proposed requirements are embedded within process descriptions without a consistently identifiable individual requirement structure. This may complicate independent reference, counting and traceability. | Observed representation; implications inferred | SRC-011, pp. 117–135 |
| PRJ-002-FND-039 | Requirements marked as subject to confirmation introduce a need to resolve uncertainty and maintain resulting decisions. | Observed indicators of uncertainty; maintenance implications inferred | SRC-011, pp. 117–135 |
| PRJ-002-FND-040 | Multiple systems and documented dependencies increase the amount of context needed to understand the effects of system replacement. | Inferred | SRC-011, pp. 101–116 |
| PRJ-002-FND-041 | Contractual information is distributed across multiple related documents, requiring an explicit precedence rule to resolve potential conflicts. | Observed document structure and prescribed resolution rule | SRC-011, Schedule 1, Clause 2 |
| PRJ-002-FND-042 | Service continuity depends partly on the availability and currency of engineering documentation and technical infrastructure information during supplier transition. | Prescribed dependency; actual transition outcomes unknown | SRC-011, Schedule 12 |

The specification additionally reports challenges concerning
organisational document collaboration, records management
and information migration.

These findings provide supplementary context but are not
treated as direct evidence of engineering-specific knowledge
management without further justification.

## 11. Research Objective Coverage

| Objective | Coverage | Commentary |
|---|---|---|
| ROBJ-001 | Supported | Multiple engineering artefacts, knowledge representations and candidate concepts identified. |
| ROBJ-002 | Supported | Customer, supplier, business, technical and governance participants identified. |
| ROBJ-003 | Supported | Documented current-state analysis, procurement, governance and prescribed knowledge maintenance activities identified. |
| ROBJ-004 | Supported | Relationships between processes, requirements, systems, specifications and contractual obligations identified. |
| ROBJ-005 | Partially supported | Knowledge progression and prescribed change and maintenance arrangements identified; actual revision histories unavailable. |
| ROBJ-006 | Supported | Scope conventions, document precedence and contractual change rules identified. |
| ROBJ-007 | Pending comparative analysis | Requires findings from additional projects. |
| ROBJ-008 | Supported | Reported maintenance challenges and potential knowledge traceability limitations identified. |

Coverage assessments describe the contribution of this
individual investigation rather than achievement of the
overall domain research objectives.

## 12. Findings and Outstanding Questions

### 12.1 Summary

The HFEA investigation demonstrates an approach to
engineering knowledge capture in which project background,
existing architecture, system dependencies, business
processes, requirements and project scope are incorporated
within a common specification.

Requirements are documented in context with the business
processes they seek to support or improve.

The project also provides evidence of contractual document
precedence, formal amendment mechanisms and prescribed
engineering knowledge maintenance obligations.

The contract establishes an expectation that retained
engineering knowledge should support ongoing maintenance
and eventual service transfer.

### 12.2 Outstanding Questions

- How were existing process descriptions elicited and
  validated with business participants?
- Were individually identified requirements established
  during subsequent discovery or implementation activities?
- How were unresolved requirements confirmed and recorded?
- Were requirements traced to delivered capabilities and
  verification evidence?
- How were changes to requirements distinguished from
  changes requiring contractual variation?
- What engineering knowledge management mechanisms were
  used during delivery?
- Were the prescribed engineering documentation, registers
  and exit arrangements established and maintained?
- Which programme-level governance practices were applied
  directly to the selected transformation project?

These questions remain open pending additional evidence
or comparative investigation.
