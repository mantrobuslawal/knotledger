# PRJ-004 - Luvulis Domain Research

## 1. Purpose

This document records the investigation into engineering knowledge
management practices associated with the development of the initial
commercial version of the Luvulis Currency Conversion Service.

The investigation contributes to an evidence-based understanding
of the existing domain within the KnotLedger research scope.

## 2. Project Context

| Attribute | Description |
|---|---|
| Project ID | PRJ-004 |
| Project | Luvulis Currency Conversion Service - Initial Commercial Version |
| Customer | Luvulis Corporation |
| Supplier | Centuno Company Limited |
| Primary Sampling Category | Commercial |
| Delivery Context | Commissioned API and software development |
| Investigation Boundary | Development agreement dated 27 April 2026; earlier demonstration development and subsequent launch are contextual evidence. |

The project concerns development of the commercial version of an
existing demonstration service, following a customer decision to
continue development rather than release the demonstration publicly.

(SRC-008, Section 1; SRC-015, Management's Discussion and Analysis)

### 2.1 Project Timeline

| Date | Event | Classification | Evidence |
|---|---|---|---|
| 2026-04-13 | Completion of initial demonstration version reported. | Observed as company-reported information | SRC-015 |
| 2026-04-27 | Development agreement executed. | Observed | SRC-008, signature section |
| 2026-05-29 | Contractual completion date. | Prescribed | SRC-008, Section 2 |
| 2026-05-29 | Substantial completion reported retrospectively. | Observed as company-reported information | SRC-015 |
| 2026-06-23 | Registration statement filed; internal testing and intended launch described. | Observed as company-reported information | SRC-015 |
| 2026-07-01 | Commercial launch subsequently reported. | Observed as company-reported information | SRC-022 |
| 2026-08-31 | Quarterly report containing launch information filed. | Observed | SRC-022, filing metadata |

Reported completion and launch do not independently demonstrate
the fulfilment of every specified requirement or the passing of
every test. Formal acceptance records have not been obtained.

## 3. Evidence Sources

| Source ID | Title | Investigation Coverage |
|---|---|---|
| SRC-008 | Software Development Agreement - Exhibit 10.3 | Agreement and Exhibit A statement of work examined. |
| SRC-015 | Luvulis Corporation Registration Statement | Relevant descriptions of the demonstration, commercial development agreement, reported completion and internal testing examined. |
| SRC-022 | Luvulis Corporation Quarterly Report - Form 10-Q | Relevant section reporting commercial launch examined. |

SRC-015 and SRC-022 are corporate self-reports. Although they
provide a chronological record of reported progression, they are
not independent technical verification evidence.

## 4. Engineering Artefacts

### 4.1 Artefact Inventory

| Artefact | Availability | Evidence |
|---|---|---|
| Software development agreement | Obtained | SRC-008 |
| Statement of work | Obtained | SRC-008, Exhibit A |
| System requirements information | Required; individual records not obtained | SRC-008, Section 6 |
| Architecture and technical designs | Work described; individual design artefacts not obtained | SRC-008, Exhibit A |
| Software deliverables | Prescribed and substantial completion reported; deliverables not obtained | SRC-008, Section 5; SRC-015 |
| Verification results | Testing described; results not obtained | SRC-008, Exhibit A; SRC-015 |
| Written notice of deficiencies | Conditional artefact prescribed; actual notices not obtained | SRC-008, Section 2 |
| Agreement amendments | Prescribed where applicable; no amendment obtained | SRC-008, Section 12 |
| Earlier demonstration | Completion reported; not obtained | SRC-015 |
| Registration statement | Obtained | SRC-015 |
| Quarterly report | Obtained | SRC-022 |

The availability of a description of an engineering activity does
not establish that a distinct corresponding document was produced.

### 4.2 Statement of Work Structure

The statement of work combines planned technical work with
descriptions, effort estimates, target dates, hourly rates and
stage costs.

The following counts and effort totals are derived from Exhibit A.
Module labels are shortened for analytical purposes.

| Module | Planned Hours | Target Completion |
|---|---:|---|
| Architecture and setup | 30 | 2026-05-01 |
| Conversion engine | 80 | 2026-05-08 |
| Rate processing | 75 | 2026-05-15 |
| API endpoints | 65 | 2026-05-20 |
| Caching | 30 | 2026-05-22 |
| Security | 30 | 2026-05-24 |
| Quality assurance and testing | 50 | 2026-05-27 |
| Cloud deployment | 45 | 2026-05-29 |
| Total | 405 | |

These are contractual planning figures, not measured effort or
verified completion dates. Each row describes a work package,
which may encompass numerous expectations and activities.

It would be inappropriate to count the eight rows as eight
individual requirements.

### 4.3 Artefact Findings

| Finding ID | Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-004-FND-001 | The statement of work is incorporated into the agreement. | Observed | SRC-008, Section 1 |
| PRJ-004-FND-002 | A common work table records technical scope, effort, dates and commercial information. | Observed | SRC-008, Exhibit A |
| PRJ-004-FND-003 | Work descriptions group functional capability, technical decisions and quality-related activities together. | Observed | SRC-008, Exhibit A |
| PRJ-004-FND-004 | System requirements and approvals are identified as customer inputs, but are not available as a separate identified requirements set in the examined material. | Prescribed input; evidence availability observed | SRC-008, Section 6 |

## 5. Domain Concepts

The following candidate concepts have been identified in their
project-specific context. Their final conceptual classification
remains undetermined.

| Candidate Concept | Relevant Characteristics | Evidence |
|---|---|---|
| Development agreement | Parties and commercial obligations | SRC-008 |
| Statement of work | Agreed delivery scope | SRC-008, Exhibit A |
| Module | Grouping of planned technical work | SRC-008, Exhibit A |
| Deliverable | Result of contracted work | SRC-008, Section 5 |
| Customer input | Information, resources or approval needed for delivery | SRC-008, Section 6 |
| Requirement | Expected system capability or condition | SRC-008, Section 6 |
| Effort estimate | Planned hours associated with work | SRC-008, Exhibit A |
| Completion date | Planned delivery target | SRC-008, Exhibit A |
| Cost | Monetary amount associated with work | SRC-008, Exhibit A |
| Milestone | Contractually relevant delivery grouping or event | SRC-008, Section 3 |
| Demonstration | Pre-commercial version used for evaluation | SRC-015 |
| Review period | Time available for customer assessment | SRC-008, Section 2 |
| Material deficiency | Condition potentially preventing contractual acceptance | SRC-008, Section 2 |
| Notice | Written communication of a condition or decision | SRC-008, Sections 2 and 13 |
| Acceptance | Contractual recognition of delivery | SRC-008, Section 2 |
| Payment | Commercial obligation associated with specified events or dates | SRC-008, Section 3 |
| Licence / use entitlement | Permission to use delivered software | SRC-008, Section 5 |
| Launch | Commencement of commercial service availability | SRC-015; SRC-022 |

These entries are analytical candidates rather than a proposed
class diagram or implementation schema.

## 6. Actors and Activities

### 6.1 Actors

| Actor | Engineering Context | Evidence |
|---|---|---|
| Luvulis Corporation | Customer, source of required inputs and reviewer of delivery | SRC-008, Sections 2 and 6 |
| Centuno Company Limited | Contracted developer | SRC-008, Section 1 |
| Customer management | Decision-making following evaluation of the demonstration | SRC-015 |
| Third-party service providers | Referenced in customer input obligations; specific responsibilities not established | SRC-008, Section 6 |

### 6.2 Activity Findings

| Finding ID | Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-004-FND-005 | Management reports choosing continued development after evaluating the demonstration. | Observed as company-reported information | SRC-015 |
| PRJ-004-FND-006 | The customer supplies inputs and approvals required for contracted work. | Prescribed | SRC-008, Section 6 |
| PRJ-004-FND-007 | The developer is expected to deliver the agreed work packages. | Prescribed | SRC-008, Section 1 and Exhibit A |
| PRJ-004-FND-008 | Customer testing and review follow delivery; written deficiency notification may prevent deemed acceptance. | Prescribed | SRC-008, Section 2 |
| PRJ-004-FND-009 | Internal testing after reported substantial completion is described in the registration statement. | Observed as company-reported information | SRC-015 |
| PRJ-004-FND-010 | The company subsequently reports commercial launch. | Observed as company-reported information | SRC-022 |

These findings distinguish prescribed responsibilities from
reported activities. They do not establish a complete activity
history or the individuals performing each engineering task.

## 7. Relationships and Multiplicities

### 7.1 Relationship Findings

| Finding ID | Related Concepts | Relationship | Classification | Evidence |
|---|---|---|---|---|
| PRJ-004-FND-011 | Agreement and statement of work | Agreement incorporates statement of work. | Observed | SRC-008, Section 1 |
| PRJ-004-FND-012 | Statement of work and module | Work scope is decomposed into module entries. | Observed | SRC-008, Exhibit A |
| PRJ-004-FND-013 | Module and estimate / date / cost | Planning and commercial values contextualise each module. | Observed | SRC-008, Exhibit A |
| PRJ-004-FND-014 | Customer input and delivery schedule | Late inputs may affect planned delivery. | Prescribed | SRC-008, Section 6 |
| PRJ-004-FND-015 | Deliverable and review period | Delivery initiates customer assessment. | Prescribed | SRC-008, Section 2 |
| PRJ-004-FND-016 | Notice and acceptance | A qualifying deficiency notice affects the default acceptance outcome. | Prescribed | SRC-008, Section 2 |
| PRJ-004-FND-017 | Payment and permitted use | Full payment changes the customer's contractual use entitlement. | Prescribed | SRC-008, Section 5 |

### 7.2 Observed Counts

| Relationship or Collection | Observed Count | Evidence |
|---|---|---|
| Agreement to contracting parties | Two named parties. | SRC-008 |
| Statement of work to module entries | Eight entries. | SRC-008, Exhibit A |
| Module entry to planned hours | One value per examined entry. | SRC-008, Exhibit A |
| Module entry to target date | One value per examined entry. | SRC-008, Exhibit A |
| Agreement to payment instalments | Two instalments. | SRC-008, Section 3 |

The observed counts do not independently establish universal
multiplicity constraints. A module entry is not assumed to be
equivalent to a delivered software component.

## 8. Knowledge Lifecycle

### 8.1 Lifecycle Findings

| Finding ID | Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-004-FND-018 | Evaluation of a demonstration is reported as informing a subsequent development decision. | Observed as company-reported information | SRC-015 |
| PRJ-004-FND-019 | Commercial development expectations are recorded in a contractual statement of work. | Observed | SRC-008, Exhibit A |
| PRJ-004-FND-020 | Substantial completion and later internal testing are reported as distinct conditions. | Observed as company-reported information | SRC-015 |
| PRJ-004-FND-021 | Additional work beyond the agreed scope requires a separate agreement. | Prescribed | SRC-008, Section 7 |
| PRJ-004-FND-022 | Commercial launch is reported following the earlier internal testing account. | Observed as company-reported information | SRC-015; SRC-022 |

### 8.2 Preliminary Lifecycle Account

The examined evidence provides a project progression from
demonstration and evaluation, through an additional development
agreement, to reported substantial completion, internal testing
and subsequent commercial launch.

This lifecycle account is supported by the dated agreement and
successive corporate filings. Intermediate requirement revisions,
engineering deliverables, actual test results and customer
acceptance decisions have not been examined.

The evidence does not establish that every planned module was
completed individually by its specified date.

## 9. Domain Rules and Constraints

| Finding ID | Rule or Convention | Classification | Evidence |
|---|---|---|---|
| PRJ-004-FND-023 | The customer review window is three business days. Acceptance defaults in the absence of timely written notification of material deficiencies. | Prescribed | SRC-008, Section 2 |
| PRJ-004-FND-024 | Contract amendments require written approval by both parties. | Prescribed | SRC-008, Section 12 |
| PRJ-004-FND-025 | The second payment is governed by a specified latest date or an earlier completion-relative deadline, rather than an explicit test-pass trigger. | Prescribed | SRC-008, Section 3 |
| PRJ-004-FND-026 | Delivery and acceptance do not themselves transfer intellectual property rights. | Prescribed | SRC-008, Section 5 |
| PRJ-004-FND-027 | Commercial use rights are distinguished from limited pre-payment evaluation rights. | Prescribed | SRC-008, Section 5 |
| PRJ-004-FND-028 | Confidentiality obligations survive termination. | Prescribed | SRC-008, Section 9 |

These rules describe the examined contractual context and do not
establish universally applicable engineering rules.

## 10. Knowledge Management Challenges

| Finding ID | Challenge | Classification | Evidence |
|---|---|---|---|
| PRJ-004-FND-029 | Work packages combine multiple capabilities, technical decisions and delivery activities. This may complicate the identification of distinct requirements and their verification criteria. | Observed representation; consequences inferred | SRC-008, Exhibit A |
| PRJ-004-FND-030 | Dependencies on customer inputs may require coordinated tracking of approvals, requirements availability and schedule implications. | Inferred from prescribed arrangements | SRC-008, Section 6 |
| PRJ-004-FND-031 | Planned completion, reported substantial completion, internal review, contractual acceptance and commercial launch represent potentially distinct events. A single status may obscure these distinctions. | Inferred from observed and prescribed distinctions | SRC-008, Section 2; SRC-015; SRC-022 |
| PRJ-004-FND-032 | Calendar dates and estimates alone do not establish actual work completion or verification results. | Inferred from evidence limitations | SRC-008, Exhibit A; SRC-015 |

These challenges are analytical observations and possible
implications, not evidence of actual project failures.

## 11. Research Objective Coverage

| Objective | Coverage | Commentary |
|---|---|---|
| ROBJ-001 | Supported | Commercial agreement, statement of work and referenced artefacts identified. |
| ROBJ-002 | Supported | Customer, developer and management responsibilities identified. |
| ROBJ-003 | Partially supported | Prescribed delivery and assessment workflows, together with reported progression, identified. |
| ROBJ-004 | Supported | Relationships and observed counts associated with planning, work, delivery and acceptance identified. |
| ROBJ-005 | Partially supported | Reported product progression established; detailed evolution of requirements and engineering records unavailable. |
| ROBJ-006 | Supported | Acceptance, amendment, payment and usage conventions identified. |
| ROBJ-007 | Pending comparative analysis | Requires findings from additional projects. |
| ROBJ-008 | Partially supported | Potential challenges concerning granularity, input dependencies and delivery status identified. |

Coverage describes the contribution of this investigation and
does not establish achievement of the overall research objectives.

## 12. Findings and Outstanding Questions

### 12.1 Summary

The Luvulis investigation provides a commercial example in which
engineering scope, estimated effort, target dates and costs are
recorded together within a statement of work.

It also illustrates the importance of distinguishing technical
delivery, internal testing, contractual acceptance, payment and
commercial release.

Successive corporate filings provide a stronger reported
progression narrative than is available from the contract alone,
but they cannot substitute for original engineering records or
independent verification.

### 12.2 Outstanding Questions

- Were individual requirements and acceptance criteria created
  separately from the statement of work?
- How were requirements, module descriptions and specific
  verification activities linked?
- Were actual effort and completion dates recorded for each module?
- How were customer inputs, approvals and dependencies tracked?
- Did the customer formally accept the deliverables, and were
  any material deficiencies notified?
- What engineering artefacts resulted from the earlier
  demonstration evaluation?
- Which technical changes were made before the commercial launch?

These questions remain open pending additional evidence or
comparative investigation.
