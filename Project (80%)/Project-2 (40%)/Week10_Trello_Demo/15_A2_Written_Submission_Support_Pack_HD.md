# A2 Written Submission Support Pack - HD Alignment

## How To Use This File

This file supplies report-ready content for the broader Assignment 2 written submission requirements highlighted in the transcript. It does not replace the Trello board package. Use it to connect the board and 32-story backlog to problem statement, vision, persona, journey mapping, INVEST, estimation, prioritisation and reflection.

Do not invent citations. Where the text says "cite A1 evidence" or "cite course material", use the actual A1 files, weekly materials or approved sources available to the team.

## Selected Pilot Feature

The selected pilot feature is **digital load self-tracking and rules-based support guidance for first-year students**.

The pilot allows a first-year student to understand the data collection boundary, opt in, record daily digital load, view a simple non-clinical summary, reflect on their workload and receive rules-based guidance to approved Monash support pathways. It does not diagnose, provide therapy, monitor without consent, or expose individual wellbeing dashboards to staff.

## Problem Statement

First-year students can experience difficulty understanding and managing the digital load created by multiple study platforms, online tasks and communication channels. In the current state, students may not have a simple consent-bound way to record their own digital load, reflect on patterns and identify relevant Monash support pathways without the interaction being framed as clinical assessment or staff monitoring. This creates risks of confusion, low trust, poor self-awareness and missed opportunities to connect students with appropriate non-clinical support.

This problem affects first-year students as the primary users. It also affects the pilot team and Product Owner because any digital-load support feature must remain privacy-aware, non-clinical, accessible and aligned with approved support pathways. This statement is based on the MindFlow A1 project scope, A1 risk/governance logic and Week 9 guidance that Assignment 2 should narrow the project to one user-centred feature slice.

## Vision Statement

The vision for this pilot feature is to provide first-year students with a simple, opt-in and non-clinical digital load self-tracking experience that helps them recognise their own study workload patterns and find relevant Monash support pathways through transparent rules-based guidance. The feature should be safe enough for a bounded pilot because it uses consent, privacy controls, plain-language messaging, acceptance criteria and review gates before guidance is treated as release-ready.

Avoid unsupported numeric targets unless the final report can cite a real source. If the team includes metrics, use pilot-safe indicators such as completion of the tracking flow, usefulness rating, number of saved entries and number of guidance categories viewed, all in aggregated or non-identifiable form.

## Target User and Persona

| Persona field | Draft content |
|---|---|
| Persona name | Maya Chen, representative first-year Monash student |
| User group represented | First-year students adapting to university digital study platforms and self-directed workload management |
| Context | Maya uses Moodle, email, online readings, group chats and learning tools across several units. She is still learning how to judge whether her online study load is manageable. |
| Goals | Understand her own digital workload pattern; correct tracking mistakes easily; receive plain-language reflection and relevant support pathways without feeling judged. |
| Pain points | Digital study tasks feel fragmented; raw data is hard to interpret; wellbeing-related tools can feel intrusive if privacy and consent are unclear; clinical-sounding language may reduce trust. |
| Motivation | Maya wants practical, low-pressure guidance that helps her decide whether to adjust study habits or seek student support. |
| Evidence basis | A1 MindFlow target user, stakeholder and risk baseline; Week 9 transcript requirement to base persona on research/data; final report should cite the A1 files and any team research used. |

## Customer Journey Map

| Stage | Student action | Feeling / pain point | Backlog response |
|---|---|---|---|
| Awareness | Student sees the MindFlow pilot and wants to know what it collects. | Uncertain about privacy and whether the tool is clinical. | US01, US17 |
| Consent / onboarding | Student opts in or changes participation preference. | Wants control over data and withdrawal. | US02, US18 |
| Daily tracking | Student records daily digital load. | Wants a short form and clear error recovery. | US03, US04, US19, US20 |
| Summary | Student views a plain-language summary. | Does not want raw tables or risk scores. | US05, US21, US22 |
| Reflection | Student reads or skips reflection prompts. | Wants supportive wording and no penalty for skipping. | US06 |
| Guidance | Student receives rules-based support pathway guidance. | Needs transparency and relevant support without diagnosis. | US07, US08, US23, US24, US25 |
| Safety boundary | Student indicates immediate distress or sees urgent-help information. | Needs human-support signposting without automated therapy. | US10, US26 |
| Accessibility and continued use | Student uses mobile or assistive technology. | Needs low-friction, accessible screens. | US11, US12, US27, US28 |
| Feedback and learning | Student rates usefulness or exits the pilot. | Wants feedback to improve the pilot, not become a wellbeing assessment. | US13, US29 |
| Evaluation | Product Owner reviews pilot evidence. | Needs aggregated evidence without identifying individuals. | US14, US30, US31, US32 |

## Epic, Feature and Story Traceability

| Epic | Feature group | Related user stories |
|---|---|---|
| E1 Consent and Safe Onboarding | Consent explanation and participation control | US01, US02, US17, US18 |
| E2 Digital Load Capture | Daily entry, validation, editing and history | US03, US04, US19, US20 |
| E3 Summary and Reflection | Summary display, category explanation and reflection prompts | US05, US06, US21, US22 |
| E4 Rules-Based Guidance | Rule mapping, support service detail and guidance transparency | US07, US08, US23, US24 |
| E5 Safe Messaging and Boundaries | Non-clinical wording and urgent-help boundary | US09, US10, US25, US26 |
| E6 Accessibility and Usability | Accessible tracking/guidance and low-friction completion | US11, US12, US27, US28 |
| E7 Pilot Feedback and Evaluation | Student usefulness feedback and privacy-safe pilot metrics | US13, US14, US29, US30 |
| E8 Release Readiness and Learning Loop | Acceptance evidence, blocker records and release learning | US15, US16, US31, US32 |

## INVEST Check

| INVEST element | How the backlog satisfies it |
|---|---|
| Independent | Stories are grouped by dependencies, but each card has a distinct outcome and acceptance criteria. Consent/data capture precede summary/guidance because that is a real dependency, not accidental coupling. |
| Negotiable | Should Have and Could Have stories can be reduced or deferred if Sprint 2 overload or review delays occur. |
| Valuable | Most stories deliver direct first-year student value; PO/team stories support safe release, acceptance evidence and continuous learning. |
| Estimable | Every story has Fibonacci story points and a short rationale. |
| Small | No story uses 13 SP; the largest is US07 at 8 SP because rules logic and support catalogue validation are genuinely more complex. |
| Testable | Every story has acceptance criteria with functionality, usability and performance/quality/safety coverage. |

## Prioritisation Rationale

The team uses MoSCoW consistently because the pilot must protect a minimum safe vertical slice. Must Have stories are required for consent, valid tracking, summary, first rules-based guidance, safe wording, urgent help boundary and release evidence. Should Have stories improve the student experience or pilot evaluation but can be reduced if dependencies are delayed. Could Have stories add usability depth but are not required for the minimum pilot demonstration. Won't Have is expressed through explicit exclusions: clinical diagnosis, therapy advice, compulsory monitoring, individual staff wellbeing dashboards and unsupported secondary data use.

## Estimation Rationale

The team uses Planning Poker with Fibonacci story points: 1, 2, 3, 5, 8 and 13. Estimates consider technical complexity, uncertainty, dependencies, stakeholder review, privacy/safety sensitivity, UI complexity and test effort. The assumed capacity is a four-person student team with 16-18 story points per 2-week sprint. Sprint 2 is intentionally 19 SP because US07 is essential to the vertical slice; US06 or US08 are the contingency items if safe wording or service catalogue validation blocks progress.

## Release-Readiness Story Justification

US15 and US16 are retained even though they are not direct student interaction stories. They are not assignment-management tasks. They represent pilot release-readiness capabilities: the Product Owner must see acceptance evidence before stories move to Done, and the Scrum team must record blockers and decisions so that safety, privacy and scope decisions remain traceable. Without these stories, the pilot could appear to move work to Done without quality control, which conflicts with Week 7 quality logic and Week 9 Scrum execution expectations.

## Agile Scrum Lego Practice Reflection Draft

Use and personalise this paragraph in the written reflection:

> The Agile Scrum Lego practice showed that sprint execution depends on visible work, rapid coordination and shared understanding of Done. Our team learned that a board is not only a task list; it is a communication tool for scope, blockers, decisions and acceptance evidence. This influenced our MindFlow board design by adding a Review / AC Check column before Done, recording US06 as Blocked with an owner and due time, and using acceptance criteria checklists to decide whether a card can move. The activity also reinforced that Agile still needs documentation, but the documentation should be lightweight, current and useful for planning the next sprint.

Each team member should add one sentence from their own rehearsal or Lego experience before submission.

## APA / Evidence Guidance

Use only sources the team actually has or verifies. Suitable evidence categories:

| Claim type | Source to use |
|---|---|
| Assignment 2 scope, demo and written backlog requirements | Assignment 2 brief, rubric and tutor clarification transcript notes |
| Agile/Scrum execution, product backlog, sprint backlog, Daily Scrum, estimation | Week 8 and Week 9 lecture/workshop materials; Scrum Guide only if already allowed/used |
| Quality, acceptance criteria and risk control | Week 7 materials and A1 risk/quality baseline |
| MindFlow scope, stakeholders, risks and WBS traceability | A1 Part 1, A1 Part 2, WBS, Gantt and XML task evidence |
| Persona and student need claims | A1 target-user/stakeholder evidence plus any verified student research or Monash source the team actually cites |

Do not cite a source merely because it sounds relevant. Every citation in the final report should support a specific claim.

