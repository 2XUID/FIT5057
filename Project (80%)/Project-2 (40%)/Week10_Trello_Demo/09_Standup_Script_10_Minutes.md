# Week 10 Stand-Up Demonstration Script - 8 Minutes

### 0:00-0:45 Rui - Opening

Good morning. We are Team 0610, working on MindFlow Digital Load Tracker. For stage, we are not demonstrating the part system. Our pilot feature is digital load self-tracking and rules-based support guidance for first-year students.

This is Sprint 2, Day 3 of a 10-day sprint. The Sprint Objective is to deliver a testable path from saved entry to plain-language summary and first rules-based guidance, while keeping messaging non-clinical and consent-bound.

### 0:45-2:35 Rui - US05

**Rui:** I will start with US05: "As a first-year student, I want to view a simple digital load summary, so that I can recognise patterns without interpreting raw data."

This is a Must Have story, 5 story points, owned by me in Sprint 2. It is in Sprint 2 because Sprint 1 already completed consent and data entry, so the next value step is turning saved entries into a student-readable summary.

Since the last stand-up, I completed the summary display for saved entries and the empty state for students who have not entered data yet. Four acceptance criteria are checked: the summary appears, the empty state appears, the wording is plain language, and the calculation reconciles with sample entries within the performance target.

Today I am moving this card from In Progress to Review / AC Check. The reason is that the functional work is ready, but the last acceptance criterion is the safe wording check. It must confirm that the summary contains no diagnosis, clinical label, risk score or therapy advice.

I do not have a blocker, but I am marking it as Needs Review because it should not go to Done until the language review is complete.

**Rui moves US05 from In Progress to Review / AC Check.**

**Rui:** Before we move on, this shows our quality control rule: functional completion is not enough for Done. The card must pass acceptance criteria.

### 2:35-4:25 Wenlang - US06

**Rui:** Wenlang, Could you give your update on US06 please. What you are doing today and the blocker.

**Wenlang:** Thanks. My card is US06: "As a first-year student, I want guided reflection prompts, so that I can think about my workload and next steps."

This is a Should Have story, 3 story points, owned by me in Sprint 2. It supports the summary story by helping students reflect without receiving clinical advice.

Since the last stand-up, I drafted the prompt logic and the skip path. Two acceptance criteria are checked: the system can show 2-3 prompts when a summary is available, and the student can skip without penalty or staff notification.

Today I will revise the wording so the prompts are supportive and non-judgemental. The blocker is that the wording still needs safe messaging approval from Student Services or the privacy reviewer. Because of that, I am keeping this card in Blocked. Moving it forward now would be unsafe and would not satisfy our A1 ethics/content risk control.

**Rui:** Thanks. I will record that blocker action on the card now.

**Rui adds or reads the US06 blocker comment:**

Blocker recorded: Reflection prompts need safe wording approval from Student Services/privacy reviewer before release. Owner: Wenlang. Action: send revised prompt wording and request same-day review. Due: Sprint 2 Day 4, 12:00 pm. Impact: US06 and language consistency for US07. Escalation: Rui to escalate to Product Owner proxy if no response by Day 4.

**Rui:** That dependency affects US07 as well, so I will link the blocker to both cards in our comments after this meeting. Wenlang, could you send the revised wording today before 3 pm.

**Wenlang:** Confirmed. I will send it today and update the card when review feedback arrives.

### 6:15-8:05 Xinzi - US04

**Rui:** Xinzi, Could you please update US04. This is a Sprint 1 card currently in Review / AC Check.

**Xinzi:** My card is US04: "As a first-year student, I want validation messages when my input is missing or inconsistent, so that I can correct errors without confusion."

It is a Must Have story, 3 story points, owned by me in Sprint 1. It is still visible in this Sprint 2 board because it was waiting for final acceptance criteria confirmation before being moved to Done.

Since the last stand-up, I completed the peer review and checked all five acceptance criteria. Missing required fields are blocked, inconsistent values show specific error messages, the error appears beside the invalid field, valid input is preserved after validation failure, and the message does not expose other students' data or internal rule details.

Today I will record the final review result and move the card to Done. There is no blocker. This movement is justified because all acceptance criteria and the Definition of Done are complete.

**Xinzi moves US04 from Review / AC Check to Done.**

**Rui:** Thanks.

### 8:05-9:30 Rui - Closure

**Rui:** I will close the stand-up with the sprint position.

Today we moved US05 from In Progress to Review / AC Check because the summary function is ready but still needs safe wording verification. US04 moved from Review / AC Check to Done because all validation acceptance criteria are complete and peer reviewed. US06 remains Blocked, with Wenlang assigned to obtain safe wording approval by Sprint 2 Day 4 at 12:00 pm. US07 remains In Progress and has moved from 40% to 60% progress, but it stays At Risk until service catalogue validation is complete.

The main sprint decision is that we protect the vertical slice by prioritising US05 and US07. US06 and US08 are important, but if approval delays continue, they are the first candidates for reduction because Sprint 2 is slightly above capacity at 19 story points.

The next 24-hour plan is: I need the reflection prompt wording for review, I complete the US05 language review request, and Xinzi checks that this 16-story board remains a consistent representative sample of the 32-story written Task 3.3.4 backlog.

This keeps the sprint scope controlled.

### 9:30-10:00 Buffer

If the tutor asks a quick question, Rui answers from the board:

**Rui:** The blocker is on US06 because safe wording approval is external to the development team. We have recorded the owner, action, due time and escalation path directly on the Trello card. We have not moved it forward because that would break our acceptance criteria and A1 safety boundary.

## Backup Short Version If The Tutor Cuts Time

**Rui opening, 20 seconds:** We are Team 0610. This is Sprint 2 Day 3 for one pilot feature only: digital load self-tracking and rules-based support guidance for first-year students. Our Sprint Objective is to move from saved entry to summary and first non-clinical guidance. The board shows Product Backlog, Sprint Backlog, In Progress, Blocked, Review / AC Check and Done.

**Rui, US05, 40 seconds:** US05 is a Must Have, 5 SP summary card. Since yesterday, summary display and empty state are complete. Four AC are checked. I am moving it from In Progress to Review / AC Check because safe wording still needs confirmation.

**Wenlang, US06, 40 seconds:** US06 is a Should Have, 3 SP reflection prompt card. Prompt logic and skip path are complete. The blocker is safe wording approval from Student Services/privacy reviewer, so the card stays Blocked. Owner is me, action is to send revised prompts today, due Sprint 2 Day 4 at noon.

**Yude, US07, 40 seconds:** US07 is a Must Have, 8 SP rules-based guidance card. AC1 and AC2 are complete, and I check AC3 now because the non-diagnosis next-step wording is ready. That updates progress from 40% to 60%. It stays In Progress because catalogue validation and fallback testing remain.

**Xinzi, US04, 40 seconds:** US04 is a Must Have, 3 SP validation card. All AC are checked and peer reviewed, including missing fields, inconsistent values, inline error messages, preserved input and no data leakage. I move it from Review / AC Check to Done.

**Rui closure, 40 seconds:** Movements today are US05 to Review, US04 to Done, US06 remains Blocked with action, and US07 remains In Progress at 60%. The next 24 hours focus on wording approval, catalogue validation and AC review. We keep scope controlled by protecting the vertical slice and not releasing clinical or unapproved guidance.
