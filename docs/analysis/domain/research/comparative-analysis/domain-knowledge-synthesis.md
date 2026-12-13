# As-Is Domain Knowledge Synthesis

**Status:** Draft for review  
**Research stage:** As-is domain investigation — knowledge synthesis and gap analysis  
**Scope:** Conventional end-to-end software engineering knowledge, across independent, commercial, open-source and public-sector contexts.

## 1. Purpose

This document brings together the empirical project investigations, supplementary engineering guidance and existing domain understanding to establish a sufficiently representative understanding of conventional software engineering.

The objective is to describe the current domain, including its variation, imperfect practices and gaps in knowledge. It is not to prescribe an ideal lifecycle, define a universal ontology, or determine how KnotLedger will manage knowledge.

This synthesis supplements rather than replaces the [concept inventory](concept-inventory.md) and [terminology analysis](terminology-analysis.md). It is a basis for subsequent conceptual classification, property and temporal analysis, relationship analysis, context and domain storytelling, and conceptual UML.

## 2. Evidence and method

| Evidence basis | Source | Use and limitations |
|---|---|---|
| Case evidence (E) | PRJ-001–PRJ-009; [source register](../source-register.md) and [concept inventory](concept-inventory.md) | Contextual evidence of observed, reported, prescribed or inferred practices. The original modality and limitations remain applicable. |
| Reference guidance (R) | [SRC-009: NASA Software Engineering and Assurance Handbook](../projects/references/src-009-nasa.md), NASA-HDBK-2203 Version D | Guidance and prescribed engineering practices; not evidence of an additional project's execution. |
| Reference guidance (V) | Suzanne and James Robertson, *Mastering the Requirements Process*; public [Volere FAQs](https://www.volere.org/resources/volere-faqs/), [Ten Tests for Requirements](https://www.volere.org/ten-tests-for-requirements/) and [Requirements Process Design](https://www.volere.org/services/requirements-process-design/) | Requirements discovery, scope, fit criteria, evaluation and adaptation to project circumstances. Public companion resources checked 13 December 2026; no claim of a complete review of the book or its process model. |
| Domain knowledge (D) | Agreed project-owner and analyst discussions across the ten engineering areas | Established general engineering knowledge and illustrative scenarios. Not independently observed in the sample merely because discussed. |
| Synthesis (S) | Comparison of the above sources and the [terminology decisions](terminology-analysis.md) | Provisional interpretation and generalisation. Can be revised when further evidence becomes available. |

Source baselines: inventory Git blob `86fdc58efaa8a462b85c9213a45113608850f821`; terminology analysis Git blob `3e9974dcea197f7123a22c35ffc21b99356a093b`.

The existing register contains 197 distinct exact labels (160 project-associated and 37 NASA-only), and 83 actor/role observations. These are not counts of independently meaningful domain concepts. The present document does not change their provenance or project occurrence counts. New candidate terminology is supplementary, not newly observed empirical evidence.

### 2.1 Synthesis approach

- Preserve original terms, source IDs, contextual meanings and evidence modality.
- Compare meanings, not just wording; use the reviewed terminology decisions as provisional interpretations.
- Add relevant general knowledge even if not explicitly present in the sampled concept tables.
- Distinguish explicitly supported observations from reference prescriptions, general domain knowledge and analytical interpretations.
- Treat an absent label as a coverage gap, not evidence that a concept is absent from a project or the wider domain.
- Use a pragmatic sufficiency criterion: the conceptual investigation should cover ordinary end-to-end engineering, without attempting exhaustive specialism-specific modelling.
- Keep solution ideas separate from the description of existing practice.

## 3. Generalised as-is lifecycle

Three perspectives are distinct and related.

| Perspective | Meaning |
|---|---|
| Project lifecycle | Progression of an organised engineering undertaking, including its establishment, planning, delivery and possible closure. |
| Product lifecycle | Existence and evolution of the resulting software product, including operation, maintenance, replacement or retirement. |
| Engineering knowledge | Concepts, artefacts, occurrences, decisions and associations established across both lifecycles. |

A project may be established in response to knowledge that already exists. A product can outlive its originating project. One product may be associated with successive undertakings, and a project may produce several outputs. Independent and open-source projects may not have formal starts, closing ceremonies, contracts or subsequent deployment obligations.

### 3.1 Overall activity flow

```mermaid
flowchart TD
    A["Problem, opportunity or need"] --> B["Project inception"]
    B --> C["Initial planning and commitments"]
    C --> D
    subgraph ENG["Iterative engineering activities"]
        D["Requirements engineering"] <--> E["Architecture"]
        E <--> F["Software design"]
        F <--> G["Implementation"]
        G <--> H["Verification and validation"]
        H -. Findings and new knowledge .-> D
    end
    H --> I["Release and delivery"]
    I --> J["Deployment or transition, where applicable"]
    J --> K["Operations and maintenance"]
    I -. Consumer-managed operation .-> K
    K -. New needs and undertakings .-> B
    K -. Operational findings .-> D
    K --> L["Retirement or replacement"]
    X["Ongoing planning, governance, assurance, risk, change and configuration management"]
    X -.- ENG
    X -.- K
```

The arrows indicate common activity progression or feedback, not mandatory ordering, exclusive gates, formal relationships, cardinalities or a project-specific methodology. Verification and validation, planning and other cross-cutting activities can occur before, during and after implementation. Delivery can occur incrementally; a release need not be followed by deployment managed by the delivering project. Product retirement is not the same as project closure.

### 3.2 Activity areas and typical knowledge

| Area | Typical question | Illustrative knowledge |
|---|---|---|
| Inception | Why undertake the work? | Problems, needs, objectives, scope, alternatives, decisions |
| Planning and commercial management | How is work organised and what commitments apply? | Plans, resources, estimates, work, obligations, milestones |
| Requirements | What is needed? | Sources, requirements, rationale, fit criteria |
| Architecture | What significant structures and choices are appropriate? | Drivers, structures, alternatives, decisions, trade-offs |
| Design | How is the intended solution described? | Elements, responsibilities, models, interfaces |
| Implementation | How is the software realised? | Code, components, changes, commits, builds |
| Verification and validation | What expectations have been evaluated? | Criteria, definitions, executions, results, evidence |
| Release and deployment | What is delivered and introduced into use? | Versions, releases, packages, deployments, configurations |
| Operations and maintenance | What happens in use and how does it evolve? | Measurements, incidents, findings, corrective work |
| Governance and assurance | How are activities directed and evaluated? | Policies, responsibilities, controls, approvals, assurance |

These are analytical areas, not mutually exclusive concept categories. For example, decisions occur in every area, and requirements may arise from operational experience.

## 4. Knowledge synthesis by area

The following sections reconcile selected existing inventory entries with the concepts discussed during the synthesis. The cited INV identifiers resolve to the existing inventory and, through it, original case or reference context. The supplementary vocabulary is a pool of candidates, including roles, properties, events and activities; it is not a list of approved conceptual classes. Reference-only evidence is identified as such in the inventory. Related labels are not asserted equivalent solely because they appear together.

### 4.1 Project inception

**Existing anchors (E/R):** Project (INV-121), business driver (INV-023), problem (INV-114), objective/goal (INV-076, INV-077, INV-105; T01), vision (INV-194), scope (INV-154, INV-155), alternative (INV-002), decision and rationale (INV-048, INV-130), assumption and constraint (INV-017, INV-036), product (INV-160, reference only), customer and sponsor (INV-046, INV-164).

**Supplementary candidates (D/S):**

| Term | Working meaning |
|---|---|
| Organisation | An entity within whose context an undertaking may exist. |
| Opportunity | A situation offering potential benefit. |
| Stakeholder | A party with an interest in or affected by an undertaking. |
| Need | A necessary or desired capability, condition or outcome; not automatically a stated requirement. |
| Benefit | A favourable consequence expected or realised through an outcome. |
| Initiative | An undertaking addressing a need, problem or opportunity; compare broader programme context (INV-119). |
| Success criterion | A condition against which achievement of an intended outcome is judged. |

A need may motivate an objective, alternatives may be considered and a choice may establish a project. This is a possible relationship chain, not a universal sequence. Objectives may concern a business, project or product; context does not establish three unrelated fundamental types. A vision, a desired outcome, an actual outcome and its benefit have distinct meanings.

A business case can record several underlying concepts, while the business case itself may be an authoritative record. A solo engineer may make the same kinds of decisions without a formal investment process.

### 4.2 Project planning and commercial management

**Existing anchors (E/R):** Contract/agreement (INV-040, INV-056; T02), obligation (INV-041), statement of work (INV-166), variation (INV-191), warranty (INV-195), acceptance (INV-001), payment and payment milestone (INV-107, INV-108), delivery plan/activity (INV-051, INV-050), deliverable (INV-049), work item (INV-196), assignment (INV-016), milestone (INV-098), effort estimate (INV-061), cost (INV-043), dependency (INV-053, INV-169), risk and mitigation (INV-123, INV-149, INV-150, INV-099; T06), status/report (INV-167, INV-168).

**Supplementary candidates (D/S):**

| Terms | Working distinctions |
|---|---|
| Plan, schedule | Intended approach versus temporal arrangement of planned work or events. |
| Deadline, completion date | Latest expected time versus planned or observed completion, depending on context. |
| Resource, capability, availability | Available means of work, ability to perform work, and accessibility of those means. |
| Budget, cost, effort, estimate, allocation | Financial provision, expenditure, work expended/required, approximation and assignment of resources. |
| Contracting party, acceptance criterion | Party to an agreement and condition used to evaluate acceptability. |
| Action | Activity undertaken or agreed in response to a matter. |

A contract may give rise to obligations and requirements; deliverables may be evaluated against acceptance conditions. Payment and acceptance need not be equivalent. A milestone can denote a planned or actual point in progression. Work, output, outcome and acceptance are different. A risk is uncertain; an issue is a matter requiring attention; materialisation of a risk may produce an issue.

Independent projects may not have contracts, formal budget control or separate authorities. Neither recognising a commercial concept nor observing an arrangement establishes universal applicability.

### 4.3 Requirements engineering

**Existing anchors (E/R):** Requirement (INV-138), functional/non-functional/domain-level (INV-073, INV-102, INV-060; T03), requirement specification (INV-140), requirement source (INV-139, reference only), user need (INV-187), business process and rule (INV-024, INV-025), use case and journey (INV-182, INV-186), rationale (INV-130), priority (INV-113; T09), constraint (INV-036), applicability condition (INV-004), baseline (INV-021, reference only), revision (INV-148).

**Reference contribution (V):** Volere distinguishes investigation of the business work from the part selected for product automation. It treats fit criteria as a means of assessing requirements, emphasises evaluating requirements before implementation and recognises that documentation formality depends on context. These are established method concepts, not evidence that the nine cases all use Volere.

**Supplementary candidates (D/V/S):**

| Terms | Working distinctions |
|---|---|
| Business event, scenario | Significant occurrence and contextual sequence of events/interactions. |
| Domain concept, system boundary | Meaningful thing in the problem domain and separation of system from environment. |
| Work scope, product scope | Business area under study versus portion addressed by the product (V); not the same as project scope. |
| Fit criterion | Assessable condition for determining whether a requirement is met (V). |
| Quality requirement | Requirement concerning a quality characteristic; compare existing non-functional label without asserting complete equivalence. |
| Requiredness, priority | Mandatory/optional condition versus relative precedence or importance. |
| Conflict | Incompatibility between statements, requirements or other information. |
| Requirement baseline | Established reference state of requirements, distinct from latest revision. |

Requirements can derive from needs, objectives, obligations, business rules, investigations or other requirements. A requirement can simultaneously have a functional nature, security subject, contractual source and mandatory status. These dimensions should not be collapsed. Needs, requirements, satisfaction criteria and supporting evidence are distinguishable.

Existing practices may record requirements in prose, specifications, proposals, work trackers or code-adjacent structured items. Sources may be implicit; revisions and rationale may be missing. This is not evidence of a universal formal requirements process.

### 4.4 Software architecture

**Existing anchors (E/R):** Architecture (INV-008, reference only), design/technical design (INV-054, INV-171; T10), design element/interface (INV-055, INV-086, reference only), interface specification (INV-087), alternative (INV-002), decision (INV-048), impact (INV-083), evaluation criterion/score (INV-064, INV-065; T04), dependency (INV-053, INV-169), risk (INV-149).

**Supplementary candidates (D/S):**

| Terms | Working distinctions |
|---|---|
| Architectural driver, stakeholder concern, ASR | Influential factor, stakeholder interest and requirement significantly influencing architectural choices. |
| Quality attribute, quality attribute scenario | Characteristic of interest and contextual description of stimulus, response and measure. |
| Trade-off, evaluation | Compromise between concerns and assessment against criteria. |
| Tactic, architectural pattern | Approach influencing a quality response and recurring structural solution approach. |
| Architectural description, view, viewpoint, model | Representation of architecture; concern-specific representation; conventions for interpreting such views; selected structural/property model. |
| Architectural element, connector, component | Constituents and interaction mechanisms within a given decomposition. |
| Architectural principle, decision, risk, technical debt | Contextual guiding proposition, determination, uncertainty and technical condition that may impose future effort. |

A decision is different from a record documenting it (e.g. an ADR). An architecture is different from its diagrams or description; intended and realised structures may diverge. Architecture can reveal additional requirements and constraints. The same generic concept (decision, risk, requirement, constraint) may occur in architecture without establishing an independent conceptual type. Different views may represent different aspects of one system.

### 4.5 Software design

**Existing anchors (E/R):** Design (INV-054, INV-171), design element (INV-055, reference only), interface and interface specification (INV-086, INV-087), pre-/post-condition (INV-112; T18), transition (INV-181), prototype (INV-128), research activity/finding (INV-141, INV-142), result and method (INV-144, INV-097, reference only).

**Supplementary candidates (D/S):**

| Terms | Working distinctions |
|---|---|
| Responsibility, collaboration | What an element knows/does or is accountable for, and coordinated interactions. |
| Data model, schema | Representation of data and specification of data structure/constraints. |
| Algorithm, operation, interaction | Computational approach, defined action or behaviour, and exchange between participants. |
| State, transition, event | Condition at a time, change of state, and significant occurrence. |
| Design pattern | Recurring approach to a design problem. |
| Experiment, hypothesis, observation, conclusion | Investigative activity, tentative proposition, recorded observation and interpreted finding. |

Conceptual domain models, software design models, logical/physical data models, state models, interaction models and process models describe different things. A conceptual requirement is not a software class or a storage schema. A design allocates responsibilities and may describe multiple collaborating elements. Interface contracts specify interaction expectations; they are not commercial contracts. Design experiments may yield useful conclusions even when their prototype is rejected.

### 4.6 Software implementation

**Existing anchors (E/R):** Code (INV-029, reference only), code/documentation change (INV-030, INV-059), commit (INV-031), pull request (INV-028; T07), work item (INV-196), issue and tracking issue (INV-088, INV-180), enhancement (INV-063), implementation history (INV-085), revision (INV-148), identifier and fingerprint (INV-082, INV-039), configuration item (INV-035, reference only), generated artefact (INV-075).

**Supplementary candidates (D/S):**

| Terms | Working distinctions |
|---|---|
| Repository, source file, library | Artefact/history location, file containing source, reusable functionality. |
| Module, package, component, dependency | Units of decomposition, grouping or distribution and relationships of reliance; meanings are context-dependent. |
| Build process, build execution, build artefact | Transformation method/activity, its occurrence, and produced output. |
| Change set, branch, tag, merge, revert | Group of changes, line of development, named reference, integration and reversal activity/change. |
| Feature, defect, code review, review finding | Capability, deficiency, examination of code and recorded observation. |
| Implementation evidence | Information supporting a conclusion about realised behaviour or structure. |

Changes can span commits and commits can contain multiple engineering changes. A file, artefact identity, content fingerprint, commit and product version are not identical. Repository and product/project boundaries can differ. A commit referencing a requirement does not demonstrate correct implementation. A relationship can be declared, inferred or independently confirmed, and evidence may be incomplete.

### 4.7 Verification and validation

**Existing anchors (E/R):** Assessment, criterion, score and outcome (INV-009–INV-013, INV-064, INV-065; T04), test artefact/definition/plan/scenario/result (INV-173–INV-179; T13), validation evidence/method (INV-189, INV-190), verification/validation activities (INV-192, INV-188, reference only), non-conformance (INV-101, reference only), review (INV-146), demonstration (INV-052), acceptance (INV-001).

**Supplementary candidates (D/S):**

| Terms | Working distinctions |
|---|---|
| Inspection, analysis, evaluation, assurance | Examination, investigation, judgement against criteria and establishment of justified confidence. |
| Test case, fixture, test data, test environment | Defined evaluative conditions, supporting resources, inputs and execution context. |
| Expected result, actual result, verdict | Anticipated outcome, observed outcome and judgement from comparison. |
| Coverage | Extent of addressed or exercised items under a specified measure (requirements, code, scenario, execution or traceability). |
| Defect, failure, finding | Deficiency, adverse occurrence and observation/conclusion. |
| Acceptance criterion, waiver | Condition of acceptability and authorised departure from an otherwise applicable condition. |

One test definition may have multiple executions, producing different results at different times, against different configurations and revisions. Failure is not necessarily proof of a software defect; evidence may point to the test, environment or expectation. Traceability and coverage are not independent proof of satisfaction. Verification, validation and acceptance are distinct, and non-executable artefacts can be evaluated. Evidence has a scope, and historical evidence may no longer establish current satisfaction.

### 4.8 Release and deployment

**Existing anchors (E/R):** Release/version (INV-135, INV-193; T08), release announcement/note (INV-136, INV-137), distribution artefact (INV-057), launch (INV-090), milestone (INV-098), progression/graduation conditions (INV-120, INV-079), maturity stage (INV-096), production readiness review (INV-118).

**Supplementary candidates (D/S):**

| Terms | Working distinctions |
|---|---|
| Release candidate, plan, criterion, approval | Candidate version, intended approach, readiness condition and authorisation. |
| Changelog, known issue, compatibility | Change history, identified issue in context and ability to work together under conditions. |
| Deployment, execution, result, strategy, plan | Introduction into an environment, its occurrence/outcome, approach and intended arrangement. |
| Environment, infrastructure, deployment configuration | Execution context, supporting resources and information governing introduction. |
| Migration, rollback, operational readiness | Movement/transformation, restoration attempt and preparedness for use. |
| Manifest, SBOM, release package | Identified contents/configuration, component inventory and grouped release artefacts. |
| Installation guide, runbook, support documentation | Instructions for installation, operational activities and supporting use/maintenance. |

Builds, releases, deployments and availability are distinct. A product release may have multiple deployment attempts; a distribution consumer may perform deployment independently. Planned content may differ from released content. Software version is only one aspect of operational state. Releases can be incremental and projects may not perform deployment or operate the product themselves.

### 4.9 Operations and maintenance

**Existing anchors (E/R):** Service and service component (INV-156, INV-157), performance measure (INV-109), problem (INV-114), problem report/corrective action (INV-115, INV-042, reference only), obsolescence (INV-106), issue/risk (INV-088, INV-149), retrospective (INV-145), exit plan (INV-069).

**Supplementary candidates (D/S):** This area has limited direct coverage in the extracted project concepts. The additional vocabulary below provides general-domain breadth; it does not imply that operational records were examined for all nine cases.

| Terms | Working distinctions |
|---|---|
| Service consumer, operational environment/dependency | Party consuming a capability, execution context and reliance supporting operation. |
| Operational event, state, procedure, constraint | Significant occurrence, condition at a time, operating instructions and limitation. |
| Availability, capacity | Accessibility/usability under conditions and supported demand/workload. |
| Metric, measurement, threshold | Defined measure, observed value and evaluation boundary. |
| SLI, SLO, SLA | Service performance indicator, target over a defined period and agreement establishing commitments. |
| Alert, incident, problem, impact, recovery | Notification, adverse occurrence, cause or issue under investigation, consequences and restoration. |
| Post-incident review, support request | Evaluation of an incident and request for assistance. |
| Maintenance activity, vulnerability, patch | Work preserving/improving software, exploitable weakness and corrective/modifying change. |
| Refactoring, upgrade, workaround | Structural change without intended behavioural change, introduction of newer/different version and bypass/reduction of problem effects. |
| Deprecation, end of support, retirement | Discouragement of continued use, cessation of support and withdrawal from use. |

Operational observations can generate requirements, findings, design changes and new initiatives. Restoration is not necessarily resolution of an underlying cause. Raw logs, metrics and traces differ from investigated conclusions. A product may outlive the originating project, and responsibility may change between parties.

### 4.10 Governance and assurance

**Existing anchors (E/R):** Authority/role/procedure (INV-019, INV-152, INV-116, reference only), standard (INV-165), decision/approval/approval record/governance decision (INV-048, INV-006, INV-007, INV-078; T05), applicability (INV-003, reference only), tailoring decision (INV-170, reference only), baseline/configuration/history (INV-021, INV-034, INV-081, reference only), evidence tracking record (INV-067), relationship/link/link role (INV-134, INV-092, INV-093), policy proposal (INV-111).

**Supplementary candidates (D/S):**

| Terms | Working distinctions |
|---|---|
| Governance, management, assurance | Direction/oversight, coordination of work, and establishment of justified confidence. |
| Policy, principle, standard, procedure, guideline | Established rule/position, guiding proposition, criteria/specifications, defined approach and recommended guidance. |
| Accountability, responsibility, delegation, authority | Answerability, obligation to act, assignment of responsibility/authority and entitlement to determine. |
| Exception, governance body | Authorised departure and group exercising governance responsibilities. |
| Regulation, control objective, control, control assessment | Rule from recognised authority, intended control outcome, measure and evaluation of its implementation/effectiveness. |
| Compliance, audit, audit finding | Conformity, systematic evaluation against criteria and resulting observation/conclusion. |
| Assurance claim, argument, case | Proposition, supporting reasoning, structured claims/arguments/evidence. |
| Attestation, certification | Formal statement concerning a condition and formal recognition through an applicable certification arrangement. |
| Configuration management, change control | Identification/control of items and evaluation/authorisation of proposed changes. |
| Provenance, traceability, audit trail | Origin/history/derivation, meaningful associations and recorded activities. |
| Integrity, retention, classification | Condition of information within context, preservation arrangements and categorisation. |

Policy existence, control implementation and effectiveness are distinct. Declared arrangements do not establish actual conformity. Actor, responsibility, authority and approval are distinguishable; one individual can fulfil many responsibilities. Latest, approved, baselined, effective and implemented states may differ. Security and governance can qualify general concepts (risk, requirement, control, decision) without automatically implying separate conceptual types, while genuinely specialised meanings remain open for analysis.

## 5. Cross-area synthesis

### 5.1 Knowledge relationships versus activity progression

A requirement may derive from an objective, need, business rule or obligation; influence a decision and design; be realised through several changes; be evaluated in multiple tests; and relate to releases or operational findings. These are illustrative relationship hypotheses from the combined discussions, not established relationship types, directions, multiplicities or guarantees.

A relationship may be explicitly recorded, inferred, independently confirmed, disputed or unresolved. A declaration of association is not verification of fulfilment. Relationships can persist after the original activity or project concludes. A project can contain incomplete or outdated records, and much of its knowledge may be implicit, distributed or unavailable.

### 5.2 Recurring semantic distinctions

| Distinction | Implication for understanding the current domain |
|---|---|
| Underlying knowledge vs record/representation | A decision, requirement or finding may appear in several documents; a formal document may also have independent authority and history. |
| Intent vs realisation vs evidence | An expectation, an implemented structure, an evaluation occurrence and its outcome are not interchangeable. |
| Identity vs state vs location | Stable engineering identity can differ from file path, content fingerprint, version, baseline or commit. |
| Activity vs occurrence vs output | A test definition, execution and result; a release, deployment and operational state; a work item and its deliverable describe different matters. |
| Planned vs actual vs effective vs recorded time | A deadline, completion date, period of applicability and recording timestamp can differ. |
| Concept vs qualifier vs contextual role | Subject, source, abstraction level, priority, requiredness and actor responsibility can be separate dimensions. |
| Actor vs role vs authority | A named party may fulfil multiple responsibilities or hold particular approval authority. |
| Project vs product vs repository | Undertaking, resulting software and versioned information collection have distinct boundaries. |
| Evidence vs interpretation | Raw observations and explicit references do not automatically substantiate a resulting conclusion. |
| Applicability vs presence vs compliance | A concept may be relevant without a record; a documented rule may not be followed; a project may not be subject to a particular rule. |

### 5.3 Variation in circumstances

| Context | Illustrative implications |
|---|---|
| Independent engineer | One person may be owner, developer, tester, maintainer and user. Contracts, independent review and formal business cases may not exist; decisions may be informal. |
| Open-source community | Ownership/responsibility can be distributed; proposals, issue trackers, reviews and releases may be the primary knowledge records. Deployment may be consumer-managed. |
| Commercial organisation | Commitments, organisational responsibilities, resources and formal approval arrangements may be more prominent; practices still vary. |
| Public-sector or regulated environment | Procurement, contractual obligations, formal assurance and independent review may be applicable. Presence in reference guidance does not establish universal applicability. |

## 6. Coverage gaps and further investigation

The supplementary concepts in Section 4 extend coverage without increasing empirical counts. The table prioritises conceptual gaps in the existing extracted vocabulary, not proof that these concepts were absent from the underlying sources.

| Gap | Existing evidence anchor | Supplementary treatment | Remaining question |
|---|---|---|---|
| G-01 Pre-project motivations and actor boundaries | INV-023, INV-114, INV-121; ROL register | D/S: opportunity, benefit, organisation, stakeholder role distinctions | How do needs, actors, projects and products relate in varied contexts? |
| G-02 Requirements discovery and criteria | INV-024, INV-025, INV-138, INV-139, INV-182 | V/D: work/product scope, business events, fit criteria and requirement evaluation | Which concepts are independently identifiable and which are descriptions? |
| G-03 Architecture and design abstractions | INV-008, INV-054, INV-055, INV-087 | R/D: drivers, architectural representations, design elements, interaction and data models | How do intended structures, representations and realised elements differ? |
| G-04 Repository/change/build detail | INV-028–INV-031, INV-075, INV-085, INV-148 | D: repository, source artefact, build, branch, merge, tag | Which changes, occurrences and states are independently evidenced? |
| G-05 Evaluation execution and contextual evidence | INV-173–INV-179, INV-189, INV-192 | R/D: execution, verdict, environment, coverage, waiver | What evidence supports a claim and in what scope? |
| G-06 Deployment and operational context | INV-057, INV-135–INV-137, INV-156, INV-109 | D: deployment, environment, operational measurements, alerts, incidents, maintenance and retirement | What is a meaningful end-to-end boundary without exhaustive operational administration? |
| G-07 Governance and assurance depth | INV-006, INV-019, INV-065, INV-165, INV-067 | R/D: controls, compliance, authority, assurance claims and arguments | How are obligations, expectations, assessments and authorisations distinguished? |
| G-08 Time, identity, representation and provenance | INV-032, INV-039, INV-082, INV-098, INV-135, INV-148, INV-193; REV-001–004 | S: distinguish temporal meanings, records, identity and content state | Which temporal properties and associations apply to which concepts? |

The inventory's supplemental follow-up queue remains open. No queue item is counted as directly established simply because a related term appears here. Targeted source investigation may be appropriate when an ambiguity affects the subsequent model materially. No additional comprehensive sample is required at this stage.

## 7. Agreed descriptive principles

The principles below consolidate the fifty statements discussed and approved in the walkthrough. They have been rephrased where needed to describe the domain rather than prescribe a software solution. P-09 is a modelling boundary, not a claim of an observed engineering practice.

| ID | Descriptive principle |
|---|---|
| P-01 | Engineering knowledge may precede formal project establishment. |
| P-02 | Projects and products are distinct domain concepts. |
| P-03 | A concept's meaning, its context and its documentary representation are distinguishable. |
| P-04 | Applicability and formality vary between project contexts. |
| P-05 | One actor may fulfil multiple roles and responsibilities. |
| P-06 | Engineering work, its outputs and intended outcomes are distinct. |
| P-07 | Planned and actual information express different semantic and temporal facts. |
| P-08 | Work completion does not necessarily establish achievement, satisfaction or acceptance. |
| P-09 | Conceptual domain representation is distinct from the operational responsibilities of a proposed system. Modelling a concept neither commits the system to performing its activities nor establishes a product requirement. |
| P-10 | Requirements may derive from multiple kinds of sources and give rise to further requirements. |
| P-11 | Needs, requirements, rationale, satisfaction criteria and evidence have distinct meanings. |
| P-12 | Classification dimensions may overlap and are not necessarily mutually exclusive conceptual types. |
| P-13 | Engineering knowledge can retain its identity while its content evolves. |
| P-14 | Engineering structures are distinguishable from their representations. |
| P-15 | Decisions are distinguishable from records documenting them. |
| P-16 | Engineering activities and knowledge can influence one another iteratively. |
| P-17 | Intended and realised structures may differ; both describe aspects of an engineering system. |
| P-18 | Conceptual domain concepts, software design elements and persistence representations are distinguishable. |
| P-19 | Multiple design and implementation elements may collaborate to realise a requirement. |
| P-20 | Identical terminology at different abstraction levels need not have equivalent meaning. |
| P-21 | Exploratory work, observations, findings and subsequent decisions remain meaningful even when an approach is rejected. |
| P-22 | Existence of an implementation artefact does not establish satisfaction of engineering intent. |
| P-23 | Engineering identity differs from file location, content state and version-control identity. |
| P-24 | Engineering changes and version-control operations need not correspond one-to-one. |
| P-25 | Project, product and repository boundaries are distinguishable. |
| P-26 | Declared, inferred and independently confirmed relationships carry different evidential significance. |
| P-27 | Evaluation definitions and individual executions are distinguishable. |
| P-28 | Traceability or coverage alone does not establish requirement satisfaction. |
| P-29 | Observed failures or findings are distinguishable from underlying causes. |
| P-30 | The applicability and significance of evidence depend on its context. |
| P-31 | Satisfaction, acceptance and authorisation of deviations are distinguishable determinations. |
| P-32 | Verification, validation and assurance extend beyond executable tests. |
| P-33 | Builds, releases, deployments and user availability are distinguishable. |
| P-34 | A release may be associated with multiple deployment occurrences and environments. |
| P-35 | Planned and actual release contents may differ. |
| P-36 | Software version and operational configuration describe different aspects of state. |
| P-37 | Delivery, deployment and operation may be undertaken by different parties. |
| P-38 | Operational experience can generate requirements and influence subsequent decisions. |
| P-39 | Requirements, indicators, operational targets and observed measurements are distinguishable. |
| P-40 | Operational events, alerts, incidents and underlying problems have different meanings. |
| P-41 | Service restoration does not necessarily resolve the underlying problem. |
| P-42 | Raw operational evidence is distinguishable from derived interpretations and conclusions. |
| P-43 | Product operational lifetimes may extend beyond originating projects and span multiple undertakings. |
| P-44 | Governance, management and assurance have distinguishable purposes even when undertaken by the same actors. |
| P-45 | Existence of a policy, obligation or control does not establish implementation or effectiveness. |
| P-46 | Subject-specific terminology may represent shared concepts in different engineering contexts. |
| P-47 | Authority, responsibility, authorship, review and approval describe distinguishable forms of participation. |
| P-48 | Latest, approved, baselined, effective and implemented states may differ. |
| P-49 | Provenance, traceability and audit trails are related but distinguishable aspects of knowledge. |
| P-50 | Documented governance arrangements do not establish conformity with those arrangements. |

## 8. Limitations and next step

This is a generalised, good-enough as-is synthesis, not a formal model or comprehensive industry survey. Case research is purposive and artefact-based, not a direct observation of complete project lifecycles. Neither the NASA handbook nor Volere represents universally performed practices. The supplementary concepts are not assigned empirical project counts. General-domain examples and possible relationships are illustrations or hypotheses, not claims that the relationships were evidenced in named projects.

The current domain includes missing identifiers, informal decisions, unrecorded rationale, incomplete traceability, inconsistent terminology and divergence between descriptions and realised systems. These limitations should not be silently replaced with an idealised process.

The previously agreed topics of configurable reporting, semantic retrieval, retrospective GraphKeeper onboarding and user-defined extensions remain later investigation topics; no proposed product features or operational responsibility are established here.

Following review, proceed to **conceptual classification**. Reconcile the inventory and supplementary vocabulary into candidate conceptual meanings, preserving traceability and ambiguity. Investigate whether a candidate is an independently meaningful concept, contextual role, characteristic, state, occurrence, relationship, representation or another kind of information. This is not software class design. Property selection, temporal analysis, association semantics, multiplicities and conceptual UML remain subsequent activities.
