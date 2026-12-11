
# Project Risk Register

## 1. Purpose

This document identifies, assesses and records risks that could adversely affect the achievement of KnotLedger's project objectives.

It establishes a consistent approach to risk assessment, prioritisation, treatment and ongoing monitoring throughout the project lifecycle.

## 2. Risk Assessment Method

Risks are assessed based on the likelihood of materialisation and the potential impact on project objectives.

### 2.1 Likelihood

| Rating | Score | Definition |
|---|---|---|
| Low | 1 | Unlikely to materialise under anticipated conditions. |
| Medium | 2 | A realistic possibility of materialising. |
| High | 3 | Likely to materialise under anticipated conditions. |

### 2.2 Impact

| Rating | Score | Definition |
|---|---|---|
| Low | 1 | Limited disruption with little effect on project objectives. |
| Medium | 2 | Material disruption, rework or impairment of some project objectives. |
| High | 3 | Severe disruption or inability to achieve significant project objectives. |

### 2.3 Risk Scoring

Risk scores are calculated as follows:

Risk Score = Likelihood Score × Impact Score

| Likelihood / Impact | Low (1) | Medium (2) | High (3) |
|---|---|---|---|
| High (3) | 3 | 6 | 9 |
| Medium (2) | 2 | 4 | 6 |
| Low (1) | 1 | 2 | 3 |

| Score | Priority | Response Expectations |
|---|---|---|
| 1–2 | Low | Monitor and address where proportionate. |
| 3–4 | Medium | Establish an appropriate response and monitor regularly. |
| 6–9 | High | Prioritise assessment and treatment, with particular attention to potential effects on project objectives. |

Risk scores provide a qualitative prioritisation mechanism and do not represent precise quantitative measures of risk exposure.

Engineering judgement shall also be applied when determining appropriate risk responses, particularly where potential consequences are severe.

Initial risk assessments represent estimated exposure before the proposed responses have been implemented. Assessments will be updated as evidence becomes available and treatments are implemented.

## 3. Risk Register

| ID | Category | Risk Statement | Affected Objectives | Likelihood | Impact | Score | Response | Owner | Status |
|---|---|---|---|---|---|---|---|---|---|
| RSK-001 | Technical | Due to the complexity and interconnected nature of engineering knowledge, artefacts or their relationships may become inconsistent, inaccurate or corrupted, resulting in unreliable engineering information and loss of confidence in KnotLedger. | OBJ-002, OBJ-003, OBJ-004, OBJ-005 | Medium | High | 6 | Mitigate — establish clear integrity requirements, evaluate knowledge representation approaches and employ appropriate validation and verification techniques. Investigate safeguards to ensure that project-specific configurations and user-defined extensions conform to foundational structural, semantic and integrity rules. | Developers and Maintainers (STK-003) | Open |
| RSK-002 | Strategic | Due to variations in engineering practices and knowledge management needs across software projects, KnotLedger may prove insufficiently adaptable, limiting its applicability and cross-project reusability. | OBJ-001, OBJ-003, OBJ-004, OBJ-005 | Medium | High | 6 | Mitigate — evaluate representative engineering projects, identify common knowledge management needs, distinguish shared requirements from project-specific requirements, and investigate configurable object type adoption, terminology and controlled extensibility of the engineering knowledge model. Consider enabling users to define bespoke object types, specialise existing object types and introduce additional semantic relationships, subject to KnotLedger's foundational structural, semantic and integrity rules. | Project Owner / Sponsor (STK-001) | Open |
| RSK-003 | Delivery | Due to the breadth of engineering activities associated with software development, KnotLedger's scope may expand beyond engineering knowledge management, resulting in unnecessary complexity, increased development effort and delayed delivery. | OBJ-001, OBJ-002, OBJ-003, OBJ-004, OBJ-005 | Medium | High | 6 | Mitigate — maintain explicit scope boundaries, assess proposed changes against approved objectives and defer capabilities outside the agreed scope. | Project Owner / Sponsor (STK-001) | Open |
| RSK-004 | Operational | Due to the effort required to establish, configure and use a structured knowledge management solution, KnotLedger may fail to deliver sufficient efficiency improvements over existing manual workflows, reducing its practical value and adoption potential. | OBJ-001 | Medium | High | 6 | Mitigate — establish representative manual workflow baselines, progressively evaluate usability and efficiency, and assess achieved improvements against the approved success criteria. | Project Owner / Sponsor (STK-001) | Open |
| RSK-005 | Delivery | Due to competing demands on available project resources, insufficient time or resources may become available to complete planned engineering activities, resulting in delays or incomplete delivery of project capabilities. | OBJ-001, OBJ-002, OBJ-003, OBJ-004, OBJ-005 | Medium | High | 6 | Mitigate — prioritise essential capabilities, plan incremental delivery and regularly reassess project commitments against available resources. | Project Owner / Sponsor (STK-001) | Open |
| RSK-006 | Operational | Due to dependence on users capturing and maintaining sufficient engineering information, knowledge repositories may contain incomplete or outdated information, limiting the effectiveness of knowledge management, traceability and reporting. | OBJ-001, OBJ-002, OBJ-005 | Medium | Medium | 4 | Mitigate — establish appropriate knowledge capture guidance and mechanisms for identifying missing, inconsistent or outdated information where feasible. | Developers and Maintainers (STK-003) | Open |
| RSK-007 | Technical | Due to differences in how external systems represent and interpret engineering information, KnotLedger-managed knowledge may be difficult to consume or integrate with other software, limiting interoperability and knowledge reuse. | OBJ-003, OBJ-004 | Medium | Medium | 4 | Mitigate — establish interoperability requirements and evaluate knowledge extraction and consumption using representative independent systems. Investigate approaches that preserve shared semantic meaning whilst enabling external systems to discover and interpret project-specific object types, terminology and semantic relationships. | Developers and Maintainers (STK-003) | Open |
| RSK-008 | Technical | Due to incomplete, inconsistent or incorrectly interpreted engineering knowledge, generated project status information may inaccurately represent project progress, potentially leading to incorrect engineering or project management decisions. | OBJ-002 | Medium | Medium | 4 | Mitigate — establish clear status semantics, validate generated information against its sources and communicate known limitations where appropriate. | Developers and Maintainers (STK-003) | Open |
| RSK-009 | Security | Due to the aggregation, extraction and repurposing of potentially sensitive engineering information, knowledge may be inadvertently disclosed to unauthorised parties, resulting in exposure of confidential project information. | OBJ-003, OBJ-004 | Low | High | 3 | Mitigate — identify confidentiality requirements, evaluate information disclosure scenarios and establish appropriate safeguards and guidance for knowledge extraction and publication. | Developers and Maintainers (STK-003) | Open |

## 4. Risk Management

The risk register will be maintained throughout the project lifecycle.

New risks will be identified through requirements engineering, technical investigations, architectural evaluation, software design, implementation, verification and stakeholder feedback.

Existing risks will be reviewed at significant engineering milestones and whenever relevant changes occur to project objectives, scope, assumptions, constraints or engineering decisions.

Risk assessments and responses will be updated as additional evidence becomes available or project circumstances change.

### 4.1 Risk Response Strategies

The following risk response strategies may be adopted:

- Avoid — change the approach to eliminate exposure to the risk.
- Mitigate — reduce the likelihood or potential impact of the risk.
- Transfer — allocate some or all of the risk exposure to another party.
- Accept — acknowledge and tolerate the risk where further treatment is not considered proportionate.

Significant risk acceptance decisions shall include documented rationale.

### 4.2 Risk Ownership

Each risk shall have an identified owner accountable for monitoring the risk, coordinating its treatment and ensuring its assessment remains current.

### 4.3 Risk Status

| Status | Definition |
|---|---|
| Open | The risk remains applicable and requires ongoing monitoring. |
| Materialised | The uncertain event has occurred and requires management as an issue. |
| Closed | The risk is no longer applicable or relevant, with the reason for closure documented. |

A risk may remain open after mitigation or acceptance where residual exposure remains.

### 4.4 Risk Review

Risk reviews shall consider:

- Changes in likelihood or impact.
- Effectiveness of implemented risk treatments.
- Outstanding treatment activities.
- Changes to affected project objectives.
- New or emerging risks.
- Materialised risks requiring issue management.
- Risks that are no longer applicable.

Significant risk-related decisions, assessments and supporting evidence shall be documented.
