# 15 Trello Board Update Audit

## Purpose

This audit checks the live Trello board against the current Week 11 interview source of truth after Yude Lin's interview role was redistributed across Rui Qin, Wenlang Pan, and Xinzi Liu.

Live Trello board checked:

`https://trello.com/b/iq5z9wDx/mindflow-a2-scrum-board-digital-load-self-tracking-and-rules-based-guidance-pilot`

## Audit Verdict

Updated status after live Composio modification on 21 May 2026: the Trello board has been rebuilt for the Week 11 interview.

The earlier live board reflected the older Week 10 demo structure. It has now been replaced with the current Week 11 interview package structure, using the final A2 Sprint 1 Day 3 board, `US-1.1` to `US-8.2`, three-member role redistribution, and 10 SP risk-adjusted sprint capacity.

## Modification Completion Log

| Area | Completed change |
|---|---|
| Board name | Updated to `MindFlow A2 Scrum Board | W11 Final Interview Board`. |
| Board description | Rewritten to state the W11 interview source of truth, Sprint 1 Day 3 context, 10 SP capacity, Release 1 at end of Sprint 2, three-member redistribution, and non-clinical privacy boundary. |
| Lists | Updated to the five interview columns: `Backlog`, `To Do`, `In Progress`, `Blocked`, `Done`. |
| Old list | Archived `Review / AC Check`. |
| Old cards | Archived old Week 10 `US01-US16` cards. They remain recoverable in Trello history but are not visible on the interview board. |
| New cards | Created the 16 W11 cards from `US-1.1` to `US-8.2`. |
| Ownership | Removed visible Yude ownership. Current owners are Rui, Wenlang, and Xinzi. |
| Blocked cards | Set `US-2.2 Optional context note` and `US-5.1 Rules-based support guidance` as the visible blocked cards. |
| AC evidence | Added W11 acceptance criteria checklists and card-title AC progress, for example `AC 4/4`, `AC 2/4`, and `AC 1/5`. |
| Safety boundary | Card descriptions explicitly preserve opt-in, non-clinical, student-facing, rules-based, aggregate-only wording. |

## Final Live Verification

| Check | Result |
|---|---|
| Old `US01-US16` visible | Pass: not visible |
| `Yude` visible | Pass: not visible |
| `Review / AC Check` visible | Pass: not visible |
| `Sprint 2 Day 3` visible | Pass: not visible |
| Five required lists visible | Pass |
| `US-2.2 Optional context note` visible in Blocked | Pass |
| `US-5.1 Rules-based support guidance` visible in Blocked | Pass |
| `US-1.1` and `US-3.1` visible in Done | Pass |
| AC progress visible | Pass via card title and checklist badge |

Residual note: Trello still displays a separate eight-block visual progress bar at `0%` on card fronts. This appears to be a Trello display layer separate from the actual checklist badge. The reliable evidence is the checklist count and card-title AC progress, which now match the interview defence. Do not verbally defend the eight-block progress bar.

## Current Live Trello State Observed

| Area | Observed live Trello state | Issue |
|---|---|---|
| Board title | `MindFlow A2 Scrum Board | Digital Load Self-Tracking and Rules-Based Guidance Pilot` | Title is acceptable, but description/status should clarify this is the Week 11 final A2 interview board. |
| Columns | `Product Backlog`, `Sprint Backlog / To Do`, `In Progress`, `Blocked`, `Review / AC Check`, `Done` | Current W11 source of truth expects `Backlog`, `To Do`, `In Progress`, `Blocked`, `Done`. `Review / AC Check` is old demo language. |
| Story IDs | `US01` to `US16` | Current W11 interview files use `US-1.1` to `US-8.2`. |
| Sprint frame | Many visible cards show Sprint 2, Sprint 3, Sprint 4 | W11 interview board truth is Sprint 1 Day 3, with later-sprint cards only shown as representative product backlog items. |
| Blocked card | `US06 | Display guided reflection prompts` | Current W11 blocked cards should be `US-2.2 Optional context note` and `US-5.1 Rules-based support guidance`. |
| Yude ownership | `US03`, `US07`, `US15` still show Owner: Yude | Must be removed because Yude is no longer attending. Ownership must be redistributed naturally across Rui, Wenlang, and Xinzi. |
| Story points | `US07` is 8 SP; several cards are 5 SP | Current W11 story set mainly uses 1-2 SP for representative cards and a 10 SP Sprint 1 risk-adjusted capacity story. Avoid defending old 8 SP/19 SP overload logic. |
| Capacity labels | Lists show counts like `1 / 10` and `2 / 10`, but old Sprint 2 workload remains visible | Board should support the oral line: Sprint 1 capacity is 10 SP after risk reserve. |
| Done evidence | `US01`, `US02`, `US03` Done; `US04` in Review / AC Check | Current W11 board expects `US-1.1` and `US-3.1` Done. |
| Safety wording | Existing cards include safe messaging stories, but old card mapping is not aligned | Need align wording to opt-in, non-clinical, student-facing, rules-based support guidance, aggregate-only reporting. |

## Required W11 Board Truth

Use this as the board state for the live Week 11 interview.

| Column | Cards |
|---|---|
| Backlog | `US-4.2`, `US-5.2`, `US-6.2`, `US-7.1`, `US-7.2`, `US-8.2` |
| To Do | `US-3.2`, `US-4.1`, `US-8.1` |
| In Progress | `US-1.2`, `US-2.1`, `US-6.1` |
| Blocked | `US-2.2`, `US-5.1` |
| Done | `US-1.1`, `US-3.1` |

## Exact Card Set To Use

| Story | Status | Priority/SP | Owner | Interview defence |
|---|---|---:|---|---|
| `US-1.1 Plain-language pilot boundary` | Done | Must, 2 | Rui | Done because pilot boundary appears before check-in and no default opt-in is applied. |
| `US-1.2 Opt-in and withdrawal control` | In Progress | Must, 1 | Rui | Control exists in draft, but change/withdrawal evidence is not fully complete. |
| `US-2.1 Short digital load check-in` | In Progress | Must, 2 | Xinzi | Core check-in flow is being built; AC and own-entry privacy evidence are not all complete. |
| `US-2.2 Optional context note` | Blocked | Should, 1 | Wenlang | Blocked by optional free-text privacy wording approval. |
| `US-3.1 Required field validation` | Done | Must, 1 | Xinzi | Validation behaviour, plain-language correction, and quality review are complete. |
| `US-3.2 Plain-language field help` | To Do | Should, 1 | Wenlang | Useful for comprehension, but follows Must Have foundations. |
| `US-4.1 Immediate reflection summary` | To Do | Must, 2 | Rui | Needs valid check-in and privacy foundations first. |
| `US-4.2 Recent pattern comparison` | Backlog | Should, 1 | Xinzi | Deferred because meaningful pattern comparison requires enough entries and safe interpretation. |
| `US-5.1 Rules-based support guidance` | Blocked | Must, 2 | Wenlang | Blocked by support pathway catalogue approval. Must Have does not bypass safety review. |
| `US-5.2 Support service details` | Backlog | Should, 1 | Wenlang | Follows first approved guidance. |
| `US-6.1 Own-entry visibility only` | In Progress | Must, 1 | Rui, Xinzi support | Foundational privacy control, still needs negative-test/DoD evidence. |
| `US-6.2 Retention summary` | Backlog | Should, 1 | Rui | Important transparency hardening after core participation controls. |
| `US-7.1 Aggregated adoption metrics` | Backlog | Should, 2 | Rui | Sponsor evidence comes after valid consented student-facing data. |
| `US-7.2 Support pathway aggregate counts` | Backlog | Should, 1 | Wenlang | Aggregate-only evidence, no named student records. |
| `US-8.1 Usefulness rating` | To Do | Should, 1 | Xinzi | Near-term feedback story after students experience summary/guidance. |
| `US-8.2 Optional feedback reason` | Backlog | Could, 1 | Xinzi | Deferred because optional free text needs minimisation and safe wording. |

## Priority Fixes Completed Before Interview

The items below were the original fix list. They have now been completed in Trello unless explicitly marked as a residual note.

### Must Fix - Completed

1. Rename or replace old story IDs from `US01-US16` to `US-1.1` to `US-8.2`.
2. Remove Yude Lin as owner from all Trello cards.
3. Replace old board columns with exactly: `Backlog`, `To Do`, `In Progress`, `Blocked`, `Done`.
4. Move the blocked evidence from old `US06` to current `US-2.2` and `US-5.1`.
5. Remove or stop displaying `Review / AC Check` as a main W11 interview column.
6. Update board description to state: `Final A2 representative Scrum Board, Sprint 1 Day 3, 16 representative stories from 32-story backlog, 10 SP risk-adjusted Sprint 1 capacity`.
7. Remove old oral-defence cues: Sprint 2 Day 3, 19 SP overload, `US06` blocked, `US07` 8 SP, and `US01-US16`.

### Should Fix - Completed Or Covered

1. Add card-title fields in this format: `US-X.X Story name | Priority | SP | Owner`.
2. Add labels for `Must`, `Should`, `Could`, relevant sprint, owner, blocked, and AC-complete states.
3. Add blocker evidence in card descriptions:
   - `US-2.2`: `Blocked by optional free-text privacy wording approval. Action owner: Wenlang. Rui follows up if it threatens Sprint Goal.`
   - `US-5.1`: `Blocked by support pathway catalogue approval. Action owner: Wenlang. Rui replans if Release 1 is threatened.`
4. Add acceptance criteria checklist counts consistent with the interview defence table.
5. Add A1 links in each card description, especially D1-D5, R01, R05, R07, quality plan, and WBS links.

### Could Fix - Partly Covered

1. Board description now contains `W11 Interview Board Truth`, so an extra card was not added.
2. Board description now states that this board is for Week 11 interview use.
3. Member labels for Rui, Wenlang, and Xinzi are visible on relevant cards.

## Three-Member Owner Redistribution

| Old gap | New Trello owner |
|---|---|
| `US03` old Yude daily digital load | Replace with `US-2.1 Short digital load check-in`, Owner: Xinzi |
| `US07` old Yude rules-based guidance | Replace with `US-5.1 Rules-based support guidance`, Owner: Wenlang |
| `US15` old Yude acceptance evidence | Replace with quality/DoD defence under Xinzi and board-process defence under Rui |
| Capacity and estimation answers | Rui |
| Support pathway dependency | Wenlang |
| Check-in quality, AC, DoD, privacy wording evidence | Xinzi |

## What To Say If Tutor Notices The Difference

> Week 10 was our completed Trello demo simulation. For Week 11, we updated the interview source of truth to the final A2 Sprint 1 Day 3 board. The final board uses `US-1.1` style story IDs, a 10 SP risk-adjusted Sprint 1 capacity, and three-member ownership after redistribution. We are defending the final A2 board because it aligns with the written submission and current team attendance.

## What Not To Say

| Risky phrase | Why risky | HD-safe replacement |
|---|---|---|
| `Yude owns that card.` | Yude is no longer attending and cannot defend it. | `We redistributed ownership by Scrum responsibility: Rui handles process/capacity, Wenlang handles support pathway dependencies, and Xinzi handles quality/privacy evidence.` |
| `US06 is our blocked card.` | This is old Week 10 board truth. | `Our current blocked cards are US-2.2 optional context note and US-5.1 rules-based support guidance.` |
| `This is Sprint 2 Day 3.` | Conflicts with current W11 pack. | `This is the final A2 representative board for Sprint 1 Day 3.` |
| `Review / AC Check is a workflow column.` | Current W11 board expects five columns. | `Acceptance criteria are checked through AC/DoD evidence inside cards, while workflow columns stay Backlog, To Do, In Progress, Blocked, Done.` |
| `The system monitors students.` | Violates A1/A2 privacy and non-clinical boundary. | `The pilot uses opt-in student-entered check-ins and aggregate-only pilot evidence.` |
| `The system identifies at-risk students.` | Implies diagnosis/risk scoring. | `The pilot gives non-clinical reflection and rules-based guidance to existing Monash services.` |

## Final Readiness Judgment

| Area | Status |
|---|---|
| Board matches current W11 interview package | Ready |
| Three-member ownership | Ready |
| Blocked-card defence | Ready |
| Sprint/capacity defence | Ready |
| Ethical/privacy safety | Ready |
| Overall Trello readiness | Ready for interview, with the residual Trello visual progress-bar note above |
