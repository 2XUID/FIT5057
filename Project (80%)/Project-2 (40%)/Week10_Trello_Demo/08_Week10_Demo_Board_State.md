# Week 10 Demo Board State

## Simulation Context

| Item | Value |
|---|---|
| Assumed sprint | Sprint 2 |
| Assumed day | Day 3 of 10 |
| Sprint Objective | Deliver a testable student-facing path from a saved digital-load entry to a plain-language summary and first rules-based support guidance, while keeping all messaging non-clinical and consent-bound. |
| Demonstration mode | Trello board only, no slides |
| Team | Team 0610 |
| Pilot feature | Digital load self-tracking and rules-based support guidance for first-year students |

Tutor clarification applied: this board state is for the 3.1.1 team demonstration and contains **16 representative user-story cards**. The written 3.3.4 product backlog contains **32 stories**; US17-US32 remain in the written addendum and are not shown on this Week 10 board.

## Initial Demo Board State

| Trello list | Cards to show |
|---|---|
| Product Backlog | US09, US10, US11, US12, US13, US14, US15, US16 |
| Sprint Backlog / To Do | US08 |
| In Progress | US05, US07 |
| Blocked | US06 |
| Review / AC Check | US04 |
| Done | US01, US02, US03 |

The demonstrated sprint is **Sprint 2**. US05-US08 are the Sprint 2 items being discussed in the mock stand-up. US01-US04 are shown only as completed prerequisites from Sprint 1, and US09-US16 are shown as the representative product backlog sample for later sprints. This keeps the demonstration focused on one sprint while still showing backlog, dependency and progress context.

No separate sprint context card is used on the live board. This keeps the visible Trello board to exactly 16 user story cards. The Sprint Objective, Sprint 2 and Day 3 context are stated in the Scrum Master opening and recorded in the board description/script package.

## Live Member Assignment State

| Owner | Trello member assignment visible on board | Demo implication |
|---|---|---|
| Rui | Assigned to US01, US02, US05, US10, US14, US16 | Rui avatar appears on owned cards, including US05 for the demo. |
| Wenlang | Assigned to US06, US08, US09 | Wenlang avatar appears on US06 and US08 for Sprint 2. |
| Xinzi | Assigned to US04, US11, US12, US13 | Xinzi avatar appears on US04 for the demo. |
| Yude | Assigned to US03, US07, US15 | Yude avatar appears on US07 for the demo and on his Sprint 1/Sprint 4 ownership cards. |

## Card Detail State at Demo Start

| Card | Start list | Progress | AC status | Label status | Reason for placement |
|---|---|---:|---|---|---|
| US01 | Done | 100% | 4/4 complete | AC Complete | Consent information completed in Sprint 1. |
| US02 | Done | 100% | 5/5 complete | AC Complete | Opt-in and withdrawal control completed in Sprint 1. |
| US03 | Done | 100% | 5/5 complete | AC Complete | Valid digital-load entry foundation completed in Sprint 1. |
| US04 | Review / AC Check | 100% | 5/5 complete | Needs Review, AC Complete | Validation is complete and waiting final peer confirmation before Done. |
| US05 | In Progress | 80% | 4/5 complete | Needs Review | Summary function and empty state are complete; safe wording check remains. |
| US06 | Blocked | 40% | 2/5 complete | Blocked | Reflection prompts need safe wording approval from Student Services/privacy reviewer. |
| US07 | In Progress | 40% | 2/5 complete | At Risk | First rules mapping and plain-language reason are complete; during the demo Yude checks AC3 to show progress to 60%. |
| US08 | Sprint Backlog / To Do | 0% | 0/5 complete | None | Selected for Sprint 2 but not started because it depends on US07 catalogue validation. |
| US09-US16 | Product Backlog | 0% | 0/5 each | None | Planned for Sprints 3-4 and outside current Sprint 2 focus. |

## Planned Demo Movements

| Presenter | Card | Start | Movement or update | End | Demo reason |
|---|---|---|---|---|---|
| Rui | US05 | In Progress | Move to Review / AC Check | Review / AC Check | Functional work for summary display and empty state is complete. It now needs AC verification and language review before Done. |
| Wenlang | US06 | Blocked | Keep in Blocked and add blocker owner/action/due time | Blocked | Reflection prompts require safe wording approval; moving it forward would break the quality/safety rule. |
| Yude | US07 | In Progress | Keep in In Progress and check AC3 to update progress 40% to 60% | In Progress | First rules logic path is implemented; non-diagnosis next-step wording is confirmed during the stand-up, while catalogue validation remains. |
| Xinzi | US04 | Review / AC Check | Move to Done | Done | All validation acceptance criteria are complete and peer reviewed. |

## Blocker Comment To Add During Demo

Add this comment to US06:

```text
Blocker recorded: Reflection prompts need safe wording approval from Student Services/privacy reviewer before release.
Owner: Wenlang
Action: Send revised prompt wording and request same-day review.
Due: Sprint 2 Day 4, 12:00 pm
Impact: US06 and language consistency for US07.
Escalation: Rui to escalate to Product Owner proxy if no response by Day 4.
```

## Progress Update To Add During Demo

Update US07 by checking AC3 in the `Acceptance Criteria` checklist and, if using Custom Fields, update progress:

```text
Progress updated during Sprint 2 Day 3 stand-up: 40% -> 60%.
Completed since last stand-up: first rules logic path maps one approved self-tracking pattern to a non-clinical support category.
Remaining today: validate service catalogue mapping and add fallback for unmapped patterns.
```

## Final Board State After Demo Movements

| Trello list | Cards |
|---|---|
| Product Backlog | US09, US10, US11, US12, US13, US14, US15, US16 |
| Sprint Backlog / To Do | US08 |
| In Progress | US07 |
| Blocked | US06 |
| Review / AC Check | US05 |
| Done | US01, US02, US03, US04 |

## Why This Board State Is Realistic

- It shows a mix of Done, In Progress, Blocked, Review and Backlog items.
- It demonstrates that Sprint 1 delivered prerequisites but Sprint 2 is still in execution.
- It does not hide safety or stakeholder review dependencies.
- It shows quality control by using `Review / AC Check` instead of moving partially reviewed work straight to Done.
- It links Sprint 2 work to the vertical slice: saved entry to summary and first rules-based guidance.
- It keeps future safe messaging, accessibility and evaluation work in Product Backlog, avoiding full-system scope creep.

## Screenshot State For Written Submission

Capture the screenshot before live movements, with US04 still in `Review / AC Check`, US06 in `Blocked`, US05 and US07 in `In Progress`, and US01-US03 in `Done`. This better shows the marker the board can represent task status, task progress, AC check, blockers and sprint execution.
