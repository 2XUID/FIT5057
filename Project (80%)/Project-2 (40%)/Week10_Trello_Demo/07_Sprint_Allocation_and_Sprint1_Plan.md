# Sprint Allocation and Sprint 1 Plan

Tutor clarification applied: the sprint allocation below explains the **16-story Week 10 Trello demonstration sample** used for 3.1.1. The written Task 3.3.4 product backlog is expanded to **32 stories** in `13_Written_Submission_32Story_Backlog_Addendum.md`. US17-US32 are written-backlog refinement items and are not added to the Week 10 demo board unless the tutor asks to see the complete written backlog.

## Four-Sprint Allocation

| Sprint | Sprint objective | Selected stories | Total SP | Rationale | Dependencies | Risks and mitigation | A1 references |
|---|---|---|---:|---|---|---|---|
| Sprint 1 | Establish safe participation and valid digital-load data capture. | US01, US02, US03, US04 | 16 | Consent and valid input are prerequisites for all later summary and guidance work. | Privacy summary, consent/withdrawal rules, approved input fields, test environment. | Privacy trust risk mitigated by explicit opt-in and withdrawal; validation reduces poor data quality. | A1 D1, D4; A1 Risk R01; A1 WBS 2.4.1, 3.1.3, 3.2.1.2, 3.2.1.3 |
| Sprint 2 | Deliver a visible end-to-end student value path from saved entry to summary and first guidance. | US05, US06, US07, US08 | 19 | Sprint 2 creates the demonstrable vertical slice from saved data to summary and rules-based support guidance. | Sprint 1 data capture, rules matrix, support catalogue, safe wording review. | Sprint slightly exceeds target; US06/US08 can be reduced if US07 or wording approval is delayed. | A1 D2, D3; A1 Risk R06/R07; A1 WBS 2.2.1, 2.2.2, 3.2.1.4, 3.2.2.2 |
| Sprint 3 | Strengthen safe messaging, urgent-help routing, accessibility and usability before pilot release. | US09, US10, US11, US12 | 16 | Safety, accessibility and trust risks must be reduced before release. | Sprint 2 guidance flow, urgent help wording, accessibility checklist. | Clinical-language risk mitigated by safe messaging checklist; adoption risk mitigated by mobile/accessibility improvement. | A1 D4; A1 Risk R02/R06; A1 WBS 2.3.3, 2.4.2, 4.1.3, 4.1.4 |
| Sprint 4 | Prepare pilot evaluation, acceptance evidence, blocker transparency and release readiness. | US13, US14, US15, US16 | 14 | Lower load allows defect fixes, final review and evidence consolidation. | Completed student flow, de-identification rule, AC evidence, blocker log discipline. | Reporting privacy risk mitigated by aggregated metrics only and small-group suppression. | A1 D5 limited; A1 quality QO1/QO5; A1 WBS 3.3.2, 5.1.1, 6.2.5 |

## Release 1 Vertical Slice

Release 1 is the minimum pilot slice a real student could test:

1. Student reads what MindFlow collects.
2. Student opts in.
3. Student records a digital-load entry.
4. Student receives validation if the entry is invalid.
5. Student sees a plain-language summary.
6. Student receives first rules-based, non-clinical support guidance.

Sprint 1 provides the foundation. Sprint 2 makes the vertical slice visible.

## Sprint 1 Detailed Plan

### Sprint 1 Goal

Establish safe participation and valid digital-load data capture so that later summary and guidance stories have consent-bound, usable and reliable input data.

### Sprint 1 Stories

| Story | Owner | Priority | SP | Sprint 1 outcome |
|---|---|---|---:|---|
| US01 | Rui | Must Have | 3 | Student understands pilot data collection and non-clinical boundary. |
| US02 | Rui | Must Have | 5 | Student can opt in and withdraw/change preference. |
| US03 | Yude | Must Have | 5 | Student can submit daily digital-load entry. |
| US04 | Xinzi | Must Have | 3 | Student receives clear validation messages for missing/inconsistent input. |

Total: **16 SP**, within the target 16-18 SP capacity.

### Sprint 1 Deliverables

- Consent and safe onboarding screen.
- Participation preference/withdrawal flow.
- Daily digital-load tracking form.
- Entry save confirmation and own-history visibility.
- Validation messages for missing and inconsistent input.
- Sprint 1 AC evidence checklist in Trello.

### Sprint 1 Dependencies

| Dependency | Reason |
|---|---|
| Approved privacy summary | Required before US01 and US02 can be Done. |
| Consent and withdrawal rule | Required for opt-in and preference change behaviour. |
| Approved input fields | Required before US03 and US04 can be completed. |
| Pilot test environment | Required for save, validation and performance checks. |
| A1 governance boundary | Required because MindFlow must remain opt-in and non-clinical. |

### Sprint 1 Risks and Mitigation

| Risk | Source | Mitigation |
|---|---|---|
| Students do not trust data collection. | A1 Risk R01 Privacy Trust | Use plain-language consent, transparent data-use explanation and withdrawal control. |
| Form captures poor quality input. | A1 quality QO1/QO2 | Apply validation messages and keep entered valid fields visible after errors. |
| Scope expands into full wellbeing system. | A1 exclusions and A2 pilot constraint | Keep only consent/data entry in Sprint 1; no diagnosis, staff dashboards or full reporting. |
| Accessibility issues affect early use. | A1 quality QO2 | Basic mobile and form usability checks now; broader accessibility hardening in Sprint 3. |

## Definition of Ready

A story may enter a sprint only when:

1. The story is written in the standard format: "As a..., I want..., so that...".
2. The story is scoped to the selected pilot feature.
3. Acceptance criteria are drafted and testable.
4. MoSCoW priority is assigned.
5. Story points are assigned using the Fibonacci scale.
6. Owner is named.
7. Dependencies and A1 traceability are identified.
8. Privacy/safety implications are noted where relevant.

## Sprint 1 Definition of Done

A Sprint 1 story is Done only when:

1. All acceptance criteria are checked and evidenced in Trello.
2. The story remains inside the bounded pilot scope.
3. Privacy, consent and non-clinical wording checks are complete where relevant.
4. Required test evidence is recorded, including usability or performance expectations.
5. The owner and at least one peer reviewer confirm the card.
6. No unresolved blocker remains on the card.
7. The card is moved to `Done` only after `Review / AC Check`.

## Sprint 1 Review Evidence

| Story | Evidence to show |
|---|---|
| US01 | Onboarding copy showing purpose, data types, retention summary, optional participation and non-clinical boundary. |
| US02 | Opt-in and withdrawal/preference setting flow with timestamp/audit evidence. |
| US03 | Completed tracking form submission, save confirmation and own-history example using test data. |
| US04 | Missing-field and inconsistent-input validation states with preserved valid data. |

### Sprint 1 Review Participants

- Rui as Scrum Master / coordination lead.
- Wenlang as Product Owner proxy / stakeholder and safe messaging liaison.
- Yude as technical and requirements lead.
- Xinzi as QA and documentation lead.
- Product Sponsor or proxy, referencing A1 Stakeholder Register S1.
- Student Wellbeing Service Owner or proxy, referencing A1 Stakeholder Register S4, if safe wording is discussed.
- Privacy/Data Governance Officer or proxy, referencing A1 Stakeholder Register S6, if consent wording is reviewed.

### Hypothetical Sprint 1 Retrospective

| Keep / Stop / Start | Decision | Reason |
|---|---|---|
| Keep | Keep AC-first review before moving cards to Done. | It aligns with Week 7 quality logic and prevented vague completion claims. |
| Stop | Stop treating privacy wording as a late copy edit. | Consent wording is a release gate for this pilot and affects US01-US02 directly. |
| Start | Start recording blocker owner/action/due time on every blocked or at-risk card. | This prepares the team for Sprint 2 dependencies on safe wording and service catalogue validation. |

## End-of-Sprint 1 Stakeholder Update Draft

To: Product Owner proxy, Monash University  
From: Team 0610  
Subject: Sprint 1 update - MindFlow digital load self-tracking pilot

Sprint 1 delivered the foundation for safe student participation and valid digital-load entry. A first-year student can now read what the pilot collects, confirm that participation is optional and non-clinical, opt in, change participation preference, and submit a daily digital-load entry using the approved form. The form also displays clear validation messages when required fields are missing or inconsistent.

Nothing from Sprint 1 was deliberately left incomplete. Broader accessibility hardening and safe guidance wording are planned for later sprints because they depend on the summary and guidance screens being available.

Sprint 2 will use the saved entry to create a plain-language digital-load summary and first rules-based guidance to approved Monash support pathways. The main risk is safe wording approval for reflection prompts and guidance content, which relates to the A1 ethics/content risk. The team will manage this by keeping wording-dependent cards visible in Trello and recording blocker owners and due times.
