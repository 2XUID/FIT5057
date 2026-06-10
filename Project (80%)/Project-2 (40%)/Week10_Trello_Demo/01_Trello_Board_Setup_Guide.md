# Trello Board Setup Guide

## Board Title

MindFlow A2 Scrum Board | Digital Load Self-Tracking and Rules-Based Guidance Pilot

## Board Description

Team 0610 Week 10 Scrum Board for FIT5057 Assignment 2. This board plans one bounded pilot feature for MindFlow: digital load self-tracking and rules-based support guidance for first-year students. It is scoped to a vertical slice only and must remain consistent with the Task 3.3.4 product backlog in the written submission.

Tutor clarification: this board is the **3.1.1 demonstration board** and should contain 16 representative user stories. The written **3.3.4 product backlog** contains 32 user stories in `13_Written_Submission_32Story_Backlog_Addendum.md`. Consistency means US01-US16 remain unchanged as the demonstrated sample inside the larger written backlog.

Week 10 simulation context to include in the live Trello description: **Sprint 2, Day 3 of 10**. Sprint objective: "Deliver a testable student-facing path from a saved digital-load entry to a plain-language summary and first rules-based support guidance, while keeping all messaging non-clinical and consent-bound."

## Workspace

Use workspace: **FIT5057 A2**.

If the workspace is not visible in Trello, create the board in Rui Qin's available academic workspace and record the workspace name in the report consistency audit.

## Trello Lists

Create the lists in this exact left-to-right order:

| Order | List name | Purpose |
|---:|---|---|
| 1 | Product Backlog | Stories not currently selected for the active sprint. |
| 2 | Sprint Backlog / To Do | Stories selected for the active sprint but not started. |
| 3 | In Progress | Stories actively being worked on. |
| 4 | Blocked | Stories stopped by a dependency, approval, missing input or risk issue. |
| 5 | Review / AC Check | Work appears complete but acceptance criteria, language, safety, privacy or peer review is not fully verified. |
| 6 | Done | Stories that meet all acceptance criteria and Definition of Done. |

Do not create lists for assignment administration such as "Slides" or "Report Draft". The board is for pilot feature delivery only.

## Label Taxonomy

### Epic Labels

| Label | Suggested colour | Use |
|---|---|---|
| Epic E1 Consent and Safe Onboarding | purple | US01-US02 |
| Epic E2 Digital Load Capture | blue | US03-US04 |
| Epic E3 Summary and Reflection | green | US05-US06 |
| Epic E4 Rules-Based Guidance | orange | US07-US08 |
| Epic E5 Safe Messaging and Boundaries | red | US09-US10 |
| Epic E6 Accessibility and Usability | sky | US11-US12 |
| Epic E7 Pilot Feedback and Evaluation | lime | US13-US14 |
| Epic E8 Release Readiness and Learning Loop | black | US15-US16 |

### Priority Labels

| Label | Suggested colour | Meaning |
|---|---|---|
| Must Have | red | Essential for the minimum usable pilot slice, safety, consent, or release evidence. |
| Should Have | yellow | Important but negotiable if a sprint is blocked. |
| Could Have | green | Valuable improvement but can be deferred without breaking the vertical slice. |
| Won't Have | black | Explicitly excluded from this pilot, such as clinical diagnosis or staff wellbeing dashboards. |

### Sprint Labels

- Sprint 1
- Sprint 2
- Sprint 3
- Sprint 4

### Owner Labels

- Rui
- Wenlang
- Yude
- Xinzi

### Live Trello Member Assignment

Use Trello member assignment in addition to owner labels wherever the member account is available in the `FIT5057 A2` workspace.

| Owner | Trello member assignment status | Cards |
|---|---|---|
| Rui Qin | Assigned as Trello member | US01, US02, US05, US10, US14, US16 |
| Wenlang Pan | Assigned as Trello member | US06, US08, US09 |
| Xinzi Liu | Assigned as Trello member | US04, US11, US12, US13 |
| Yude Lin | Assigned as Trello member | US03, US07, US15 |

For Yude-owned cards, keep the visible `Yude` owner label and `Owner: Yude` in the card title even though YUDE LIN is now assigned as a Trello member. Do not change story IDs, sprint allocation or labels.

### Status Labels

- Blocked
- At Risk
- AC Complete
- Needs Review

Use one epic label, one priority label, one sprint label and one owner label on every card. Add status labels only when relevant.

## Card Naming Convention

Use this format:

`US05 | View digital load summary | Must | 5 SP | Sprint 2 | Owner: Rui`

Every card title must show:

- User story ID
- Short story name
- MoSCoW priority
- Story points
- Sprint
- Owner

## Card Description Template

Each card description should use the same visible structure:

```text
Epic:
User story:
Persona/user type:
MoSCoW:
Story points:
Sprint:
Owner:
A1 traceability:
Dependencies:
Progress:
Blocker status:
Definition of Done:
Demo note:
```

Keep the user story statement in the industry-standard form:

`As a [user type], I want to [action], so that [benefit].`

## Custom Field Recommendations

If Trello Custom Fields are available, add:

| Field | Type | Example |
|---|---|---|
| Story Points | Number | 5 |
| Sprint | Dropdown | Sprint 2 |
| MoSCoW | Dropdown | Must Have |
| Owner | Dropdown | Rui |
| Epic ID | Dropdown | E3 |
| Progress % | Number | 60 |
| Blocker Status | Dropdown | None / Blocked / At Risk / Resolved |
| A1 Traceability | Text | A1 WBS 3.2.2.2 |

If Custom Fields are not available, put these values in the card title and description.

## Checklist Naming Conventions

Each card should have two checklists:

1. `Acceptance Criteria`
2. `Definition of Done`

For cards used in the Week 10 demo, use Trello comments as the `Demo Evidence` record. This avoids creating extra assignment-management cards and keeps the board at exactly 16 user story cards.

Use this item format:

`AC1 [F] Given..., when..., then...`

Mark completed items as checked. During the demo, open the card briefly only when needed to show completed AC. Do not spend time reading all text aloud.

## Showing Story Points in Trello

Preferred:

- Put story points in the card title, for example `5 SP`.
- Put story points and rationale in the card description.
- Use a `Story Points` custom field if available.

Sprint load should be visible in the board description, this guide, and the written report. Avoid adding a separate sprint reference card on the live board because the board should remain at exactly 16 user story cards.

| Sprint | Story points |
|---|---:|
| Sprint 1 | 16 |
| Sprint 2 | 19 |
| Sprint 3 | 16 |
| Sprint 4 | 14 |

## Showing Sprint Number and Sprint Day

Do not add a separate sprint context card for the live board because the marker may count visible cards. Keep exactly 16 user story cards on the board. State the Sprint Objective verbally and keep it in the board description, demo script and this guide.

## Showing Blockers

For a blocked card:

- Move it to `Blocked`.
- Add the `Blocked` label.
- Add a comment in this format:

```text
Blocker recorded: [dependency or issue]
Owner: [person responsible for action]
Action: [next step]
Due: [date/time or before next stand-up]
Impact: [story/sprint affected]
Escalation: [who to escalate to if unresolved]
```

For the Week 10 demo, US06 should show:

```text
Blocker recorded: Reflection prompts need safe wording approval from Student Services/privacy reviewer before release.
Owner: Wenlang
Action: Send revised prompt wording and request same-day review.
Due: Sprint 2 Day 4, 12:00 pm
Impact: US06 and language consistency for US07.
Escalation: Rui to escalate to Product Owner proxy if no response by Day 4.
```

## Showing Completed Acceptance Criteria

Use the `Acceptance Criteria` checklist.

For the Week 10 demo:

- US01, US02, US03 in `Done`: all AC checked.
- US04 in `Review / AC Check`: all AC checked, then move to `Done`.
- US05 in `In Progress`: 4 of 5 AC checked, then move to `Review / AC Check`.
- US06 in `Blocked`: 2 of 5 AC checked, blocker comment added.
- US07 in `In Progress`: starts with 2 of 5 AC checked; during the demo Yude checks AC3 to show progress from 40% to 60%.
- US08 in `Sprint Backlog / To Do`: 0 of 5 AC checked.

## Week 10 Initial Demo Board State

| List | Cards |
|---|---|
| Product Backlog | US09, US10, US11, US12, US13, US14, US15, US16 |
| Sprint Backlog / To Do | US08 |
| In Progress | US05, US07 |
| Blocked | US06 |
| Review / AC Check | US04 |
| Done | US01, US02, US03 |

## Planned Demo Movements

| Presenter | Card | Starting list | Demo action | Ending list |
|---|---|---|---|---|
| Rui | US05 | In Progress | Move after explaining summary display and empty state are ready for AC/language review. | Review / AC Check |
| Wenlang | US06 | Blocked | Keep blocked; add blocker owner, action and due time. | Blocked |
| Yude | US07 | In Progress | Keep in progress; check AC3 during the demo to update progress from 40% to 60%. | In Progress |
| Xinzi | US04 | Review / AC Check | Move after confirming all validation AC are complete and peer reviewed. | Done |

## Final Screenshot Instructions

Take one screenshot for the written submission after setting the **initial demo state**, before performing the live movements. The screenshot should capture:

- Board title.
- All six list names.
- Enough card titles to show IDs, sprint, owner, priority and story points.
- Member avatars for Rui, Wenlang, Yude and Xinzi where available.
- US06 visibly in `Blocked`.
- US04 visibly in `Review / AC Check`.
- US01-US03 visibly in `Done`.
- Sprint 2 Day 3 context is stated by Rui in the opening and appears in the demo script; no extra Trello card is required.

Recommended capture method:

1. Open Trello in browser.
2. Use browser zoom 80-90% so all six lists fit horizontally.
3. Collapse browser sidebars.
4. Turn on label names if Trello hides them.
5. Capture the full board overview.
6. Check the screenshot is readable before inserting it into the report.
