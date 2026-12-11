
# Project Roadmap

## 1. Purpose

This document establishes the intended delivery direction, significant milestones and progression of the KnotLedger project towards the achievement of its approved objectives.

The roadmap provides a basis for planning, monitoring and evaluating project progress whilst allowing for refinement as engineering knowledge develops.

## 2. Delivery Approach

KnotLedger will adopt an incremental, risk-driven and objective-oriented delivery approach.

The following principles will guide project execution:

- Incremental delivery — deliver meaningful and increasingly useful product capabilities through successive increments.
- Risk-driven engineering — investigate and address significant uncertainties before committing substantial resources.
- Objective-driven delivery — ensure engineering activities and product capabilities contribute towards approved project objectives.
- Evidence-based progression — assess milestone achievement against defined completion criteria and supporting evidence.
- Progressive elaboration — refine requirements, architecture, design and delivery plans as engineering understanding develops.
- Continuous verification and evaluation — assess correctness, suitability and objective achievement throughout development.
- Proportionate engineering — perform engineering activities to a level of detail appropriate to their significance, complexity and associated risks.

### 2.1 Previous Engineering Work

Previous KnotLedger investigations, experimental implementations, models and engineering decisions will be reviewed against the approved project objectives, scope and emerging requirements.

Existing findings and decisions may be retained, refined, deferred or discarded according to their continued applicability.

Particular attention will be given to identifying assumptions and requirements originating from specific engineering projects that may unnecessarily restrict KnotLedger's general applicability.

Cross-project reusability shall not be assumed to require simultaneous management of multiple projects or programme structures.

### 2.2 Domain Modelling

Domain modelling will receive explicit attention throughout requirements engineering, technical investigation, architecture and design.

The domain modelling activities will investigate:

- Engineering knowledge concepts and their definitions.
- Object categories, classifications and conceptual hierarchies.
- Object types and specialisations.
- Object identity, attributes, responsibilities and behaviour.
- Object lifecycles and state transitions, where applicable.
- Semantic relationships.
- Domain invariants and integrity rules.
- Potential mechanisms and boundaries for controlled semantic extensibility.

Conceptual models will be explored and evaluated through representative experimental implementations where appropriate.

Previous object inventories and classifications will serve as inputs to domain modelling rather than immutable definitions of the domain.

### 2.3 Incremental Product Delivery

Initial implementation will focus on demonstrating a coherent end-to-end engineering knowledge management workflow.

Subsequent increments will progressively establish a usable product and extend its capabilities in accordance with approved requirements, priorities and risk assessments.

The detailed allocation of product capabilities to individual releases will be determined through requirements engineering and subsequent delivery planning.

Foundational architectural concerns will be considered when necessary, even where the associated user-facing capabilities are intended for later delivery.

### 2.4 Objective Assessment

Project objectives will be assessed in accordance with the success assessment approach established in objectives.md.

Where relevant, baseline assessments will establish representative manual engineering workflows for comparison.

Progressive assessment will take place as relevant product capabilities become available, with a formal assessment milestone established to consolidate evidence and evaluate the extent of objective achievement.

## 3. Project Roadmap

| ID | Phase | Milestone | Intended Outcome | Completion Criteria | Dependencies | Status |
|---|---|---|---|---|---|---|
| MS-001 | Project Definition | Project definition baseline established | A coherent understanding of the project's purpose, justification, objectives, scope, stakeholders, risks and delivery direction. | Project vision, business case, objectives, scope, stakeholder register, risk register and roadmap reviewed, approved and committed to the project repository. | None | In Progress |
| MS-002 | Requirements Engineering | Initial requirements and domain model baseline established | A sufficiently complete understanding of the problem domain, stakeholder needs, system boundaries and required product capabilities. | Relevant domain concepts, categories, hierarchies, relationships and invariants investigated and documented; initial functional and quality requirements established; requirements traced to relevant objectives and sources; initial requirements and conceptual domain model reviewed and approved. | MS-001 | Planned |
| MS-003 | Technical Investigation | Significant technical uncertainties evaluated | Evidence supporting technical feasibility, validity of significant modelling assumptions and treatment of relevant engineering risks. | Previous investigations and decisions reviewed for continued applicability; project-specific assumptions identified; representative domain concepts explored through experimental implementations where appropriate; significant unresolved technical uncertainties investigated; findings and supporting evidence documented; relevant risks reassessed. | MS-001, MS-002 | Planned |
| MS-004 | Architecture and Design | Initial architectural and design baseline established | A sufficiently defined technical foundation to support implementation of the initial product increment. | Architectural drivers established; significant architectural decisions documented; system structure and responsibilities defined; relevant trade-offs evaluated; validated domain concepts appropriately represented; sufficient design detail established to support initial implementation. | MS-002, MS-003 | Planned |
| MS-005 | Initial Implementation | First working end-to-end increment established | Demonstration that the domain model, architecture and implementation collectively support a coherent engineering knowledge management workflow. | Representative end-to-end workflow implemented; relevant requirements verified; expected behaviour demonstrated; known limitations documented. | MS-004 | Planned |
| MS-006 | Product Delivery | Initial usable release established | KnotLedger provides practical engineering knowledge management capabilities suitable for use within a real software engineering project. | Agreed initial release requirements satisfied; relevant verification and validation completed; usage documentation available; successful application within a representative real engineering project demonstrated; known limitations communicated. | MS-005 | Planned |
| MS-007 | Capability Expansion | Broader capability and interoperability established | Increased applicability across representative engineering projects and improved integration with independent software systems. | Agreed extended capabilities implemented and verified; cross-project applicability demonstrated; relevant interoperability scenarios successfully demonstrated; significant risks associated with expanded capabilities reassessed. | MS-006 | Planned |
| MS-008 | Product Evaluation | Project objectives assessed | An evidence-based understanding of the extent to which KnotLedger delivers its intended engineering benefits. | All approved project objectives assessed against their success criteria; conclusions supported by documented evidence; unmet or partially achieved criteria identified; relevant risks reassessed; findings incorporated into subsequent engineering and delivery decisions. | MS-006, MS-007 | Planned |

### 3.1 Milestone Dependencies

Milestone dependencies establish prerequisite achievements relevant to milestone completion.

They do not impose strictly sequential execution of engineering activities.

Requirements engineering, domain modelling, technical investigation, architecture, design, implementation and verification may overlap and recur throughout the project.

Findings from subsequent engineering activities may result in refinement of previously established models, requirements, decisions and plans.

### 3.2 Milestone Status

| Status | Definition |
|---|---|
| Planned | The milestone has been identified but activities towards its current completion criteria have not commenced. |
| In Progress | Activities contributing towards the milestone are underway. |
| Blocked | Progress towards the milestone is prevented by an unresolved dependency or issue. |
| Complete | All agreed milestone completion criteria have been satisfied. |
| Deferred | The milestone has been intentionally postponed. |

## 4. Roadmap Management

The roadmap will be reviewed and maintained throughout the project lifecycle.

Milestone progress will be assessed against agreed completion criteria, with significant conclusions supported by documented evidence.

The roadmap may be refined in response to:

- Changes to project objectives or scope.
- Requirements discovery and refinement.
- Domain modelling findings.
- Technical investigations and architectural evaluations.
- New or changing project risks.
- Changes in available project resources.
- Verification and validation findings.
- Stakeholder feedback.
- Product usage and objective assessment findings.

Additional milestones may be introduced where necessary to support incremental delivery and achievement of project objectives.

Significant changes to milestone sequencing, dependencies, intended outcomes or completion criteria shall be documented with their supporting rationale.

Completion of the formal objective assessment milestone does not signify the end of KnotLedger's development. Subsequent development will be informed by engineering findings, product usage, stakeholder needs and remaining opportunities for improvement.
