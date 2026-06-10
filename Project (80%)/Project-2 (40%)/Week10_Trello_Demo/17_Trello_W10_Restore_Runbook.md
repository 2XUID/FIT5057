# Trello Week 10 Restore Runbook

## Live Restore Status

Restoration completed and verified on 31 May 2026. The live Trello board now matches the Week 10 Sprint 2 Day 3 initial demonstration state defined in `16_Trello_W10_Restore_State.json`.

The direct Trello/Composio MCP tools were not exposed in this Codex session. The restoration was therefore completed through the authenticated Trello browser session. All Week 11 interview cards were archived rather than deleted, so the change remains reversible.

Verification evidence is recorded in `19_Trello_W10_Live_Restore_Audit.md`. The screenshot backup is `18_Trello_W10_Restored_Board.png`.

## Restore Source of Truth

Use these files:

- `16_Trello_W10_Restore_State.json` for the exact board/list/card/member/progress state.
- `03_Trello_Card_Copy_Paste_Templates.md` for full card descriptions and acceptance criteria.
- `04_Trello_CSV_or_Table_Import.csv` for the master table/import view.
- `08_Week10_Demo_Board_State.md` for demo movements and speaking logic.

## Board To Restore

URL:

`https://trello.com/b/iq5z9wDx/mindflow-a2-scrum-board-digital-load-self-tracking-and-rules-based-guidance-pilot`

Title:

`MindFlow A2 Scrum Board | Digital Load Self-Tracking and Rules-Based Guidance Pilot`

## Step 1 - Restore Lists

The board must show exactly these six lists, left to right:

1. Product Backlog
2. Sprint Backlog / To Do
3. In Progress
4. Blocked
5. Review / AC Check
6. Done

Archive or move any Week 11/interview-only list that is not part of this workflow. Do not delete if unsure; archive is enough.

## Step 2 - Restore Visible Cards

Visible user-story cards must be exactly US01-US16. Archive any visible Week 11/interview-only cards, reflection-only cards, report-admin cards, or US17-US32 cards.

Final card distribution:

| List | Cards |
|---|---|
| Product Backlog | US09, US10, US11, US12, US13, US14, US15, US16 |
| Sprint Backlog / To Do | US08 |
| In Progress | US05, US07 |
| Blocked | US06 |
| Review / AC Check | US04 |
| Done | US01, US02, US03 |

## Step 3 - Restore Member Assignment

| Member | Cards |
|---|---|
| Rui Qin | US01, US02, US05, US10, US14, US16 |
| Wenlang Pan | US06, US08, US09 |
| Yude Lin | US03, US07, US15 |
| Xinzi Liu | US04, US11, US12, US13 |

If a member avatar does not show immediately, refresh the board and confirm the card's Members field.

## Step 4 - Restore Progress / AC Visibility

| Card | Required state |
|---|---|
| US01 | Done, 100%, all 4 AC checked, AC Complete label |
| US02 | Done, 100%, all 5 AC checked, AC Complete label |
| US03 | Done, 100%, all 5 AC checked, AC Complete label |
| US04 | Review / AC Check, 100%, all 5 AC checked, Needs Review + AC Complete labels |
| US05 | In Progress, 80%, AC1-AC4 checked, AC5 unchecked, Needs Review label |
| US06 | Blocked, 40%, AC1-AC2 checked, AC3-AC5 unchecked, Blocked label |
| US07 | In Progress, 40%, AC1-AC2 checked, AC3-AC5 unchecked, At Risk label |
| US08 | Sprint Backlog / To Do, 0%, all AC unchecked |
| US09-US16 | Product Backlog, 0%, all AC unchecked |

## Step 5 - Restore Demo Comments

US06 blocker comment:

```text
Blocker recorded: Reflection prompts need safe wording approval from Student Services/privacy reviewer before release.
Owner: Wenlang
Action: Send revised prompt wording and request same-day review.
Due: Sprint 2 Day 4, 12:00 pm
Impact: US06 and language consistency for US07.
Escalation: Rui to escalate to Product Owner proxy if no response by Day 4.
```

US07 progress comment:

```text
Progress updated during Sprint 2 Day 3 stand-up: 40% -> 60%.
Completed since last stand-up: first rules logic path maps one approved self-tracking pattern to a non-clinical support category.
Remaining today: validate service catalogue mapping and add fallback for unmapped patterns.
```

## Step 6 - Better Than Original HD Polish

Before taking the final screenshot, check:

- Board description includes the tutor clarification: Trello demo has 16 representative stories; written 3.3.4 backlog has 32 stories.
- No Week 11/interview cards are visible.
- US06 is visibly Blocked.
- US04 is visibly in Review / AC Check.
- US05 and US07 are visibly In Progress.
- US01-US03 are visibly Done.
- Yude is assigned to US03, US07 and US15.
- Card titles show ID, story name, MoSCoW, SP, sprint and owner.

## Screenshot State

Take the screenshot before doing live demo movements. This screenshot should show the initial Sprint 2 Day 3 state, not the post-demo state.
