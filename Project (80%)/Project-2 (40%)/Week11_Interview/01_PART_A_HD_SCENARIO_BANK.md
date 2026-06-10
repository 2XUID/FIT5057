# 01 Part A HD Scenario Bank - Final W11 Version

## Universal HD Scenario Frame

Use this sequence for every Part A answer:

1. Identify the issue.
2. Protect the Sprint Goal.
3. Separate stakeholder need from proposed solution.
4. Check pilot scope, ethics, and privacy boundary.
5. Offer options: defer, split, swap, spike, or accept through replanning.
6. Update board/backlog transparently.
7. Assign action owner.
8. Review through Daily Scrum, Sprint Review, or Backlog Refinement.

## Scenario Answers

| Scenario | Best speaker | Backup | HD-safe 30-45 second answer |
|---|---|---|---|
| 1. Sponsor asks for named student data | Wenlang | Xinzi | The issue is not just scope; it conflicts with the A1 privacy and non-clinical boundary. We would separate the sponsor's need from the proposed solution: they need evidence for pilot decisions, but named records are not acceptable. We would reject individual visibility, offer aggregate adoption, usefulness, and support-pathway counts through `US-7.1`, `US-7.2`, and `US-7.4`, and record the decision in the backlog. Rui would keep the board transparent and Wenlang would explain the trade-off to the sponsor. |
| 2. Product Owner pushes a mid-sprint scope change | Wenlang | Rui | Agile welcomes change, but not uncontrolled scope creep inside a sprint. Wenlang should first clarify what user or stakeholder value the change serves, then Rui checks whether it supports the Sprint 1 goal. The options are defer to backlog, split the story, swap out equal work, or run a spike if uncertainty is high. If the change threatens consent, check-in, validation, or own-entry privacy, we protect the Sprint Goal and move the new request to refinement. |
| 3. Requirement is unclear | Xinzi | Rui | I would not let an unclear story enter Done or even start if it fails Definition of Ready. We would clarify persona, acceptance criteria, privacy implication, and A1 link. If it is still unclear, we mark it Needs Refinement or create a spike. For MindFlow, unclear wording is risky because students could over-interpret reflection as assessment, so the safe action is clarification before build. |
| 4. Technical blocker threatens Sprint Goal | Rui | Xinzi | First we define whether it is a true blocker or normal unfinished work. If it blocks the Sprint Goal, Rui exposes it on the board with owner, action, and due time, while Xinzi checks which AC and DoD evidence are affected. Then we protect independent stories, such as validation or consent text, while deciding whether to split, swap, or spike. The goal is not to hide slippage; it is to keep adaptation visible through the Daily Scrum. |
| 5. Privacy reviewer blocks release | Xinzi | Wenlang | We stop the affected card. Privacy review is part of Done, not optional polishing. For example, `US-2.2` stays Blocked until optional-note wording is approved. We can continue independent Sprint 1 work, but we do not release unapproved wording or free-text behaviour. The A1 link is R01 privacy trust and D4 consent/privacy controls. |
| 6. Student feedback says wording feels clinical | Xinzi | Wenlang | We would treat that as valid product evidence, not a complaint to dismiss. The need is safe comprehension. We would revise wording to self-reflection and support navigation, remove labels like "at risk", check it against safe messaging criteria, and update acceptance criteria. If it affects current sprint work, we either swap scope or move wording review into the blocker column with an owner. |
| 7. Student representative feedback conflicts with sponsor preference | Wenlang | Rui | We would not automatically follow the sponsor if the student evidence shows a safety or usability problem. Agile values stakeholder collaboration, but the user of the student-facing flow is the first-year student. We would present options: keep sponsor metric as aggregate, change wording or priority based on student feedback, and record the decision. The boundary is that sponsor value cannot override privacy or student trust. |
| 8. Team member is silent or overloaded | Rui | Xinzi | As Scrum Master, I would treat that as a collaboration risk, not a personal failure. I would use the board to redistribute work, ask what is blocked, and invite a specific low-pressure contribution. If capacity changes, we adjust sprint scope transparently instead of pretending velocity is unchanged. That supports psychological safety and shared ownership. |
| 9. Direct conflict between members | Rui | Wenlang | I would move the discussion from opinion to evidence: Sprint Goal, acceptance criteria, MoSCoW, A1 risk, and board impact. Each person gets one short rationale, then we decide through Product Owner value and Scrum team feasibility. If unresolved, we timebox a decision and record it as an experiment for Sprint Review rather than letting conflict stall the team. |
| 10. Acceptance criteria are vague | Xinzi | Rui | Vague AC means the team cannot prove Done. We would rewrite AC into functional, usability, and quality evidence. For example, a summary story is not Done because it displays text; it must reconcile with source entries, use non-clinical wording, and load reliably. Until AC are measurable, the card should not move to Done. |
| 11. Definition of Done is unclear | Xinzi | Rui | We would pause the movement to Done and restate the team DoD: AC passed, peer review, board evidence, no unresolved blocker, and privacy/safe messaging check where relevant. For MindFlow, DoD must include boundary checks because a technically working feature can still be unsafe if wording implies diagnosis or monitoring. |
| 12. Requirement is too large | Wenlang | Rui | A large story should be split before sprint commitment. Wenlang checks whether the split still preserves user value, while Rui checks sprint capacity and split/swap/spike options. For example, support guidance can split into approved rules, service details, and urgent human-support signposting. If we cannot split it cleanly, we use a spike and keep the uncertain work out of Sprint 1 commitment. |
| 13. Sponsor asks to launch before safe messaging review | Xinzi | Wenlang | We would reject launch of that story until review passes. The compromise is not to ignore the sponsor; it is to release the safe vertical slice that meets DoD and defer the risky wording. That protects A1 R06 ethics/content risk and keeps student trust higher than speed. |
| 14. Tutor says "this is waterfall with Trello" | Rui | Xinzi | I would defend it through behaviour, not the tool. Our board is updated through stand-ups; blockers change scope decisions; Release 1 is a vertical slice; Sprint Review feedback updates the backlog; and privacy wording moved `US-2.2` to Blocked instead of being hidden. We planned four sprints because the assignment asks for sprint allocation, but execution remains inspect-and-adapt. |
| 15. Product Owner wants staff dashboard earlier than consent/check-in | Wenlang | Xinzi | We would reject that sequencing. A sponsor-facing dashboard has no legitimate data without opt-in consent, valid check-in, and privacy controls. That is why Sprint 1 prioritises E1, E2, E3, and E6 before E7 aggregate reporting. The trade-off is deliberate: user trust before sponsor visibility. |
| 16. Support catalogue approval is delayed | Wenlang | Rui | We would keep `US-5.1` Blocked because rules-based guidance depends on approved service pathways. Wenlang owns the S4 service-owner review, while Rui handles the board impact and split/swap/spike decision if the delay threatens Release 1. We can continue Sprint 1 foundations, but we cannot invent guidance wording. If delay persists, we split first guidance from detailed service cards and adjust Sprint 2 scope. |
| 17. Daily Scrum becomes status reporting only | Rui | Xinzi | I would redirect it to inspect-and-adapt questions: what changed on the board, what is blocked, what threatens the Sprint Goal, and what decision is needed today. A Daily Scrum that only reports "I worked on X" is weak. For MindFlow, the useful output is a board update or decision, such as moving `US-2.2` to Blocked with an action owner. |
| 18. AI-generated preparation sounds memorised | Xinzi | Rui | We would use AI for practice, not as live notes. In the interview, each member answers from the board and their own role evidence. If an answer sounds generic, Xinzi should repair it by naming the acceptance evidence, board card, A1 risk, or sprint decision. The standard is evidence-led speech, not polished memorisation. |

## Part A Handoff Phrases

- Rui to Wenlang: "Wenlang can add the stakeholder trade-off."
- Wenlang to Xinzi: "Xinzi can explain the safety and wording risk."
- Xinzi to Rui: "Rui can cover the capacity impact and split or spike option."
- Rui to Wenlang: "Wenlang can add the support-pathway or sponsor impact."
- Wenlang to Rui: "Rui can close with the board update and team action."

## Emergency Repair Phrases

- "Let me anchor that to the actual board."
- "The safer answer is to separate the need from the proposed solution."
- "We would not move that to Done until the AC and DoD evidence are satisfied."
- "That request is useful as stakeholder input, but it cannot override the A1 privacy boundary."
