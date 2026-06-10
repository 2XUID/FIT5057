# Trello Card Copy-Paste Templates

Use one section per Trello card. Copy the **Card title** into the Trello card name and copy the rest into the card description. Create the `Acceptance Criteria` and `Definition of Done` checklists from the checklist text.

Tutor clarification applied: these templates are for the **16 user-story cards shown on the Week 10 Trello demonstration board for 3.1.1**. They are a representative sample of the full product backlog. The written Task 3.3.4 backlog contains **32 user stories** in `13_Written_Submission_32Story_Backlog_Addendum.md`; do not create US17-US32 on the Week 10 Trello demo board unless the tutor explicitly requests the complete written backlog to be shown.

Live Trello assignment status:

| Owner | Member assignment |
|---|---|
| Rui | Assigned to US01, US02, US05, US10, US14, US16 |
| Wenlang | Assigned to US06, US08, US09 |
| Xinzi | Assigned to US04, US11, US12, US13 |
| Yude | Assigned to US03, US07, US15 |

## US01

**Card title:** US01 | Understand pilot data collection | Must | 3 SP | Sprint 1 | Owner: Rui

```text
Epic: E1 Consent and Safe Onboarding
User story: As a first-year student, I want to understand what MindFlow collects before I start tracking, so that I can make an informed participation decision.
Persona/user type: First-year student
MoSCoW: Must Have
Story points and rationale: 3 SP. Simple content and UI workflow, but privacy wording needs review.
Sprint: Sprint 1
Owner: Rui
A1 traceability: D4 consent/privacy/retention/safe messaging; A1 WBS 2.4.1, 3.1.3; A1 Risk R01.
Dependencies: Approved privacy summary and pilot scope wording.
Progress: 100% for Week 10 demo simulation.
Blocker status: None.
Definition of Done: All AC checked; privacy/scope wording reviewed; no tracking fields shown before consent; peer reviewed by Xinzi; card placed in Done.
Demo notes: Already in Done for Sprint 2 Day 3. Use as evidence that Sprint 1 prerequisites are complete.
```

Acceptance Criteria:

- [ ] AC1 [F/S]: Given a first-year student opens MindFlow onboarding, when the page loads, then it shows the pilot purpose, data types collected, retention summary and non-clinical boundary before any tracking field is shown.
- [ ] AC2 [F/S]: Given the student wants more detail, when they select privacy or participation details, then they can see who can access data, how aggregated reporting works and how withdrawal is handled.
- [ ] AC3 [U]: Given a first-time student reads the onboarding screen, when asked what MindFlow does, then they can identify that participation is optional and not a clinical assessment within 2 minutes.
- [ ] AC4 [P/Q/S]: Given the onboarding page is opened on the pilot test environment, when it loads, then visible content appears within 3 seconds and no tracking data is requested before consent.

Definition of Done:

- [ ] User story follows the required format.
- [ ] Acceptance criteria are checked and evidenced.
- [ ] MoSCoW, story points, sprint, owner and A1 traceability are visible.
- [ ] Privacy/safety wording is reviewed where relevant.
- [ ] Card is peer reviewed before Done.

## US02

**Card title:** US02 | Opt in and change participation | Must | 5 SP | Sprint 1 | Owner: Rui

```text
Epic: E1 Consent and Safe Onboarding
User story: As a first-year student, I want to opt in and change my participation preference, so that I remain in control of my data.
Persona/user type: First-year student
MoSCoW: Must Have
Story points and rationale: 5 SP. Consent state, withdrawal behaviour and audit trail make this moderate complexity.
Sprint: Sprint 1
Owner: Rui
A1 traceability: D4 consent/privacy/retention/safe messaging; A1 WBS 2.4.1, 3.1.3; A1 Risk R01.
Dependencies: US01; retention and withdrawal rule agreed by privacy reviewer.
Progress: 100% for Week 10 demo simulation.
Blocker status: None.
Definition of Done: All AC checked; withdrawal tested; preference change traceable; no individual wellbeing alert is created; card placed in Done.
Demo notes: Already in Done for Sprint 2 Day 3. Use as consent prerequisite for Sprint 2 work.
```

Acceptance Criteria:

- [ ] AC1 [F/S]: Given a student has read the onboarding information, when they select opt in and acknowledge the privacy notice, then the system records consent status and timestamp before enabling tracking.
- [ ] AC2 [F/S]: Given an opted-in student opens participation settings, when they withdraw, then future tracking is disabled and re-entry requires renewed consent.
- [ ] AC3 [U]: Given the student changes preference, when the confirmation appears, then it uses clear neutral wording and does not pressure the student to remain in the pilot.
- [ ] AC4 [S]: Given the student withdraws, when the confirmation is displayed, then it explains the agreed retention/de-identification effect without alerting staff about individual wellbeing status.
- [ ] AC5 [P/Q]: Given a consent preference changes, when the student refreshes or signs in again, then the updated status is reflected in the same session and an audit event is available for review.

Definition of Done:

- [ ] User story follows the required format.
- [ ] Acceptance criteria are checked and evidenced.
- [ ] Consent and withdrawal behaviour verified.
- [ ] Peer review complete.
- [ ] Card is in Done.

## US03

**Card title:** US03 | Record daily digital load | Must | 5 SP | Sprint 1 | Owner: Yude

```text
Epic: E2 Digital Load Capture
User story: As a first-year student, I want to record my daily digital load through a short form, so that I can track how study platforms affect my workload.
Persona/user type: First-year student
MoSCoW: Must Have
Story points and rationale: 5 SP. Moderate UI, validation, storage and mobile completion testing.
Sprint: Sprint 1
Owner: Yude
A1 traceability: D1 self-tracking; A1 WBS 3.2.1.2, 3.2.1.3; A1 quality QO1/QO2.
Dependencies: US02; approved input fields; test environment.
Progress: 100% for Week 10 demo simulation.
Blocker status: None.
Definition of Done: All AC checked; entry save tested; mobile completion checked; own-history visibility verified; card placed in Done.
Demo notes: Already in Done for Sprint 2 Day 3. It is the data prerequisite for US05 and US07.
```

Acceptance Criteria:

- [ ] AC1 [F]: Given a consented pilot student opens the tracking form, when they enter date, study platform time band, perceived load and optional note, then the entry can be submitted successfully.
- [ ] AC2 [F]: Given the entry is submitted, when saving succeeds, then the student sees confirmation and the entry appears in their own history with timestamp.
- [ ] AC3 [U]: Given a first-time student uses the form on mobile, when they complete a normal entry, then the form can be completed in under 3 minutes without facilitator help in pilot testing.
- [ ] AC4 [P/Q]: Given the pilot test dataset is used, when an entry is submitted, then the response completes within 3 seconds and duplicate same-day entries prompt the student to edit or confirm.
- [ ] AC5 [S]: Given the student views history, when entries are displayed, then only that student's own entries are visible.

Definition of Done:

- [ ] User story follows the required format.
- [ ] Acceptance criteria are checked and evidenced.
- [ ] Data capture and visibility tests pass.
- [ ] Peer review complete.
- [ ] Card is in Done.

## US04

**Card title:** US04 | Show validation messages | Must | 3 SP | Sprint 1 | Owner: Xinzi

```text
Epic: E2 Digital Load Capture
User story: As a first-year student, I want validation messages when my input is missing or inconsistent, so that I can correct errors without confusion.
Persona/user type: First-year student
MoSCoW: Must Have
Story points and rationale: 3 SP. Focused form validation story with normal testing effort.
Sprint: Sprint 1
Owner: Xinzi
A1 traceability: D1 self-tracking; A1 WBS 3.2.1.3; A1 quality QO1/QO2.
Dependencies: US03 form fields; validation rules.
Progress: 100% at demo start, pending final AC check.
Blocker status: None.
Definition of Done: All AC checked; invalid input tested; peer review recorded; card moved from Review / AC Check to Done during demo.
Demo notes: Xinzi presents this card and moves it to Done after confirming all validation AC are complete.
```

Acceptance Criteria:

- [x] AC1 [F]: Given a required tracking field is blank, when the student tries to submit, then the form blocks submission and marks the missing field.
- [x] AC2 [F]: Given an inconsistent value is entered, such as a future date or unsupported duration, when the student submits, then the system shows the specific validation issue.
- [x] AC3 [U]: Given validation fails, when the error message appears, then it is placed beside the invalid field and focus moves to the first error.
- [x] AC4 [P/Q]: Given invalid input is tested repeatedly, when validation runs, then the page does not crash and the student's already-entered valid fields remain visible.
- [x] AC5 [S]: Given validation messages are displayed, when the error text appears, then it does not reveal other students' data or internal rule details.

Definition of Done:

- [x] User story follows the required format.
- [x] Acceptance criteria are checked and evidenced.
- [x] Validation and usability tests pass.
- [x] Peer review complete.
- [ ] Card moved to Done during demo.

## US05

**Card title:** US05 | View digital load summary | Must | 5 SP | Sprint 2 | Owner: Rui

```text
Epic: E3 Summary and Reflection
User story: As a first-year student, I want to view a simple digital load summary, so that I can recognise patterns without interpreting raw data.
Persona/user type: First-year student
MoSCoW: Must Have
Story points and rationale: 5 SP. Requires calculation, UI display, empty state and non-clinical wording review.
Sprint: Sprint 2
Owner: Rui
A1 traceability: D2 summary/reflection; A1 WBS 3.2.2.2, 3.2.2.3; A1 quality QO1/QO4.
Dependencies: US03; sample saved entries; summary wording.
Progress: 80% at demo start.
Blocker status: Needs Review, not blocked.
Definition of Done: Summary calculation, empty state, plain-language display, performance check and safety wording review complete.
Demo notes: Rui presents US05 and moves it from In Progress to Review / AC Check because functional work is complete but final AC/language verification remains.
```

Acceptance Criteria:

- [x] AC1 [F]: Given the student has saved entries, when they open the summary screen, then the system displays a recent digital-load summary using the approved fields.
- [x] AC2 [F]: Given the student has no saved entries, when they open the summary screen, then an empty state explains that no summary is available and links back to tracking.
- [x] AC3 [U]: Given the summary is displayed, when a first-year student reads it, then it uses plain language and avoids requiring interpretation of raw data tables.
- [x] AC4 [P/Q]: Given sample entries are used, when the summary is calculated, then displayed totals, averages or categories reconcile with the source entries and load within 3 seconds.
- [ ] AC5 [S]: Given the summary appears, when content is inspected, then it contains no diagnosis, clinical label, risk score or therapy advice.

Definition of Done:

- [ ] Acceptance criteria are all checked.
- [ ] Safe wording review complete.
- [ ] Summary output reconciled with test entries.
- [ ] Peer review complete.
- [ ] Card is in Done.

## US06

**Card title:** US06 | Display guided reflection prompts | Should | 3 SP | Sprint 2 | Owner: Wenlang

```text
Epic: E3 Summary and Reflection
User story: As a first-year student, I want guided reflection prompts, so that I can think about my workload and next steps.
Persona/user type: First-year student
MoSCoW: Should Have
Story points and rationale: 3 SP. Small content-driven workflow, but dependent on safe wording approval.
Sprint: Sprint 2
Owner: Wenlang
A1 traceability: D2 reflection; A1 WBS 3.2.2.2; A1 Risk R06 ethics/content.
Dependencies: US05; Student Services/privacy wording review.
Progress: 40% at demo start.
Blocker status: Blocked.
Definition of Done: Prompt logic works; skip path works; safe wording approved; wording trace logged.
Demo notes: Wenlang presents US06, keeps it in Blocked, and adds blocker owner/action/due time.
```

Acceptance Criteria:

- [x] AC1 [F]: Given a summary is available, when the reflection area loads, then it displays 2-3 prompts relevant to the student's summary state.
- [x] AC2 [F/S]: Given a student does not want to answer, when they choose skip, then the system allows them to continue without penalty or staff notification.
- [ ] AC3 [U]: Given prompts are displayed, when a first-year student reads them, then they use supportive non-judgemental wording and avoid blame.
- [ ] AC4 [S]: Given prompts are ready for review, when Student Services/privacy review is pending, then the card remains Blocked and prompts are not released.
- [ ] AC5 [P/Q]: Given prompt text is updated, when the card enters Review / AC Check, then the final wording is logged against the story for traceability.

Definition of Done:

- [ ] All acceptance criteria checked.
- [ ] Safe wording approval recorded.
- [ ] Blocker resolved or escalated.
- [ ] Peer review complete.
- [ ] Card moved out of Blocked.

Blocker comment for demo:

```text
Blocker recorded: Reflection prompts need safe wording approval from Student Services/privacy reviewer before release.
Owner: Wenlang
Action: Send revised prompt wording and request same-day review.
Due: Sprint 2 Day 4, 12:00 pm
Impact: US06 and language consistency for US07.
Escalation: Rui to escalate to Product Owner proxy if no response by Day 4.
```

## US07

**Card title:** US07 | Generate rules-based support guidance | Must | 8 SP | Sprint 2 | Owner: Yude

```text
Epic: E4 Rules-Based Guidance
User story: As a first-year student, I want rules-based support guidance based on my self-tracking pattern, so that I can find relevant Monash support pathways.
Persona/user type: First-year student
MoSCoW: Must Have
Story points and rationale: 8 SP. Highest complexity due to rules matrix, safe wording, service catalogue and privacy sensitivity.
Sprint: Sprint 2
Owner: Yude
A1 traceability: D3 rules-based guidance/referral; A1 WBS 2.2.1, 2.2.2, 3.2.1.4; A1 Risk R07 service alignment.
Dependencies: US03, US05; approved rules matrix; support service catalogue.
Progress: 40% at demo start; update to 60% during demo.
Blocker status: At Risk, not Blocked.
Definition of Done: First rules path, explanation wording, approved service categories, performance check and unmapped pattern handling complete.
Demo notes: Yude keeps US07 in In Progress and updates progress from 40% to 60% because first rules logic path is implemented but service catalogue validation remains.
```

Acceptance Criteria:

- [x] AC1 [F]: Given saved tracking patterns exist, when the rules engine runs, then it maps the pattern to an approved guidance category such as study planning, wellbeing support, technical support or urgent help information.
- [x] AC2 [F]: Given a guidance category is matched, when the student opens guidance, then the screen shows a plain-language reason linked to the student's self-tracking pattern.
- [x] AC3 [U/S]: Given guidance is displayed, when the student reads it, then each card includes a clear next step and states that the guidance is not a diagnosis.
- [ ] AC4 [S]: Given the rule matrix is reviewed, when guidance is generated, then only approved Monash support service categories and safe wording are used.
- [ ] AC5 [P/Q]: Given the pilot test dataset is used, when guidance is requested, then the rule response appears within 3 seconds and no unmapped pattern fails silently.

Definition of Done:

- [ ] All acceptance criteria checked.
- [ ] Catalogue validation complete.
- [ ] Rule matrix trace recorded.
- [ ] Peer review complete.
- [ ] Card in Done.

## US08

**Card title:** US08 | Open support service details | Should | 3 SP | Sprint 2 | Owner: Wenlang

```text
Epic: E4 Rules-Based Guidance
User story: As a first-year student, I want to open support service details from the guidance screen, so that I can decide whether the service is relevant.
Persona/user type: First-year student
MoSCoW: Should Have
Story points and rationale: 3 SP. Simple navigation/content story once catalogue is approved.
Sprint: Sprint 2
Owner: Wenlang
A1 traceability: D3 referral flow; A1 WBS 2.2.1, 2.3.2, 3.2.1.4.
Dependencies: US07; current Monash support service details.
Progress: 0% at demo start.
Blocker status: None, but dependent on US07 catalogue validation.
Definition of Done: Service details open correctly; approved details shown; links verified; performance check passed.
Demo notes: In Sprint Backlog / To Do during demo to show remaining Sprint 2 scope.
```

Acceptance Criteria:

- [ ] AC1 [F]: Given a guidance card is visible, when the student selects service details, then the relevant support service detail view opens.
- [ ] AC2 [F]: Given details are displayed, when the student reviews them, then they see service purpose, access method, contact or booking path and availability summary where approved.
- [ ] AC3 [U]: Given an external service link is used, when the student selects it, then the destination is clearly labelled and opens without losing the MindFlow context.
- [ ] AC4 [S/Q]: Given service details are checked, when the card enters Review / AC Check, then all links route only to approved current Monash service categories.
- [ ] AC5 [P/Q]: Given the service detail page is opened in the pilot environment, when content loads, then key details appear within 3 seconds.

Definition of Done:

- [ ] All acceptance criteria checked.
- [ ] Service links verified.
- [ ] Catalogue approval recorded.
- [ ] Peer review complete.
- [ ] Card in Done.

## US09

**Card title:** US09 | Avoid clinical labels in guidance | Must | 5 SP | Sprint 3 | Owner: Wenlang

```text
Epic: E5 Safe Messaging and Boundaries
User story: As a first-year student, I want guidance messages to avoid clinical labels, so that I do not feel diagnosed or judged by the system.
Persona/user type: First-year student
MoSCoW: Must Have
Story points and rationale: 5 SP. Moderate review effort because all guidance content must pass non-clinical boundary checks.
Sprint: Sprint 3
Owner: Wenlang
A1 traceability: D4 safe messaging; A1 WBS 2.4.2, 4.1.4; A1 Risk R06.
Dependencies: US06, US07; Student Services content checklist.
Progress: 0%.
Blocker status: Not started.
Definition of Done: All visible summary/guidance wording passes safe messaging checklist and Student Services review.
Demo notes: Product Backlog during Sprint 2 Day 3.
```

Acceptance Criteria:

- [ ] AC1 [F/S]: Given guidance or summary wording is added, when content is scanned against the safe messaging checklist, then banned diagnostic or judgemental labels are flagged for revision.
- [ ] AC2 [F]: Given a flagged message exists, when a safe alternative is approved, then the approved non-clinical wording replaces the flagged wording.
- [ ] AC3 [U]: Given a student reads guidance, when wording is displayed, then it uses supportive language that avoids blame, judgement or implied failure.
- [ ] AC4 [S]: Given the story is moved to Done, when evidence is inspected, then Student Services approval of non-clinical wording is recorded.
- [ ] AC5 [P/Q]: Given content is updated, when the review checklist is rerun, then all release-visible guidance messages pass the safe messaging check.

Definition of Done:

- [ ] All AC checked.
- [ ] Safe messaging approval recorded.
- [ ] Content review log attached.
- [ ] Peer review complete.
- [ ] Card in Done.

## US10

**Card title:** US10 | Show urgent help information | Must | 3 SP | Sprint 3 | Owner: Rui

```text
Epic: E5 Safe Messaging and Boundaries
User story: As a first-year student, I want urgent help information shown when I indicate immediate distress, so that I know where to seek human support.
Persona/user type: First-year student
MoSCoW: Must Have
Story points and rationale: 3 SP. Focused display rule, but safety wording and visibility testing required.
Sprint: Sprint 3
Owner: Rui
A1 traceability: D4 safe messaging/escalation boundaries; A1 WBS 2.4.2, 4.1.4.
Dependencies: Urgent help wording approved; US07 rules trigger.
Progress: 0%.
Blocker status: Not started.
Definition of Done: Urgent help trigger and panel are tested, approved and clearly non-clinical.
Demo notes: Product Backlog during Sprint 2 Day 3.
```

Acceptance Criteria:

- [ ] AC1 [F/S]: Given a student indicates immediate distress through an approved trigger, when the trigger is detected, then urgent help information is shown immediately.
- [ ] AC2 [F]: Given urgent help information is shown, when the panel appears, then it includes human support pathways and emergency contact wording approved for Monash context.
- [ ] AC3 [U]: Given the urgent help panel appears on mobile, when the student views it, then the information is prominent, short and readable without scrolling through unrelated guidance first.
- [ ] AC4 [S]: Given urgent help content is inspected, when the wording is reviewed, then it states MindFlow is not an emergency service and does not attempt therapy or clinical triage.
- [ ] AC5 [P/Q]: Given scripted trigger cases are tested, when each case runs, then the urgent help panel appears consistently without delaying the rest of the page.

Definition of Done:

- [ ] All AC checked.
- [ ] Safety wording approved.
- [ ] Trigger cases tested.
- [ ] Peer review complete.
- [ ] Card in Done.

## US11

**Card title:** US11 | Make tracking and guidance accessible | Should | 5 SP | Sprint 3 | Owner: Xinzi

```text
Epic: E6 Accessibility and Usability
User story: As a first-year student using mobile or assistive technology, I want the tracking and guidance screens to be accessible, so that I can use the pilot without avoidable barriers.
Persona/user type: First-year student using mobile or assistive technology
MoSCoW: Should Have
Story points and rationale: 5 SP. Moderate cross-screen accessibility and responsive testing.
Sprint: Sprint 3
Owner: Xinzi
A1 traceability: D1-D3 UX/accessibility; A1 WBS 2.3.3, 4.1.3; A1 quality QO2.
Dependencies: US03, US05, US07 screens stable enough for review.
Progress: 0%.
Blocker status: Not started.
Definition of Done: No critical WCAG 2.1 AA issue remains open for the pilot core flow.
Demo notes: Product Backlog during Sprint 2 Day 3.
```

Acceptance Criteria:

- [ ] AC1 [F]: Given a keyboard-only user opens tracking or guidance, when they navigate the page, then all inputs, links and actions are reachable in logical order.
- [ ] AC2 [F]: Given a screen reader is used, when labels and headings are read, then form fields, validation messages and guidance sections have meaningful accessible names.
- [ ] AC3 [U]: Given the screens are viewed on mobile, when the core flow is completed, then text, controls and guidance cards fit without horizontal scrolling.
- [ ] AC4 [P/Q]: Given the accessibility checklist is run, when the story moves to Review / AC Check, then no critical WCAG 2.1 AA issue remains open.
- [ ] AC5 [Q]: Given a pilot tester using assistive technology completes the core flow, when feedback is recorded, then no blocker prevents tracking, summary or guidance completion.

Definition of Done:

- [ ] All AC checked.
- [ ] Accessibility checklist complete.
- [ ] Mobile review complete.
- [ ] Peer review complete.
- [ ] Card in Done.

## US12

**Card title:** US12 | Show tracking progress indicator | Could | 3 SP | Sprint 3 | Owner: Xinzi

```text
Epic: E6 Accessibility and Usability
User story: As a first-year student, I want a clear progress indicator while completing tracking, so that I know how much effort remains.
Persona/user type: First-year student
MoSCoW: Could Have
Story points and rationale: 3 SP. Small UI enhancement with limited dependency, useful for adoption but deferrable.
Sprint: Sprint 3
Owner: Xinzi
A1 traceability: D1-D3 UX/accessibility; A1 WBS 2.3.3; A1 Risk R02.
Dependencies: US03 form structure.
Progress: 0%.
Blocker status: Not started.
Definition of Done: Indicator is accurate, readable, stable on mobile and accessible as text.
Demo notes: Product Backlog during Sprint 2 Day 3.
```

Acceptance Criteria:

- [ ] AC1 [F]: Given the student starts the tracking form, when the first step is shown, then a progress indicator displays the current step and total steps.
- [ ] AC2 [F]: Given the student moves between steps, when a step is completed or revisited, then the indicator updates accurately.
- [ ] AC3 [U]: Given the student reads the indicator, when they assess remaining effort, then the wording makes the remaining steps clear without technical terms.
- [ ] AC4 [P/Q]: Given the indicator updates on mobile, when the step changes, then layout does not visibly shift fields or action buttons.
- [ ] AC5 [U/Q]: Given assistive technology reads the form, when the step changes, then the current step status is available as text.

Definition of Done:

- [ ] All AC checked.
- [ ] Mobile behaviour reviewed.
- [ ] Accessible text checked.
- [ ] Peer review complete.
- [ ] Card in Done.

## US13

**Card title:** US13 | Rate usefulness of summary and guidance | Should | 3 SP | Sprint 4 | Owner: Xinzi

```text
Epic: E7 Pilot Feedback and Evaluation
User story: As a first-year student, I want to rate whether the summary and guidance were useful, so that the pilot team can improve the feature.
Persona/user type: First-year student
MoSCoW: Should Have
Story points and rationale: 3 SP. Simple feedback workflow with privacy separation requirement.
Sprint: Sprint 4
Owner: Xinzi
A1 traceability: D5 limited evaluation; A1 WBS 2.5.3, 3.3.2, 6.1.2; A1 Risk R09.
Dependencies: US05, US07; approved feedback wording.
Progress: 0%.
Blocker status: Not started.
Definition of Done: Rating and skip paths work; feedback wording is non-clinical; de-identification rule applied.
Demo notes: Product Backlog during Sprint 2 Day 3.
```

Acceptance Criteria:

- [ ] AC1 [F]: Given a student has viewed summary and guidance, when they reach the feedback prompt, then they can rate usefulness using an approved scale and optional comment.
- [ ] AC2 [F/S]: Given the student does not want to provide feedback, when they skip, then the system records no rating and does not block continued use.
- [ ] AC3 [U]: Given the rating prompt is displayed, when the student reads it, then the wording explains feedback is for pilot improvement and is not a wellbeing assessment.
- [ ] AC4 [S]: Given feedback is stored for evaluation, when records are prepared for reporting, then ratings are separated from direct student identity according to the approved de-identification rule.
- [ ] AC5 [P/Q]: Given feedback is submitted, when the pilot environment processes it, then confirmation appears within 3 seconds.

Definition of Done:

- [ ] All AC checked.
- [ ] Privacy separation checked.
- [ ] Feedback wording approved.
- [ ] Peer review complete.
- [ ] Card in Done.

## US14

**Card title:** US14 | View aggregated pilot metrics | Should | 5 SP | Sprint 4 | Owner: Rui

```text
Epic: E7 Pilot Feedback and Evaluation
User story: As the Product Owner, I want to view aggregated, non-identifiable pilot metrics, so that the team can evaluate whether the feature supports student engagement.
Persona/user type: Product Owner proxy
MoSCoW: Should Have
Story points and rationale: 5 SP. Moderate aggregation, de-identification and reporting accuracy checks.
Sprint: Sprint 4
Owner: Rui
A1 traceability: D5 aggregated reporting/evaluation; A1 WBS 2.5.3, 3.3.2, 6.2.2; A1 quality QO5.
Dependencies: US03, US07, US13; de-identification rule.
Progress: 0%.
Blocker status: Not started.
Definition of Done: Aggregated metrics are accurate, readable and do not expose individual student-level data.
Demo notes: Product Backlog during Sprint 2 Day 3.
```

Acceptance Criteria:

- [ ] AC1 [F]: Given the Product Owner opens pilot metrics, when the page loads, then it shows aggregated counts for participation, entries, guidance categories and usefulness ratings.
- [ ] AC2 [F/S]: Given filters are used, when the Product Owner changes cohort or date range, then results remain aggregated and do not expose individual records.
- [ ] AC3 [U]: Given the Product Owner reads the dashboard, when metrics are displayed, then labels explain what each pilot metric means in plain language.
- [ ] AC4 [S]: Given a small group has fewer than five participants, when aggregated metrics are displayed or exported, then the output suppresses or combines values to reduce re-identification risk.
- [ ] AC5 [P/Q]: Given sample source data is used, when export is generated, then exported totals reconcile with approved test data and export activity is logged.

Definition of Done:

- [ ] All AC checked.
- [ ] De-identification check complete.
- [ ] Export/sample reconciliation complete.
- [ ] Peer review complete.
- [ ] Card in Done.

## US15

**Card title:** US15 | Show acceptance evidence | Must | 3 SP | Sprint 4 | Owner: Yude

```text
Epic: E8 Release Readiness and Learning Loop
User story: As a Product Owner, I want to see which stories meet their acceptance criteria, so that sprint review decisions are evidence-based.
Persona/user type: Product Owner proxy
MoSCoW: Must Have
Story points and rationale: 3 SP. Simple release-readiness evidence story; essential for governance and assessment traceability.
Sprint: Sprint 4
Owner: Yude
A1 traceability: A1 quality plan QO1/QO5; WBS 3.4.3, 5.1.1, 6.2.5.
Dependencies: All stories have AC checklists and peer review evidence.
Progress: 0%.
Blocker status: Not started.
Definition of Done: Acceptance evidence is visible, complete and safe to show in Sprint Review.
Demo notes: Product Backlog during Sprint 2 Day 3. Justification: this is a pilot release-readiness story, not an assignment task.
```

Acceptance Criteria:

- [ ] AC1 [F]: Given a story is in Review / AC Check, when the Product Owner opens it, then they can see each acceptance criterion and its checked/unchecked status.
- [ ] AC2 [F]: Given a story is proposed for Done, when AC evidence is incomplete, then the reviewer records the missing criterion and the card stays out of Done.
- [ ] AC3 [U]: Given a sprint review is underway, when the Product Owner checks a card, then the acceptance status can be understood without opening a separate report document.
- [ ] AC4 [P/Q]: Given a card is moved to Done, when the Definition of Done is inspected, then AC completion, peer review and owner confirmation are recorded.
- [ ] AC5 [S]: Given acceptance evidence is shown, when screenshots or comments are used, then no identifiable student-level data is exposed.

Definition of Done:

- [ ] All AC checked.
- [ ] Evidence format applied to all Sprint 4 release candidates.
- [ ] No PII exposed.
- [ ] Peer review complete.
- [ ] Card in Done.

## US16

**Card title:** US16 | Record blockers and decisions | Must | 3 SP | Sprint 4 | Owner: Rui

```text
Epic: E8 Release Readiness and Learning Loop
User story: As a Scrum team member, I want blockers and decisions recorded against each story, so that sprint planning remains transparent and traceable.
Persona/user type: Scrum team member
MoSCoW: Must Have
Story points and rationale: 3 SP. Small workflow/process story but critical to Agile execution and board/report consistency.
Sprint: Sprint 4
Owner: Rui
A1 traceability: A1 communication/risk control; WBS 1.3.6, 3.4.5, 6.2.5.
Dependencies: Stand-up discipline; Trello checklist/comment convention.
Progress: 0%.
Blocker status: Not started.
Definition of Done: Blockers and sprint decisions are visible, owner-assigned, time-bound and privacy-safe.
Demo notes: Product Backlog during Sprint 2 Day 3. Justification: this supports transparent Agile execution and release governance for the pilot.
```

Acceptance Criteria:

- [ ] AC1 [F]: Given a story is blocked, when the team records the blocker, then the card includes blocker reason, owner, action, due time and escalation path.
- [ ] AC2 [F]: Given a decision affects scope or sprint plan, when the decision is made, then it is recorded on the relevant card with date and decision owner.
- [ ] AC3 [U]: Given the Scrum Master scans the board, when blockers are present, then the Blocked list and labels make impediments visible without opening every card.
- [ ] AC4 [P/Q]: Given a blocker remains unresolved for 24 hours or threatens the Sprint Objective, when the next stand-up occurs, then the Scrum Master escalates or re-plans scope.
- [ ] AC5 [S]: Given a blocker involves sensitive privacy or wellbeing context, when it is written on the card, then it uses non-identifiable wording only.

Definition of Done:

- [ ] All AC checked.
- [ ] Blocker/decision format used consistently.
- [ ] Escalation rule tested in stand-up simulation.
- [ ] Peer review complete.
- [ ] Card in Done.
