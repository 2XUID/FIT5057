# Story Point Estimation and Capacity

## Estimation Method

The team uses **Planning Poker** with a Fibonacci scale:

`1, 2, 3, 5, 8, 13`

Each user story is estimated by relative effort, not by hours. The estimate reflects:

- Technical complexity.
- Uncertainty.
- Dependency count.
- Stakeholder review effort.
- Privacy and safety sensitivity.
- Test effort.
- UI complexity.

## Scale Interpretation

| Story points | Meaning for this pilot |
|---:|---|
| 1 | Tiny copy/configuration change with low risk. |
| 2 | Small UI/content update with little dependency. |
| 3 | Simple story with one main workflow and normal test effort. |
| 5 | Moderate workflow with validation, UI, data handling or review requirements. |
| 8 | Complex story with rule logic, stakeholder dependency, privacy/safety sensitivity or integration. |
| 13 | Too large for this pilot backlog and should be split. |

No demonstrated story is estimated at 13 SP because every selected Sprint story must fit inside a 2-week sprint. US07 is the largest at 8 SP and remains small enough to inspect and progress during Sprint 2.

Tutor clarification separates the **16-story demonstration board** from the **32-story written backlog**. Capacity calculations in this Week 10 package explain the demonstrated Sprint sample and four-sprint release baseline. The written 32-story addendum adds US17-US32 as product backlog refinement stories; they are not all committed into the Week 10 demonstration sprint.

## Team Capacity Assumption

| Capacity factor | Assumption |
|---|---|
| Team size | 4 students |
| Sprint length | 2 weeks |
| Working pattern | Assessment workload, classes and other unit commitments reduce practical availability. |
| Target capacity | 16-18 SP per sprint |
| Buffer logic | Sprint 4 is deliberately lower to absorb final review, defect fixes and report alignment. |

The target capacity is not four full-time developers. It is a realistic student-team capacity for preparing the Week 10 board, Sprint 1 plan and later Assignment 2 written evidence.

## Estimate Rationale by Story

| Story | SP | Rationale |
|---|---:|---|
| US01 | 3 | One onboarding workflow with privacy-sensitive content review. |
| US02 | 5 | Consent preference, withdrawal, state handling and audit trail create moderate complexity. |
| US03 | 5 | Student-facing form, save behaviour, history view, mobile completion and own-data visibility. |
| US04 | 3 | Focused validation logic and usability checks. |
| US05 | 5 | Summary calculation, empty state, plain-language display and non-clinical wording review. |
| US06 | 3 | Prompt display is small, but safe wording dependency increases uncertainty. |
| US07 | 8 | Rules logic, service catalogue, explainability, safety boundaries and performance checks. |
| US08 | 3 | Service detail navigation and content display once catalogue is approved. |
| US09 | 5 | Cross-content safe messaging review and stakeholder sign-off. |
| US10 | 3 | Focused urgent help trigger/display with safety wording tests. |
| US11 | 5 | Accessibility applies across multiple screens and requires review/testing. |
| US12 | 3 | Simple UI enhancement with mobile and accessibility checks. |
| US13 | 3 | Lightweight rating flow with privacy separation. |
| US14 | 5 | Aggregation, de-identification, filtering, export and reconciliation checks. |
| US15 | 3 | Release-readiness evidence workflow using card AC status and peer review. |
| US16 | 3 | Board discipline story with blocker/decision records and escalation rule. |

## Sprint Loads

| Sprint | Stories | Total SP | Capacity judgement |
|---|---|---:|---|
| Sprint 1 | US01, US02, US03, US04 | 16 | Realistic. Consent and valid input are prerequisites. |
| Sprint 2 | US05, US06, US07, US08 | 19 | Slightly overloaded. US07 is essential to the vertical slice; US06/US08 are contingency if approval delays occur. |
| Sprint 3 | US09, US10, US11, US12 | 16 | Realistic. Safety and accessibility hardening before pilot release. |
| Sprint 4 | US13, US14, US15, US16 | 14 | Conservative. Leaves room for defects, release evidence and report consistency. |

## Why Sprint Backlog Items Are Selected From Product Backlog

Sprint selection follows four filters:

| Filter | How applied |
|---|---|
| Priority | Must Have stories that enable the vertical slice come first. |
| Complexity | Higher complexity stories are not all placed in one sprint except Sprint 2, where US07 is unavoidable. |
| Dependencies | Consent and data capture precede summary and guidance; safe messaging/accessibility precede release. |
| Team capacity | 16-18 SP target controls sprint scope; Sprint 2 exception is documented and has contingency. |

## Sprint 2 Overload Rationale

Sprint 2 totals 19 SP, one point above the target range. This is justified because Sprint 2 must deliver the first visible end-to-end value path:

1. Saved entry from Sprint 1.
2. Digital load summary.
3. Reflection prompt or guidance preparation.
4. First rules-based Monash support guidance.
5. Optional service detail path.

Contingency: If safe wording or service catalogue review delays occur, US06 and US08 are reduced before US05 or US07. US05 and US07 are required for the vertical slice; US06 and US08 add depth but can be deferred or simplified.

## Risks If A Sprint Is Overloaded

| Risk | Likely impact | Mitigation |
|---|---|---|
| Reduced AC quality | Cards move to Done without evidence. | Use Review / AC Check and Xinzi as QA owner. |
| Safety wording rushed | Guidance may sound diagnostic or judgemental. | Keep US06 blocked until wording review; make US09 Sprint 3 Must Have. |
| Hidden dependency delays | US07 and US08 may be delayed by service catalogue validation. | Show blocker/at-risk labels and record owner/action/due time. |
| Demo confusion | Marker cannot see why scope is controlled. | State the Sprint Objective clearly in the opening and use the script trade-off explanation; do not add an extra context card that may affect the 16-card count. |

## Handling Blocked Items

A blocked item must:

1. Move to `Blocked`.
2. Receive a `Blocked` label.
3. Record blocker reason, owner, action, due time, impact and escalation path.
4. Be reviewed at the next stand-up.
5. Be re-planned if unresolved for 24 hours or if it threatens the Sprint Objective.

For the Week 10 simulation, US06 is blocked by safe wording approval. The team does not hide the issue or move it to Done. Rui records the blocker action, Wenlang owns the wording follow-up, and Yude notes that this dependency also affects language consistency for US07.
