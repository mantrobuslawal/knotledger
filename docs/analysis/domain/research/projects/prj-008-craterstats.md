# PRJ-008 - Craterstats Domain Research

## 1. Purpose

This document records the investigation of engineering knowledge management in the Lunar Pit Patrol Craterstats GUI capstone project. It contributes evidence to KnotLedger's as-is domain research, with particular emphasis on conventional project deliverables, iterative design, requirements, verification and delivery evidence.

## 2. Project Context

| Attribute | Description |
|---|---|
| Project ID | PRJ-008 |
| Project | Craterstats GUI Capstone |
| Primary Sampling Category | Academic software engineering project with external sponsor |
| Developing Organisation | Lunar Pit Patrol, Northern Arizona University |
| Sponsor Context | US Geological Survey astrogeology activities |
| Product Context | Graphical interface to existing Craterstats command-line software |
| Delivery Context | Two-semester capstone project, 2024, with openly published software |
| Investigation Boundary | Published engineering document collection, selected repository issues, and two package releases in December 2024. One later issue is contextual evidence of continued product feedback. |

The project was chosen because its published deliverables cover multiple kinds of engineering knowledge within a relatively bounded project. Although it used an iterative development approach, the project maintained recognisable conventional documents for requirements, design and testing.

The academic context may influence document selection, structure, deadlines and the nature of governance. The project is not assumed representative of commercial or regulated engineering in every respect.

## 3. Evidence Sources

| Source ID | Evidence item | Location / date / version | Coverage |
|---|---|---|---|
| SRC-004 | Craterstats Capstone project site | [Project site](https://sce.nau.edu/capstone/projects/CS/2024/LunarPitPatrol_S24/) | Team roles, product description and deliverable collection. |
| SRC-004 | Technical Feasibility | [PDF](https://sce.nau.edu/capstone/projects/CS/2024/LunarPitPatrol_S24/files/Tech%20Feasibility.pdf), 2024-03-22, 13 pages | Technical challenges, alternative evaluation, selection rationale and proposed feasibility work. |
| SRC-004 | Requirements Documentation | [PDF](https://sce.nau.edu/capstone/projects/CS/2024/LunarPitPatrol_S24/files/Requirements%20Document.pdf), 2024-04-18, v1.1, 13 pages | Problem, vision, requirements hierarchy, risks and planned milestones. |
| SRC-004 | Software Design Document | [PDF](https://sce.nau.edu/capstone/projects/CS/2024/LunarPitPatrol_S24/files/Software%20Design%20Document.pdf), 2024-09-18, v1.0, 15 pages | Reviewed text covering requirements restatement, architecture and implementation planning. |
| SRC-004 | Software Testing Document | [PDF](https://sce.nau.edu/capstone/projects/CS/2024/LunarPitPatrol_S24/files/Software%20Testing%20Plan.pdf), 2024-11-05, v1.0, 15 pages | Unit, integration, usability and proposed acceptance testing. |
| SRC-004 | Final Report | [PDF](https://sce.nau.edu/capstone/projects/CS/2024/LunarPitPatrol_S24/files/Final%20_As-Is_%20Report.pdf), cover dated 2024-11-05, 19 pages | Reported implementation, changes, testing results, timeline and outstanding goals. |
| SRC-004 | Team Communication Strategy | [PDF](https://sce.nau.edu/capstone/projects/CS/2024/LunarPitPatrol_S24/files/Communication%20Strategy%20Memo.pdf), undated, 1 page | Communication responsibilities and team conventions. |
| SRC-004 | User Guide | [PDF](https://sce.nau.edu/capstone/projects/CS/2024/LunarPitPatrol_S24/files/User%20Guide.pdf), undated, 6 pages | Alpha product installation instructions and usage guidance. |
| SRC-004 | Team Reflection Report | [PDF](https://sce.nau.edu/capstone/projects/CS/2024/LunarPitPatrol_S24/files/team_reflection_report.docx.pdf), 2024-12-12, 5 pages | Retrospective accounts of process and issue tracking. |
| SRC-031 | Craterstats GUI package release records | [v1.0.0](https://pypi.org/project/craterstats-gui/1.0.0/); [v1.0.1](https://pypi.org/project/craterstats-gui/1.0.1/) | Independently observable package publication, dates, version and distribution metadata. |
| SRC-032 | CraterStats-Capstone repository | [Repository](https://github.com/LWATLINGTON02/CraterStats-Capstone); issues #27, #30, #33, #35 and #37 | Repository structure and issue metadata / descriptions retrieved through GitHub. |

Access date: 2026-12-13. Document dates are printed dates, not verified publication dates or approval dates. The final report and testing plan bear the same date despite containing different perspectives (planned versus reported activities). The complete revision and approval history of the documents was not available; the final report may reflect later changes despite its cover date.

PDF textual sections were examined; detailed diagram semantics were not independently extracted or validated. Source-level test code, complete issue discussion history and actual package execution were not examined. No user-testing records or independent coverage reports were obtained.

## 4. Engineering Artefacts

### 4.1 Published Artefact Inventory

The project site lists 15 deliverable entries. Availability below refers to documents or records relevant to this investigation, not an independent audit of every link or deliverable.

| Artefact | Availability / coverage | Evidence |
|---|---|---|
| Team inventory | Listed; not examined in detail | SRC-004, project site |
| Technical feasibility report | Examined | SRC-004 |
| Requirements specification | Examined | SRC-004 |
| Communication strategy | Examined | SRC-004 |
| Software design document | Textual sections examined | SRC-004 |
| Design reviews 1, 2 and 3 | Three listed; underlying review outcomes not examined | SRC-004, project site |
| Software testing plan | Examined | SRC-004 |
| Capstone design entry | Listed; not examined separately | SRC-004, project site |
| Capstone poster and video | Listed; not examined | SRC-004, project site |
| User manual | Installation and relevant textual guidance examined | SRC-004 |
| Team reflection | Relevant process sections examined | SRC-004 |
| Final report | Examined | SRC-004 |
| Source code repository | Root inventory and selected issue records examined | SRC-032 |
| Published package release | Two version records examined | SRC-031 |
| Detailed test execution evidence | Not obtained | SRC-004, final report provides summaries |

The project site lists eight substantive documents examined here (feasibility, requirements, design, test plan, communication strategy, user guide, final report and reflection). The site itself is also an evidence source.

### 4.2 Requirement Structure

The April requirements document combines problem context, solution vision, requirements, risks and delivery planning.

| Information category | Content / count in sampled document |
|---|---|
| Domain-level requirements | Four numbered parent entries |
| Functional requirements | Eight top-level bullet entries grouped underneath those four domain requirements (3, 3, 1, 1 respectively) |
| Further functional detail | Nested bullets describing technical or interaction details beneath selected functional entries |
| Performance requirements | Narrative discussions including accuracy, responsiveness and learning effort |
| Environmental requirements | Narrative discussions of dependencies, storage, maintainability, web delivery and file handling |
| Risks | Five potential risk statements described in prose |
| Project milestones | Five future milestones described |

Evidence: SRC-004, Requirements Documentation, printed pp.6–12.

The counts describe visible entries, not atomic requirements. For example, a single domain-level entry combines the ability to open existing plots with saving new plots. Individual subordinate requirement IDs, explicit acceptance criteria for every entry and a formal bidirectional traceability matrix were not identified in the examined document.

### 4.3 Technical Feasibility Assessment

The feasibility document evaluates six technology choices against three scored criteria (usability, maintainability and cross-platform compatibility). Each criterion receives a score out of five, with a combined maximum of fifteen.

| Evaluated option | Reported total / 15 |
|---|---:|
| Unity | 10 |
| Windows Forms | 5 |
| Tkinter | 13 |
| DearPyGUI | 14 |
| ReactJS | 12 |
| ThreeJS | 11 |

Evidence: SRC-004, Technical Feasibility, Table A.

Although DearPyGUI received the highest reported total, Tkinter was chosen for initial desktop development because the team had more time to investigate and become familiar with it. ReactJS was also selected for planned web development.

The highest-scoring alternative was not automatically the selected approach. The written decision rationale includes context beyond the numerical score. Scores are the team's reported evaluations, not independent measurements or modern technology recommendations.

### 4.4 Cross-document Design Evolution

| Decision area | Earlier document / approach | Later account | Evidence |
|---|---|---|---|
| Desktop GUI framework | Tkinter selected in March; DearPyGUI prototype described in April. | Flet selected and described in September; final report explains maintainability and dependency concerns about earlier approaches. | SRC-004, feasibility, requirements, design, final report |
| Integration strategy | Invoking an external CLI process through Python subprocess. | Importing Craterstats III as a Python library for direct access to its functionality. | SRC-004, feasibility and final report |
| User interface layout | Three separate views including plot view. | Plot remains visible across settings views, attributed to testing and sponsor feedback. | SRC-004, requirements, design and final report |
| Web application scope | Conditional aspiration in vision, numbered requirement and planned milestone elsewhere in April document. | Explicitly called a stretch goal in design overview; final report describes an informational website and deferred Jupyter integration. | SRC-004, requirements, design and final report |
| Plot configuration format | Earlier .plt format. | Reported change to .cs following user feedback; related issue #30 exists. | SRC-004, final report; SRC-032, issue #30 |

An informational website is not equivalent to a browser-hosted version of the application. The exact disposition of the April web-application requirement is not established by the available evidence. The user guide and packaging records demonstrate a local installation path, not the absence of every other deployment option.

## 5. Domain Concepts

| Concept | Description within this investigation | Evidence |
|---|---|---|
| Project | Bounded undertaking delivering a software capability. | SRC-004 |
| Sponsor | Party commissioning or supporting the work and providing feedback. | SRC-004 |
| User | Intended consumer of the product. | SRC-004 |
| Problem | Existing situation motivating development. | SRC-004, requirements |
| Vision | Intended future outcome or solution direction. | SRC-004, requirements |
| Objective | Desired project or technical outcome. | SRC-004 |
| Requirement | Needed behaviour, property or condition. | SRC-004 |
| Domain-level requirement | Higher-level requirement grouping functional detail. | SRC-004, requirements |
| Risk | Potential adverse event or consequence. | SRC-004, requirements |
| Mitigation | Proposed action to reduce risk exposure. | SRC-004, requirements |
| Alternative | Candidate technical approach. | SRC-004, feasibility |
| Evaluation criterion | Basis used to compare alternatives. | SRC-004, feasibility |
| Evaluation score | Recorded judgement against a criterion. | SRC-004, feasibility |
| Decision | Selection or revision of an engineering approach. | SRC-004 |
| Prototype | Early implementation used to evaluate design options. | SRC-004 |
| Design | Representation of intended software structure or interaction. | SRC-004, design |
| Milestone | Planned point in delivery progression. | SRC-004, requirements |
| Test plan | Intended approach to software assessment. | SRC-004 |
| Test scenario | Described condition or interaction to assess. | SRC-004, test plan |
| Test result | Reported or recorded outcome of testing. | SRC-004, final report |
| Feedback | Information from evaluation or product usage. | SRC-004; SRC-032 |
| Issue | Persistently recorded problem or proposed improvement. | SRC-032 |
| Release | Identified published product version. | SRC-031 |
| Distribution artefact | Downloadable file representing a release. | SRC-031 |
| User guide | Instructions for installing or using the product. | SRC-004 |
| Retrospective | Account of prior project practices and opportunities for improvement. | SRC-004, reflection |

These are candidate conceptual nouns and information elements for subsequent synthesis, not software classes or an adopted KnotLedger model.

## 6. Actors and Activities

| Actor / role | Activities | Evidence |
|---|---|---|
| Project sponsor | Supply needs, guide development, review prototypes and provide feedback. | SRC-004 |
| Team lead | Coordinate team activity. | SRC-004, project site |
| Customer communicator | Facilitate communication with sponsor and users. | SRC-004, project site |
| Architect | Contribute to design and technical decisions. | SRC-004, project site and design |
| Release manager | Role concerned with delivery and release. | SRC-004, project site |
| Recorder | Role concerned with recording team information. | SRC-004, project site |
| Faculty mentor | Provide guidance and review project progression. | SRC-004 |
| Capstone faculty | Oversee educational project deliverables. | SRC-004 |
| Developer / tester | Implement, prototype, investigate and test the software. | SRC-004 |
| Astrogeologist / external contributor | Evaluate the product and provide feedback. | SRC-004; SRC-032 |

Five student team roles are listed on the project site. The final report cover lists four authors and the reflection lists five team members. Document authorship is not equivalent to the full membership or actual responsibility allocation at every point in the project. No inference is made about why the author lists differ.

| Finding ID | Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-008-FND-001 | The project maintains recognisable document-based deliverables while reporting iterative development rather than a strictly sequential process. | Observed documents; reported method | SRC-004, final report and reflection |
| PRJ-008-FND-002 | Project records identify specialist team roles alongside sponsor and mentoring roles. | Observed | SRC-004, project site |
| PRJ-008-FND-003 | Different documents represent different knowledge perspectives and may have different authors. | Observed | SRC-004, requirements, design, final report, reflection |
| PRJ-008-FND-004 | Communication channels, meeting expectations and response conventions are recorded separately from product requirements. | Observed | SRC-004, communication strategy |
| PRJ-008-FND-005 | External users and subject matter experts are reported to contribute feedback affecting engineering decisions. | Reported; supported by observed issue records | SRC-004, final report; SRC-032 |

## 7. Relationships and Multiplicities

### 7.1 Relationship Findings

| Finding ID | Related concepts | Relationship | Classification | Evidence |
|---|---|---|---|---|
| PRJ-008-FND-006 | Problem and vision | Solution direction is presented as addressing the identified problem. | Observed | SRC-004, requirements |
| PRJ-008-FND-007 | Domain-level requirement and functional requirement | Higher-level requirements group related functional detail. | Observed | SRC-004, requirements |
| PRJ-008-FND-008 | Alternative and evaluation criterion | Technical options assessed against shared criteria. | Observed | SRC-004, feasibility |
| PRJ-008-FND-009 | Evaluation and decision | Selection rationale refers to scores and contextual factors. | Observed | SRC-004, feasibility |
| PRJ-008-FND-010 | Risk and mitigation | Risk descriptions are accompanied by potential mitigating activities. | Observed | SRC-004, requirements |
| PRJ-008-FND-011 | Requirement and milestone | Planned delivery milestones describe work associated with requirement groups. | Observed | SRC-004, requirements |
| PRJ-008-FND-012 | Requirements and design | Design document restates requirements and presents approaches for satisfying them. | Observed textual correspondence | SRC-004, requirements and design |
| PRJ-008-FND-013 | Requirements and test plan | Planned checks address identified behaviours and qualities. | Observed textual correspondence | SRC-004, requirements and test plan |
| PRJ-008-FND-014 | Feedback and decision | Sponsor and user feedback reportedly led to layout and file-handling changes. | Reported | SRC-004, final report; SRC-032, issue #30 |
| PRJ-008-FND-015 | Issue and product | Repository issues record defects, suggestions and environmental problems for the product. | Observed | SRC-032 |
| PRJ-008-FND-016 | Release and distribution artefact | A published release can have several separately identified files. | Observed | SRC-031 |

### 7.2 Observed Counts

| Association or collection | Observed count |
|---|---|
| Project site to deliverable entries | 15 |
| Feasibility evaluation to candidate options | 6 |
| Feasibility evaluation to scored criteria | 3 |
| Requirements document to numbered domain-level requirements | 4 |
| Numbered domain-level requirement to top-level functional bullets | 3, 3, 1 and 1 respectively |
| Requirements document to planned future milestones | 5 |
| Requirements document to stated potential risks | 5 |
| Testing plan to principal testing categories | 3 (unit, integration, usability) |
| Final report to described original sponsor functional requirements | 4 |
| Final report to enumerated non-functional quality concepts | 8 |
| Examined product to published package versions | 2 |
| Release 1.0.0 to currently listed distribution files | 3 (one source archive and two wheels) |
| Release 1.0.1 to listed distribution files | 2 (one source archive and one wheel) |

Sources: SRC-004, SRC-031. Counts are within examined records and do not establish universal multiplicity constraints. The four domain-level requirements and four sponsor functional requirements are not demonstrated to refer to one-to-one identical requirements.

## 8. Knowledge Lifecycle

### 8.1 Artefact and Delivery Timeline

| Date | Event or record | Classification | Evidence |
|---|---|---|---|
| 2024-03-22 | Technical feasibility report dated. | Observed document date | SRC-004 |
| 2024-04-18 | Requirements document v1.1 dated; reports a prototype and future milestones. | Observed document; reported progression | SRC-004 |
| 2024-09-18 | Software design document v1.0 dated. | Observed document date | SRC-004 |
| 2024-11-05 | Testing plan and final report bear this date. | Observed cover dates, not verified final revision dates | SRC-004 |
| 2024-11-07 | File browsing defect recorded in issue #27. | Observed issue record | SRC-032 |
| 2024-11-11 | File format suggestion recorded in issue #30. | Observed issue record | SRC-032 |
| 2024-11-13 | Overplot command representation problem recorded and issue #33 closed. | Observed issue record | SRC-032 |
| 2024-12-06 | Package version 1.0.0 published. | Observed registry information | SRC-031 |
| 2024-12-10 | Package version 1.0.1 published. | Observed registry information | SRC-031 |
| 2024-12-12 | Team reflection dated. | Observed document date | SRC-004 |
| 2025-06-06 | Later environment-related GUI problem recorded in issue #37. | Observed issue record; contextual post-project evidence | SRC-032 |

The project report describes design, prototype and alpha phases. Document dates do not establish that these phases were strictly sequential, or that requirements stopped evolving when the specification was written.

### 8.2 Testing Intent and Reported Results

| Assessment area | Test plan | Final report |
|---|---|---|
| Unit testing | Isolated UI inputs, defaults, input validity and line coverage. | Approximately 95% coverage reported; examples of input behaviour described. |
| Integration testing | Behaviour across UI inputs, processing and visual output. | Initial data-transfer and plotting discrepancies reported; corrective changes and successful automated checks described. |
| Usability testing | External feedback, task observation, recording and sponsor review. | Reports navigation and control issues informing changes. |
| Acceptance testing | Conditional plan for larger group of users. | Reports broader user evaluation and generally positive feedback. |

Evidence: SRC-004, testing plan and final report.

The approximately 95% coverage figure and 100% success for described automated integration checks are team-reported metrics. They do not establish full requirements coverage, a complete test pass rate or formal sponsor acceptance. Raw results, denominators, executed test identifiers and test environment details were not independently verified.

### 8.3 Selected Issue Records

| Issue | Recorded subject | Created | State at access | Closure date |
|---|---|---|---|---|
| [#27](https://github.com/LWATLINGTON02/CraterStats-Capstone/issues/27) | File browsing error on Windows | 2024-11-07 | Closed | 2024-11-11 |
| [#30](https://github.com/LWATLINGTON02/CraterStats-Capstone/issues/30) | Suggested change to saved plot configuration format | 2024-11-11 | Closed | 2024-12-01 |
| [#33](https://github.com/LWATLINGTON02/CraterStats-Capstone/issues/33) | Incomplete command representation for multiple overplots | 2024-11-13 | Closed | 2024-11-13 |
| [#35](https://github.com/LWATLINGTON02/CraterStats-Capstone/issues/35) | Suggested graphical selection of diameter range | 2024-11-14 | Open | — |
| [#37](https://github.com/LWATLINGTON02/CraterStats-Capstone/issues/37) | Later GUI execution issue in an Ubuntu environment | 2025-06-06 | Open | — |

Evidence: SRC-032, retrieved issue descriptions and metadata through GitHub; dates in UTC. The individual issue pages were not accessible through web retrieval, but their records were obtained via the GitHub connector.

Closed issues are not automatically verified defect fixes. Exact resolution reasons, linked commits and test evidence were not assessed. The final report's description of changing the save format corresponds in subject to issue #30, but the issue-to-document relationship is inferred rather than an explicit unique-ID reference in the report.

### 8.4 Lifecycle Findings

| Finding ID | Finding | Classification | Evidence |
|---|---|---|---|
| PRJ-008-FND-017 | Technical evaluation precedes the dated requirements specification, while requirements work also reports prototype progress. | Observed dates and reported progression | SRC-004 |
| PRJ-008-FND-018 | GUI technology choices changed across the feasibility, prototype and later design records. | Observed documented progression | SRC-004 |
| PRJ-008-FND-019 | Design information was revised in response to sponsor feedback and testing. | Reported | SRC-004, final report |
| PRJ-008-FND-020 | The team used issue records to manage external testing feedback and defects. | Reported and supported by actual issue records | SRC-004, reflection; SRC-032 |
| PRJ-008-FND-021 | The final report describes prioritising issue remediation and release over additional stretch goals. | Reported | SRC-004, final report |
| PRJ-008-FND-022 | Software package publication provides evidence of delivery distinct from the final project report. | Observed | SRC-031 |
| PRJ-008-FND-023 | Feedback continued to be recorded after the capstone period. | Observed | SRC-032, issue #37 |
| PRJ-008-FND-024 | The final report and test plan describe similar testing activities from different temporal perspectives, despite identical cover dates. | Observed | SRC-004 |

## 9. Domain Rules and Constraints

| Finding ID | Rule or convention | Classification | Evidence |
|---|---|---|---|
| PRJ-008-FND-025 | Development is constrained by semester deadlines and allocated capstone resources. | Prescribed / reported | SRC-004, requirements and final report |
| PRJ-008-FND-026 | Sponsor maintainability expectations influence technical selection. | Documented requirement and reported rationale | SRC-004, requirements and final report |
| PRJ-008-FND-027 | The team specifies meeting, communication and absence notification conventions. | Prescribed | SRC-004, communication strategy |
| PRJ-008-FND-028 | The testing plan proposes repeatable isolated checks, integration assessment and user evaluation. | Prescribed | SRC-004, testing plan |
| PRJ-008-FND-029 | Versioned product distributions are published with filenames, dates and checksums. | Observed | SRC-031 |

The communication conventions and delivery deadlines are project-specific, not general requirements for all software projects. No contractual acceptance process comparable to the earlier commercial cases was obtained.

## 10. Knowledge Management Challenges

| Finding ID | Challenge or implication | Classification | Evidence |
|---|---|---|---|
| PRJ-008-FND-030 | Requirements are allocated to parent groups and repeated in later documents, but the examined documents do not supply a complete explicit identifier-based trace across design and verification. | Observed limitation; inferred implication | SRC-004 |
| PRJ-008-FND-031 | The earlier requirements and later final report both use four high-level entries but categorise and describe them differently. Equal counts do not establish identical knowledge. | Observed difference | SRC-004, requirements and final report |
| PRJ-008-FND-032 | A web application appears conditional, mandatory and a stretch goal in different passages; the available documents do not conclusively establish a controlled de-scoping decision. | Observed difference; inferred implication | SRC-004 |
| PRJ-008-FND-033 | Cover dates alone cannot reliably reconstruct document revision, approval and event chronology. | Inferred | SRC-004; SRC-032 |
| PRJ-008-FND-034 | Evaluation score and ultimate decision have distinct meanings; context outside the scoring table may determine selection. | Inferred from observed decision rationale | SRC-004, feasibility |
| PRJ-008-FND-035 | Reported coverage, individual automated check success, user satisfaction, issue closure and formal requirement acceptance are distinct forms of evidence. | Inferred | SRC-004; SRC-032 |
| PRJ-008-FND-036 | A package version can have multiple distribution files, including a later upload under the same version number; release identity and distribution-file identity need not be identical. | Observed and inferred | SRC-031, v1.0.0 |
| PRJ-008-FND-037 | Documenting future work alongside claimed core completion supports visibility of outstanding scope, but does not independently establish every requirement disposition. | Inferred | SRC-004, final report |

These analytical observations do not establish that the team failed to manage its project appropriately. They identify the limitations of the examined evidence and differences in the way engineering knowledge can be represented.

## 11. Research Objective Coverage

| Objective | Coverage | Commentary |
|---|---|---|
| ROBJ-001 | Supported | Conventional project documents, issue records, retrospective and published release artefacts identified. |
| ROBJ-002 | Supported | Sponsor, team, mentor, users and specialist responsibilities identified. |
| ROBJ-003 | Supported | Feasibility, iterative development, testing and delivery progression investigated using documents and external records. |
| ROBJ-004 | Supported | Requirements hierarchy, evaluation, milestones and delivery relationships evidenced; observed counts recorded. |
| ROBJ-005 | Partially supported | Design changes and issue/release events identified; authoritative revision and approval histories unavailable. |
| ROBJ-006 | Supported | Communication conventions, testing intentions and project constraints identified. |
| ROBJ-007 | Pending comparative analysis | Cross-project synthesis remains outstanding. |
| ROBJ-008 | Supported within sample | Potential issues concerning requirement identity, scope evolution, traceability and status interpretation identified. |

Coverage describes the contribution of this investigation, not achievement of the overall research objectives.

## 12. Findings and Outstanding Questions

### 12.1 Summary

Craterstats provides a bounded example of a team maintaining conventional requirements, design and test documents while delivering iteratively. The project demonstrates hierarchical grouping of requirements, evaluation of technical alternatives, changes to decisions as evidence emerges, external feedback, issue management and published software releases.

Several documents communicate overlapping knowledge with differing purposes and levels of detail. Close comparison is necessary to understand what changed, whether a requirement was considered essential or optional and how delivery relates to planned outcomes.

The package registry confirms two published versions, and actual issue records support the team's account of collecting and tracking user feedback. These records do not prove that all requirements were implemented, all tests passed or sponsor acceptance occurred.

### 12.2 Outstanding Questions

- How were the four April domain requirements reconciled with the four functional requirements reported at closure?
- Was a decision to defer browser-hosted application delivery formally agreed, and what was its scope?
- Were revised requirements or design documents maintained beyond the published versions?
- Which test cases and execution results demonstrate each requirement?
- How were repository issue resolutions associated with code changes and subsequent release versions?
- Which acceptance criteria did the sponsor use, and was formal acceptance recorded?
- How were the earlier feasibility ratings and later technology choices linked in a decision history?
- Which project records would be sufficient to reconstruct a particular delivery baseline?

These questions remain open for comparative analysis. No KnotLedger architecture, storage format, domain model or implementation decision is established.
