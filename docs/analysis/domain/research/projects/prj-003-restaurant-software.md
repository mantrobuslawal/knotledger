# PRJ-003 - Restaurant Software Domain Research

## 1. Purpose

This document records the investigation into engineering
knowledge management practices associated with a commercial
restaurant software development project.

The investigation contributes to the establishment of an
evidence-based understanding of the existing domain within
the KnotLedger research scope.

## 2. Project Context

| Attribute | Description |
|---|---|
| Project ID | PRJ-003 |
| Project | Restaurant Software Development Project |
| Customer | Creative Profit Enterprise Limited |
| Supplier | Guangzhou 3E Network Technology Company Limited (as named in agreement body) |
| Agreement Reference | XS202201RJ02 |
| Primary Sampling Category | Commercial |
| Delivery Context | Commissioned software development |

The project concerns a contracted restaurant management
software solution.

The supplier is identified differently in the SEC exhibit
description and the agreement body. The relationship
between these names has not been independently resolved.

### 2.1 Project Timeline

| Date | Event | Classification | Evidence |
|---|---|---|---|
| 2022-01-12 | Agreement execution. | Observed | SRC-007, signature section |
| 2022-07-29 | Contractual software delivery deadline. | Prescribed | SRC-007, Section 1 |
| Q4 2022 | Supplier group reports launching its restaurant management software in Hong Kong. | Observed as company-reported product information | SRC-021, Restaurant Management Software System |
| 2024-01-19 | Registration statement containing the agreement filed with the SEC. | Observed | SRC-021, filing metadata |

The reported product launch cannot independently be
attributed to fulfilment of this specific agreement.

## 3. Evidence Sources

| Source ID | Title | Investigation Coverage |
|---|---|---|
| SRC-007 | Software Development Agreement - Exhibit 10.17 | Agreement and appended specification examined. |
| SRC-021 | 3E Network Technology Group Limited Registration Statement | Relevant software development practices and restaurant product information examined. |

SRC-021 provides supplementary organisational context.
It does not independently establish project-specific
engineering activities or acceptance outcomes.

## 4. Engineering Artefacts

### 4.1 Artefact Inventory

| Artefact | Availability | Evidence |
|---|---|---|
| Development agreement | Obtained | SRC-007 |
| Functional specification | Obtained | SRC-007, Appendix A |
| Product prototype | Prescribed | SRC-007, Appendix A |
| Visual design | Prescribed | SRC-007, Appendix A |
| Source and object code | Prescribed | SRC-007, Section 1 |
| Engineering working records | Prescribed | SRC-007, Section 2 |
| Engineering findings and recommendations | Prescribed | SRC-007, Section 1 |
| User manual | Prescribed | SRC-007, Section 8 |
| Testing evidence | Not obtained; testing activities prescribed | SRC-007, Appendix A |
| Acceptance records | Not obtained; acceptance events referenced | SRC-007, Section 3 |
| Registration statement | Obtained | SRC-021 |

### 4.2 Specification Structure

The appended specification contains eight numbered
delivery categories.

These distinguish development activities, supporting
equipment, verification, implementation and training.

The development category contains six application or
component groupings.

| Component Grouping | Functionality Entries |
|---|---:|
| iOS application | 14 |
| Android application | 14 |
| H5 web application | 7 |
| Android handheld terminal | 5 |
| Point-of-sale application | 5 |
| Web administration | 11 |
| Total | 56 |

The counts represent entries within the specification,
not necessarily distinct or independently verifiable
requirements.

### 4.3 Artefact Findings

| Finding ID | Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-003-FND-001 | The functional specification is incorporated into the commercial agreement. | Observed | SRC-007, Section 1 |
| PRJ-003-FND-002 | Specification entries are grouped by delivery activity and software component. | Observed | SRC-007, Appendix A |
| PRJ-003-FND-003 | Equivalent functionality descriptions occur across multiple application components. | Observed | SRC-007, Appendix A |
| PRJ-003-FND-004 | The developer is expected to maintain current engineering working records. | Prescribed | SRC-007, Section 2 |

## 5. Domain Concepts

| Candidate Concept | Relevant Characteristics | Evidence |
|---|---|---|
| Development agreement | Commercial parties and obligations | SRC-007 |
| Specification | Contractually incorporated technical expectations | SRC-007, Appendix A |
| Delivery activity | Grouping of planned engineering work | SRC-007, Appendix A |
| Application component | Organisational grouping for functionality | SRC-007, Appendix A |
| Functionality | Described software capability | SRC-007, Appendix A |
| Engineering record | Knowledge produced or maintained during development | SRC-007, Section 2 |
| Change request | Proposed amendment to the specification | SRC-007, Section 6 |
| Acceptance | Customer decision associated with delivery progression | SRC-007, Section 3 |
| Payment milestone | Payment associated with a contractual event | SRC-007, Section 3 |
| Confidential information | Information subject to disclosure restrictions | SRC-007, Section 7 |
| Warranty | Continuing obligation associated with conformity to specifications | SRC-007, Section 9 |

The concepts retain their project-specific context.
Their eventual conceptual classification remains
subject to comparative analysis.

## 6. Actors and Activities

### 6.1 Actors

| Actor | Role | Evidence |
|---|---|---|
| Buyer | Commissions development and makes relevant commercial decisions. | SRC-007 |
| Developer | Responsible for delivering the contracted software. | SRC-007 |
| Developer personnel | Undertake contracted engineering activities. | SRC-007, Section 5 |
| Buyer management | Receives findings and recommendations. | SRC-007, Section 1 |
| Buyer personnel | Intended recipients of user training. | SRC-007, Section 8 |

### 6.2 Activity Findings

| Finding ID | Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-003-FND-005 | The buyer is entitled to monitor relevant development activities. | Prescribed | SRC-007, Section 5 |
| PRJ-003-FND-006 | The developer is expected to communicate engineering findings to customer management. | Prescribed | SRC-007, Section 1 |
| PRJ-003-FND-007 | The buyer may request changes to the specification. | Prescribed | SRC-007, Section 6 |
| PRJ-003-FND-008 | Changes affecting cost or schedule require consultation and a customer decision. | Prescribed | SRC-007, Section 6 |
| PRJ-003-FND-009 | The supplier describes customer collaboration during requirements analysis and specification preparation as part of its general development practices. | Observed as organisational self-report | SRC-021, software solutions discussion |

The organisational practices described in SRC-021 are
not assumed to have been followed in every respect
within PRJ-003.

## 7. Relationships and Multiplicities

### 7.1 Relationship Findings

| Finding ID | Related Concepts | Relationship | Classification | Evidence |
|---|---|---|---|---|
| PRJ-003-FND-010 | Specification and functionality | A specification contains descriptions of functionality. | Observed | SRC-007, Appendix A |
| PRJ-003-FND-011 | Application component and functionality | Component groupings organise functionality entries. | Observed | SRC-007, Appendix A |
| PRJ-003-FND-012 | Agreement and specification | Agreement incorporates the specification. | Observed | SRC-007, Section 1 |
| PRJ-003-FND-013 | Contractual event and payment | Payment instalments depend on identified events. | Prescribed | SRC-007, Section 3 |
| PRJ-003-FND-014 | Change request and delivery commitment | Proposed specification changes may affect delivery time or cost. | Prescribed | SRC-007, Section 6 |
| PRJ-003-FND-015 | Specification and warranty | Warranty obligations refer to conformity with the specification. | Prescribed | SRC-007, Section 9 |

### 7.2 Observed Counts

| Relationship or Collection | Observed Count | Evidence |
|---|---|---|
| Agreement to contracting parties | Two named parties. | SRC-007 |
| Specification to numbered delivery categories | Eight categories. | SRC-007, Appendix A |
| Development category to component groupings | Six groupings. | SRC-007, Appendix A |
| Component groupings to functionality entries | Fifty-six entries across six groupings. | SRC-007, Appendix A |
| Agreement to payment instalments | Four scheduled instalments. | SRC-007, Section 3 |

Observed counts do not establish universal
multiplicity restrictions.

## 8. Knowledge Lifecycle

### 8.1 Lifecycle Findings

| Finding ID | Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-003-FND-016 | Engineering expectations are captured in a specification forming part of the agreement. | Observed | SRC-007 |
| PRJ-003-FND-017 | The initial specification may be amended following customer requests. | Prescribed | SRC-007, Section 6 |
| PRJ-003-FND-018 | Engineering records are expected to remain available to the customer throughout development. | Prescribed | SRC-007, Section 2 |
| PRJ-003-FND-019 | User documentation supports knowledge transfer before acceptance. | Prescribed | SRC-007, Section 8 |
| PRJ-003-FND-020 | Confidential engineering records may be required to be returned to the buyer. | Prescribed | SRC-007, Section 7 |

### 8.2 Preliminary Lifecycle Account

The evidence establishes an agreed specification and
a prescribed sequence of development, verification,
delivery, acceptance and subsequent support obligations.

This is an account of the contractual expectations
rather than a verified history of project execution.

No individual specification revisions, acceptance
decisions or completed engineering records have
been obtained.

## 9. Domain Rules and Constraints

| Finding ID | Rule or Convention | Classification | Evidence |
|---|---|---|---|
| PRJ-003-FND-021 | Scheduled payments are linked to agreement execution, design acceptance, deployment and final acceptance. | Prescribed | SRC-007, Section 3 |
| PRJ-003-FND-022 | Contract modifications require written agreement signed by both parties. | Prescribed | SRC-007, Section 14 |
| PRJ-003-FND-023 | Access to confidential information is restricted to authorised recipients with an appropriate need. | Prescribed | SRC-007, Section 7 |
| PRJ-003-FND-024 | Engineering knowledge ownership and confidentiality obligations have consequences beyond contract termination. | Prescribed | SRC-007, Section 10 |
| PRJ-003-FND-025 | A twelve-month post-acceptance warranty applies to substantial conformity with specifications. | Prescribed | SRC-007, Section 9 |

The findings record the documented contractual expectations
within the investigated project rather than universal
engineering rules.

## 10. Knowledge Management Challenges

| Finding ID | Challenge | Classification | Evidence |
|---|---|---|---|
| PRJ-003-FND-026 | Repeated functionality descriptions across component groupings may create uncertainty about shared and component-specific expectations. | Observed repetition; implications inferred | SRC-007, Appendix A |
| PRJ-003-FND-027 | Distinct requirements cannot consistently be identified independently of their placement within the specification. | Inferred from observed specification structure | SRC-007, Appendix A |
| PRJ-003-FND-028 | Specification changes may require corresponding changes to contractual delivery and cost commitments. | Inferred from prescribed change arrangements | SRC-007, Section 6 |
| PRJ-003-FND-029 | The agreement acknowledges the importance of retaining and controlling engineering knowledge throughout development and at termination. | Prescribed; actual maintenance outcomes unknown | SRC-007, Sections 2 and 7 |
| PRJ-003-FND-030 | The supplier name differs between the exhibit description and the agreement body. The agreement annex is also referred to using differing labels. | Observed inconsistencies; underlying explanations unknown | SRC-007, exhibit description, Section 1 and Appendix A; SRC-021, exhibit index |

No evidence has been obtained demonstrating that these
potential challenges resulted in project failures or
additional costs.

## 11. Research Objective Coverage

| Objective | Coverage | Commentary |
|---|---|---|
| ROBJ-001 | Supported | Commercial specification and referenced engineering artefacts identified. |
| ROBJ-002 | Supported | Customer, developer and associated personnel roles identified. |
| ROBJ-003 | Partially supported | Contractually prescribed activities identified; actual execution not established. |
| ROBJ-004 | Supported | Associations between specifications, components, functionality and contractual commitments identified. |
| ROBJ-005 | Partially supported | Prescribed knowledge maintenance and modification arrangements identified. |
| ROBJ-006 | Supported | Change control, acceptance, confidentiality and warranty obligations identified. |
| ROBJ-007 | Pending comparative analysis | Requires findings from additional projects. |
| ROBJ-008 | Partially supported | Potential knowledge consistency, identification and maintenance challenges identified. |

## 12. Findings and Outstanding Questions

### 12.1 Summary

The investigation provides a commercial perspective on
the organisation and contractual use of engineering
knowledge.

The specification groups functionality by application
component and places engineering expectations within
a commercial agreement.

The agreement establishes relationships between technical
expectations, acceptance, payment and continuing
obligations.

The available evidence is strongest in contractual
requirements and prescribed development activities.
Detailed records of actual engineering execution have
not been obtained.

### 12.2 Outstanding Questions

- Were requirements assigned persistent identifiers
  during subsequent development?
- How were shared capabilities across application
  components identified and maintained?
- How were specification changes recorded and approved?
- What evidence supported design and software acceptance?
- Were software tests traced to individual requirements?
- Which engineering records were actually created
  and maintained?
- Was the reported product launch associated with
  completion of this specific agreement?
- What explains the differing supplier names and
  specification annex labels?

These questions remain open pending additional evidence
or comparative investigation.