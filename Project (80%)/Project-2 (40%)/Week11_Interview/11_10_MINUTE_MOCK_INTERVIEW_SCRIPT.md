# 11 Ten-Minute Mock Interview Script - Final W11 Version

This is for rehearsal only. Do not use written notes in the live interview.

## Opening If Tutor Asks For Context

Rui, 20 seconds:

> We are Team 0610. Our selected A2 pilot feature is MindFlow's opt-in first-year digital-load check-in with immediate non-clinical reflection and rules-based support pathway guidance. For Week 11, we answer from the final A2 Sprint 1 Day 3 board: `US-1.1` to `US-8.2`, 10 SP risk-adjusted capacity, and blockers on `US-2.2` and `US-5.1`.

## Part A - Scenario Discussion, 5 Minutes

Tutor scenario:

> The sponsor wants the team to add a staff view showing individual students who appear overloaded. At the same time, the optional context note is blocked by privacy wording, and one team member says the team should just build the dashboard first because it is easier to demonstrate. What do you do?

### Rui - Structure And Sprint Control, 45 Seconds

> I would first separate three issues: the sponsor request, the privacy blocker, and the team delivery pressure. We protect the Sprint 1 goal: consent, check-in, validation, and own-entry privacy. A staff view of individual students is outside our A1 boundary, so it cannot be accepted as a mid-sprint change. We would record the sponsor need as aggregate evaluation, keep `US-2.2` Blocked until wording review, and continue independent ready work.

### Wenlang - Stakeholder Trade-Off And Backlog Option, 60 Seconds

> The sponsor's underlying need is evidence, not necessarily named student data. I would offer aggregate adoption and support pathway metrics through E7 instead. That preserves sponsor value while avoiding staff-facing individual wellbeing records. I would also check the support-pathway dependency: if `US-5.1` is blocked by catalogue approval, we should not promise detailed pathway reporting yet. For Product Owner support, the decision is: reject the unsafe solution, preserve the useful need, and add or refine aggregate reporting stories in the backlog.

### Xinzi - Quality, Technical Evidence, And Done, 60 Seconds

> The individual dashboard also fails quality and safety, not only scope. MindFlow is non-clinical and aggregate-only for staff. `US-2.2` cannot move to Done until optional wording is clear, because free text can cause over-disclosure. I would also protect the technical-quality evidence for `US-2.1` and `US-6.1`: check-in data and own-entry visibility must be tested before reflection, guidance, or reporting can be trusted. My recommendation is to update acceptance criteria and DoD checks so privacy wording is a readiness condition for similar stories next sprint.

### Rui - Capacity And Sprint Option, 35 Seconds

> From the sprint-control side, building the dashboard first would reverse the dependency chain. We need consented data and privacy controls before any reporting. If the team needs demonstrable progress, we continue `US-2.1`, `US-3.1`, or `US-6.1`, and if a story is too large, we split or spike it. The blocked work should stay visible rather than being hidden by easier but lower-safety work.

### Rui - Close, 20 Seconds

> So our decision is to reject individual visibility, convert the sponsor need into aggregate evidence, keep the privacy blocker explicit, and adjust the backlog through refinement rather than uncontrolled sprint change.

## Part B - Project-Specific Questions, 5 Minutes

### Q1. Show me your Scrum Board. What does it prove?

Rui, 30 seconds:

> The board shows Sprint 1 Day 3 for the final A2 plan. It has five columns: Backlog, To Do, In Progress, Blocked, Done. It proves current status, ownership, story points, priority, AC progress, DoR/DoD state, and blockers. It is a living artefact because `US-2.2` and `US-5.1` expose real dependencies instead of hiding them.

### Q2. Why is `US-2.2` Blocked?

Wenlang, 30 seconds:

> `US-2.2` is optional context note for P2 Arjun. It is Blocked because optional free text needs clear privacy wording before a student is invited to disclose more context. The A1 link is R01 privacy trust and D4 consent/privacy controls. The unblock action is wording review with Rui follow-up.

### Q3. Which acceptance criterion proves `US-1.1` is Done?

Xinzi, 30 seconds:

> `US-1.1` is Done because the pilot boundary appears before check-in, students can distinguish continue, review details, and leave, and no hidden default opt-in is applied. It also passes our DoD because the safe boundary wording and peer review evidence are recorded.

### Q4. Why is Release 1 at the end of Sprint 2?

Rui, 30 seconds:

> Sprint 1 is the safe foundation. Release 1 needs a vertical slice: consented check-in, recent history, immediate reflection, first rules-based support guidance, and usefulness feedback. Reflection and guidance depend on valid check-in data and approved pathways, so Release 1 is end of Sprint 2.

### Q5. Which A1 risk shaped this sprint most?

Xinzi, 25 seconds:

> R01 privacy trust shaped Sprint 1 most. It explains why consent, optional-note wording, and own-entry visibility are early board items. If privacy trust fails, the student-facing pilot fails even if the form technically works.

### Q6. What was one real trade-off?

Wenlang, 25 seconds:

> We deferred plain-language field help and reflection summary so Sprint 1 could protect consent, check-in, validation, and own-entry privacy. That is a trade-off between extra usability support and foundational safety.

### Q7. What would you improve next sprint?

Xinzi, 25 seconds:

> I would move privacy and safe wording checks into Definition of Ready for optional text and support guidance stories. `US-2.2` showed that wording approval can block delivery as much as technical work.

## Final Team Close If Given 10 Seconds

Rui:

> Our strongest defence is that the board, sprint plan, A1 risks, and privacy boundary all tell the same story: student trust and safe Release 1 value before sponsor-facing reporting.
