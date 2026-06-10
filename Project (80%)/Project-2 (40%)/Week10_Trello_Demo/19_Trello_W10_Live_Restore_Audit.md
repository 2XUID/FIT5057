# Trello Week 10 Live Restore Audit

## Audit Metadata

- Restored and verified: 31 May 2026, 18:24 Sydney time
- Board URL: `https://trello.com/b/iq5z9wDx/mindflow-a2-scrum-board-digital-load-self-tracking-and-rules-based-guidance-pilot`
- Restore source of truth: `16_Trello_W10_Restore_State.json`
- Recommended readable screenshot evidence: `18_Trello_W10_Restored_Board.png`
- Optional compact screenshot evidence: `18b_Trello_W10_Restored_Board_Full.png`
- Scope: Week 10 Scrum Board demonstration only

## Restore Method

The live board had been changed for the Week 11 interview. The Week 10 state was restored from archived Trello items and the local restore snapshot.

The Trello/Composio MCP tools were not exposed in the active Codex session. The restore was completed through an authenticated Trello browser session. Week 11 cards were archived rather than deleted so the Week 11 work remains recoverable.

## Verified Board Structure

| Order | List | Visible cards |
|---|---|---|
| 1 | Product Backlog | US09, US10, US11, US12, US13, US14, US15, US16 |
| 2 | Sprint Backlog / To Do | US08 |
| 3 | In Progress | US05, US07 |
| 4 | Blocked | US06 |
| 5 | Review / AC Check | US04 |
| 6 | Done | US01, US02, US03 |

## Verified Counts

| Check | Result |
|---|---|
| Visible Week 10 representative stories | 16 |
| Archived Week 11 interview stories | 16 |
| Visible Week 11 interview stories | 0 |
| Visible workflow lists | 6 |
| Week 10 cards with Acceptance Criteria checklist | 16 |
| Week 10 cards with populated description | 16 |
| Week 10 cards with actual Trello member assignment | 16 |

## Verified Assignees

| Member | Assigned cards |
|---|---|
| Rui Qin | US01, US02, US05, US10, US14, US16 |
| Wenlang Pan | US06, US08, US09 |
| Yude Lin | US03, US07, US15 |
| Xinzi Liu | US04, US11, US12, US13 |

The member assignment is stored in Trello's Members field, not only in description text or owner labels.

## Verified Acceptance Criteria State

| Card | List | AC state | Status evidence |
|---|---|---|---|
| US01 | Done | 4/4 complete | AC Complete |
| US02 | Done | 5/5 complete | AC Complete |
| US03 | Done | 5/5 complete | AC Complete |
| US04 | Review / AC Check | 5/5 complete | Needs Review and AC Complete |
| US05 | In Progress | 4/5 complete | Needs Review |
| US06 | Blocked | 2/5 complete | Blocked |
| US07 | In Progress | 2/5 complete | At Risk |
| US08 | Sprint Backlog / To Do | 0/5 complete | Ready for Sprint 2 work |
| US09-US16 | Product Backlog | 0/5 complete | Future sprint backlog |

## Verified Card Detail Standard

Every visible Week 10 card contains:

- Epic
- Industry-standard user story
- Persona
- MoSCoW priority
- Story points and estimation rationale
- Sprint
- Owner
- A1 traceability
- Dependencies
- Acceptance Criteria checklist
- Definition of Done

The visible card title also exposes the story ID, short story name, priority, story points, sprint and owner.

## Verified Demo Evidence

- US06 contains a blocker comment with owner, action, due time and escalation path.
- US07 contains a demo progress comment explaining how to demonstrate the 40% to 60% progress update.
- The board description states that the Week 10 board contains 16 representative stories for 3.1.1 while the written 3.3.4 backlog contains 32 stories.
- The board description states Sprint 2, Day 3 of 10 and the Sprint Objective.

## Use Boundary

Use this board state for Week 10 rehearsal, screenshot evidence and demonstration preparation. Do not replace the 16 visible Week 10 representative stories with the 32-story written backlog. Do not restore Week 11 interview cards unless the team explicitly needs the Week 11 variant again.

## Final Manual Check Before Demonstration

1. Open the board URL and refresh once.
2. Confirm all six lists are visible left to right.
3. Confirm US06 is in Blocked, US04 is in Review / AC Check, and US05 plus US07 are in In Progress.
4. Confirm US01-US03 are in Done.
5. Confirm Yude avatars appear on US03, US07 and US15.
6. Open US06 and confirm the blocker comment is visible.
7. Open US07 and confirm AC1-AC2 are checked before the demonstration.
8. Use `09_Standup_Script_10_Minutes.md` for rehearsal.

For the written report, prefer `18_Trello_W10_Restored_Board.png` because its card titles and AC counts are easier to read. Use `18b_Trello_W10_Restored_Board_Full.png` only when a more compact board overview is useful.
