# 16 Three-Member Interview Scenario Scripts

> Use this file for rehearsal only. Do not bring AI-generated notes into the live Week 11 interview.

## 使用方式

固定面试事实：

- Team 0610 has three attending speakers: Rui Qin, Wenlang Pan, and Xinzi Liu.
- Board truth: final A2 representative Scrum Board, Sprint 1 Day 3.
- Pilot feature: first-year student digital load check-in with immediate non-clinical reflection and rules-based support pathway guidance to existing Monash services.
- Sprint 1 goal: safe opt-in participation and valid first digital-load check-in.
- Capacity: 10 SP after risk reserve.
- Key blocked cards: `US-2.2 Optional context note` and `US-5.1 Rules-based support guidance`.
- Safety boundary: opt-in, non-clinical, student-facing, rules-based, aggregate-only sponsor evidence.

重要使用规则：

- 下面每个 scenario 先保留一个 Part A 5 分钟组件，用来练 tutor 只问 scenario 的情况。
- 真正 live interview 是 10 分钟，所以 rehearsal 必须使用后面的 `Full 10-Minute Interview Runs`：Part A scenario discussion 5 分钟，加 Part B board/project defence 5 分钟。
- 三个人都必须说话。不要让 Rui 一个人答完整场，也不要把 technical answer 留给已经不参加的成员。
- 英文引号内容是可以直接说的口语脚本。中文内容只用于理解和排练，不要在 interview 现场读。

## 三人通用开场

如果 tutor 一开始让你们介绍项目，Rui 先开 20 秒：

> "MindFlow is an opt-in first-year student pilot. Our selected A2 feature is a digital-load check-in that gives students immediate non-clinical reflection and rules-based guidance to existing Monash support pathways. Our board is the final Sprint 1 Day 3 board. It shows 16 representative stories from the 32-story backlog, with priority, story points, owners, acceptance progress, blockers, and A1 traceability."

中文解释：这句话先锁定项目边界和 board truth，避免 tutor 以为你们还在讲旧 Week 10 board。它也主动说明不是完整系统，而是一个 bounded pilot feature。

## Part A 总框架

每个 Part A scenario 都按这个顺序答：

1. Rui: 先判断问题性质，保护 Sprint Goal 和 Scrum process。
2. Wenlang: 讲 stakeholder value, MoSCoW, support pathway, product trade-off。
3. Xinzi: 讲 acceptance criteria, quality, privacy wording, Definition of Done。
4. Rui: 结尾总结 decision, board update, action owner。

20 秒团队暂停时，内部只做三件事：

- 这是什么问题：scope change, unclear requirement, team pressure, stakeholder conflict, technical constraint。
- 哪张 board card 受影响：优先引用 `US-2.2`, `US-5.1`, `US-2.1`, `US-6.1`。
- 安全边界是什么：不能诊断、不能 risk score、不能 individual staff dashboard。

## 10 分钟总时间模板

这个模板用于每一个 scenario。不要把前 5 分钟 Part A 当成整场 interview。

| Time | Speaker | What to do |
|---|---|---|
| 0:00-0:20 | Rui | Frame the scenario, name the Agile issue, state the Sprint 1 Day 3 board truth. |
| 0:20-1:25 | Wenlang | Explain stakeholder value, MoSCoW priority, scope impact, and product trade-off. |
| 1:25-2:30 | Xinzi | Explain acceptance criteria, Definition of Done, UX quality, privacy, and safe wording. |
| 2:30-4:20 | Rui, then others if needed | Select the action: defer, split, swap, spike, escalate, or refine backlog. |
| 4:20-5:00 | Rui | Close Part A with board update, action owner, risk, and follow-up. |
| 5:00-5:35 | Rui | Part B Q1: show board and sprint goal. |
| 5:35-6:15 | Wenlang | Part B Q2: defend priority, stakeholder value, or A1 link. |
| 6:15-6:55 | Xinzi | Part B Q3: defend card status, AC progress, DoD, or quality evidence. |
| 6:55-7:35 | Rui | Part B Q4: defend blocker, workflow movement, or capacity. |
| 7:35-8:15 | Wenlang | Part B Q5: defend trade-off, deferred item, or Release 1 boundary. |
| 8:15-8:55 | Xinzi | Part B Q6: ethical, privacy, or non-clinical safety answer. |
| 8:55-9:35 | Any member asked by tutor | Reflection: A1 predictive planning to A2 Agile execution. |
| 9:35-10:00 | Rui | Final concise close: decision, next check-in, and board update. |

中文解释：这个表就是你们三个人的安全节奏。Part A 不要超过 5 分钟；Part B 每个答案 30 到 40 秒，先说 board evidence，再说 Agile reasoning，最后补 A1 link。

---

# Scenario 1: Changing Requirement Mid-Sprint

## Scenario

Tutor says:

> "The sponsor asks you to add a staff-facing individual student trend dashboard immediately in the current sprint because they want earlier evidence of student wellbeing trends."

## 20 秒中文判断

这是 scope change 加 ethical/privacy conflict。不能说 "Agile welcomes change so we accept it"。必须把 stakeholder need 和 proposed solution 分开：sponsor 想要 evidence 是合理的，但 staff-facing individual dashboard 违反 A1 boundary。正确选择是 reject unsafe solution, offer aggregate alternative, update backlog, protect Sprint Goal。

## Part A 5 分钟英文团队脚本

### Rui

> "I would not accept that change automatically inside the sprint. The board shows we are in Sprint 1 Day 3, and the Sprint 1 goal is safe opt-in participation and a valid first digital-load check-in. A staff-facing individual trend dashboard is outside that goal and outside our privacy boundary. So first, I would stop and clarify the stakeholder need rather than accept the proposed solution."

### Wenlang

> "From a product value perspective, the sponsor's need is understandable. They want evidence that the pilot is useful. But the proposed solution is not safe for this pilot because our project is student-facing and aggregate-only for staff. I would offer an alternative: keep individual check-ins visible only to the student, and add aggregate adoption metrics through `US-7.1` or aggregate support pathway counts through `US-7.2` in a later sprint."

### Xinzi

> "From quality and ethics, the change would also fail our Definition of Done. We cannot mark a story Done if it creates privacy risk or changes the non-clinical boundary. It could make students feel monitored, which would damage trust and reduce honest participation. I would check acceptance criteria for any affected card and add explicit wording that staff reporting is aggregate-only."

### Rui close

> "Our decision would be: reject the individual dashboard as a solution, keep the underlying evidence need, and turn it into a backlog refinement item for aggregate pilot evidence. On the board, I would not move any Sprint 1 foundation card out just to force this change in. If the sponsor insists, we escalate the boundary decision and document the trade-off."

## 被打断时 25 秒短版

> "We would separate the sponsor need from the proposed solution. Earlier evidence is valid, but a staff-facing individual dashboard conflicts with our A1 boundary. We would keep Sprint 1 focused on consent, check-in, validation, and own-entry privacy, then refine an aggregate reporting story such as `US-7.1`. Agile welcomes change through transparent backlog trade-offs, not uncontrolled mid-sprint scope creep."

## 中文 HD 解释

这个答案 HD 的原因是它同时覆盖五件事：Agile change control, Sprint Goal, stakeholder value, ethical boundary, board action。它没有简单拒绝 sponsor，也没有盲目接受变化。它把 "需求" 和 "解决方案" 分开，这是 scenario interview 里很加分的判断。

---

# Scenario 2: Unclear Requirement

## Scenario

Tutor says:

> "Student Services says the wording should be supportive, but nobody agrees what supportive means."

## 20 秒中文判断

这是 unclear requirement 加 acceptance criteria 不清。应该用 spike/refinement，不应该继续 coding。关联卡：`US-2.2 Optional context note` 和 `US-5.1 Rules-based support guidance`。重点是把 subjective wording 转成 testable acceptance criteria。

## Part A 5 分钟英文团队脚本

### Rui

> "I would treat that as a readiness problem, not just a writing problem. If the team cannot define what supportive means, the story should not move to Done. On our board, `US-2.2` is already Blocked because optional text needs approved privacy wording, and `US-5.1` is Blocked because support guidance depends on approved service wording. That makes the uncertainty visible."

### Wenlang

> "I would ask Student Services to help define examples and non-examples. For example, supportive wording should be plain language, optional, non-judgemental, and linked to existing Monash services. Non-examples would be wording that sounds diagnostic, urgent without human review, or like the system is classifying the student. That gives us a shared product standard."

### Xinzi

> "Then I would turn that into acceptance criteria. For example: the message avoids clinical labels, the student can skip optional text, guidance uses approved service names only, and the wording passes peer review before Done. That way, quality is evidence-based rather than based on personal opinion."

### Rui close

> "The action is to keep the affected story in Blocked or To Do until the wording standard is agreed. If needed, we create a short spike or refinement task, but we do not hide the ambiguity by marking the card Done. The board remains the shared artefact for inspection and adaptation."

## 被打断时 25 秒短版

> "We would not continue as if the requirement was clear. We would convert 'supportive' into testable acceptance criteria: plain language, optional, non-judgemental, non-clinical, and linked only to approved Monash services. Until then, `US-2.2` or `US-5.1` stays Blocked because Done requires safe wording evidence."

## 中文 HD 解释

这个回答不是泛泛地说 "communicate more"。它把模糊需求落到 AC, DoD, Blocked 状态和具体卡片上。tutor 会看到你们理解 Agile 不是快点做，而是通过 refinement 把不确定性变成可验证标准。

---

# Scenario 3: Team Dynamics Under Pressure

## Scenario

Tutor says:

> "One team member is quiet and falls behind near the deadline. The check-in validation work may not be finished before the next Daily Scrum."

## 20 秒中文判断

这是 team dynamics 加 sprint risk。不能 blame。要体现 psychological safety, visible blocker, reallocation, Sprint Goal。三人版里可以说小团队按职责重新分配，不说 "that was someone else's part"。

## Part A 5 分钟英文团队脚本

### Rui

> "As Scrum Master, I would first make the issue safe to raise. I would not treat silence as laziness. I would ask what is blocking the work, whether the acceptance criteria are unclear, whether capacity changed, or whether the story is too large. Then I would make the impact visible on the board."

### Xinzi

> "For check-in validation, I would look at the actual acceptance criteria, not just the person's confidence. If the story is `US-3.1`, it can only be Done when validation behaviour, plain-language correction wording, and quality review are complete. If part of that evidence is missing, we keep the status honest and split the remaining work."

### Wenlang

> "From the product perspective, we protect the Sprint 1 goal. Validation is more important than optional field help because invalid or confusing check-ins would affect data quality and student trust. If capacity is limited, I would defer a Should Have story such as `US-3.2` rather than weaken a Must Have foundation."

### Rui close

> "The decision would be to re-plan transparently: keep the person involved, assign a clear next action, move any blocked item to Blocked if it depends on an external decision, and redistribute small tasks across Rui, Wenlang, and Xinzi by expertise. The key is shared ownership without hiding the risk."

## 被打断时 25 秒短版

> "We would handle it with psychological safety and board transparency. We would ask what blocks the work, check the acceptance criteria, and protect the Sprint 1 goal. If needed, we split or swap work and defer a Should Have item rather than mark unfinished validation as Done."

## 中文 HD 解释

这个答案展示 collaboration and team dynamics 的 Excellent band：不甩锅、不沉默、不假装完成。它强调 psychological safety, shared ownership, board transparency, priority trade-off。三人组尤其要避免说 "少了一个人所以做不了"，而是说 "we redistributed by Scrum responsibility"。

---

# Scenario 4: Stakeholder Expectations Conflict With Agile Values

## Scenario

Tutor says:

> "The sponsor says Agile means delivering fast, so they want the pilot launched before privacy wording and support pathway review are finished."

## 20 秒中文判断

这是 stakeholder pressure 和 Agile values conflict。关键句：Agile does not mean bypassing quality or ethics。需要用 Definition of Done, privacy boundary, Release 1, blocked cards。不能说 "sponsor is wrong"，要承认 sponsor urgency，然后提出 safe alternative。

## Part A 5 分钟英文团队脚本

### Rui

> "I would acknowledge the urgency, but I would not treat speed as the only Agile value. Scrum gives transparency and adaptation, but it does not remove the Definition of Done. In our board, `US-2.2` and `US-5.1` are Blocked because privacy wording and support pathway approval are not complete. Those blockers are visible for a reason."

### Wenlang

> "The sponsor's value is earlier pilot evidence. We can support that safely by showing progress on consent, check-in, validation, and own-entry privacy in Sprint 1, then Release 1 at the end of Sprint 2. But launching guidance without approved support pathway wording could harm student trust and confuse the role of Monash support services."

### Xinzi

> "From quality, the release should not pass DoD if safe messaging is unfinished. We would not claim the system provides support if wording has not been reviewed. The pilot is non-clinical, so the interface must avoid diagnostic or judgemental wording before students see it."

### Rui close

> "Our decision is to protect the release boundary. We can demonstrate the Sprint 1 increment and explain what is still blocked, but we do not launch unsafe guidance. If the sponsor wants an earlier release, we can split the release: consented check-in foundation first, then reflection and guidance after review."

## 被打断时 25 秒短版

> "Agile does not mean bypassing Definition of Done. We can deliver the Sprint 1 foundation early, but we should not launch support guidance before privacy wording and service approval are complete. We would keep blockers visible, offer a smaller safe increment, and protect the non-clinical boundary."

## 中文 HD 解释

这个答案显示 professional and ethical reasoning。它没有把 Agile 简化成快，而是把 Agile 解释成 transparency, inspect and adapt, Done evidence。它也给 sponsor 一个 alternative，不是直接拒绝。

---

# Scenario 5: Technical Constraint Affects Sprint Delivery

## Scenario

Tutor says:

> "The Monash authentication or support-service catalogue integration is delayed, and it affects the Sprint 1 or Release 1 plan."

## 20 秒中文判断

这是 technical constraint 加 dependency planning。要说明 blocker, dependency, spike/split/swap, MVP, Release 1。对于当前 board，最好用 `US-5.1` support pathway catalogue approval，或者 `US-6.1` own-entry visibility only。

## Part A 5 分钟英文团队脚本

### Rui

> "I would first identify which sprint goal is affected. If the delay affects `US-6.1` own-entry visibility, then Sprint 1 privacy foundation is at risk. If it affects the support-service catalogue, then `US-5.1` is a Release 1 dependency. I would not hide that as normal In Progress work. I would mark or keep the affected card Blocked with an action owner."

### Wenlang

> "For the support catalogue delay, I would protect user value by using only approved service categories and not inventing service details. If catalogue approval is not ready, `US-5.1` stays Blocked and we can prioritise surrounding work, such as field help or feedback readiness, without pretending guidance is complete."

### Xinzi

> "From quality, a technical workaround still has to meet acceptance criteria. For example, if we use a temporary rule table, it must still avoid clinical wording, expose no individual records, and show a safe fallback when a pattern cannot be mapped. A workaround that fails privacy or wording review is not Done."

### Rui close

> "The team action is to inspect the dependency, choose whether to split, swap, or create a spike, and update the board. We protect the 10 SP capacity by not pulling in more work blindly. If Release 1 is threatened, we escalate early and propose a smaller release that still preserves consent, check-in, reflection, and safe non-clinical guidance when approved."

## 被打断时 25 秒短版

> "We would treat the delay as a visible dependency blocker. The affected card stays Blocked or is split into a spike and a delivery story. We would not invent support details or bypass privacy review. We protect capacity, update the board, and choose a safe smaller increment if Release 1 is at risk."

## 中文 HD 解释

这个答案体现 technical constraint 不是单纯技术问题，而是会影响 sprint goal, Release 1, stakeholder value 和 ethics。HD 答案要把 technical blocker 和 Agile response 连起来：blocked card, action owner, split/swap/spike, capacity check, escalation。

---

# Full 10-Minute Interview Runs

> Use this section for the real rehearsal. Each run is a complete 10-minute oral interview: Part A scenario response for 5 minutes, then Part B project-specific defence for 5 minutes. The scripts are deliberately natural and concise. Do not memorise every word. Memorise the sequence, the evidence anchors, and the safety boundary.

中文说明：这一部分才是现在的主版本。前面 5 分钟脚本只是 Part A 组件。下面每个 scenario 都已经扩展成 10 分钟，三个人平均分配，并且 technical 部分已经自然分散到 Rui、Wenlang、Xinzi 三个人。

## Run 1: Changing Requirement Mid-Sprint

### Tutor scenario

> "The sponsor asks you to add a staff-facing individual student trend dashboard immediately in the current sprint because they want earlier evidence of student wellbeing trends."

### Part A, 0:00-5:00, team scenario discussion

**0:00-0:25 Rui**

> "I would first separate the stakeholder need from the proposed solution. The need is earlier evidence for the pilot. The proposed solution, a staff-facing individual trend dashboard, conflicts with our A1 boundary. Our current board is Sprint 1 Day 3, and the sprint goal is safe opt-in participation and a valid first digital-load check-in, not staff monitoring."

**0:25-1:25 Wenlang**

> "From product value, I would acknowledge that the sponsor needs evidence. However, MindFlow creates trust only if students understand that individual check-ins are for their own reflection. A staff-facing individual dashboard could change the user relationship from voluntary reflection to perceived surveillance. I would propose an alternative: keep individual data visible only to the student and satisfy the sponsor through aggregate pilot evidence, such as participation counts or support pathway category counts in `US-7.1` and `US-7.2`."

**1:25-2:25 Xinzi**

> "From UX and quality, the change would also fail our Definition of Done. Done means the story meets acceptance criteria, privacy wording is safe, and the non-clinical boundary is preserved. A dashboard that exposes named or individual trends would need new consent wording, new access control, new privacy review, and probably new acceptance criteria. I would not let it bypass `US-6.1` own-entry visibility or the aggregate-only reporting boundary."

**2:25-3:35 Rui**

> "My Agile response would be S-C-O-P-E: stop and clarify, compare against the sprint goal, offer options, ask for a Product Owner decision, then update evidence on the board. The options are: reject the individual dashboard, refine an aggregate reporting story, create a privacy spike for a future decision, or swap lower priority work only if the Product Owner accepts the trade-off. I would not add it directly into Sprint 1."

**3:35-4:25 Wenlang**

> "The trade-off is clear. If we accepted the individual dashboard now, we would lose capacity from Must Have foundation stories and create ethical risk. If we defer it as an aggregate evidence requirement, we still serve the sponsor but protect the student-facing pilot. That is stronger alignment with the A1 deliverables D4 consent and privacy controls and D5 aggregated pilot evaluation."

**4:25-5:00 Rui close**

> "Our decision is to reject individual staff monitoring as a solution, keep the underlying evidence need, and refine aggregate reporting in the backlog. On the board, Sprint 1 cards stay focused on consent, check-in, validation, and own-entry privacy. I would record the sponsor request as a backlog item with a privacy review action, not as an uncontrolled mid-sprint scope change."

### Part B, 5:00-10:00, project-specific defence

**5:00-5:35 Tutor: "Show me your Scrum Board." Rui**

> "This is our final A2 Sprint 1 Day 3 board. It has Backlog, To Do, In Progress, Blocked, and Done. It shows 16 representative stories from the 32-story backlog, two per epic. The key point is that the board is operational: `US-2.2` and `US-5.1` are Blocked, `US-1.1` and `US-3.1` are Done, and Sprint 1 capacity is 10 story points after reserve."

**5:35-6:15 Tutor: "Which card is most affected by this sponsor request?" Wenlang**

> "The closest future cards are `US-7.1` aggregate pilot metrics and `US-7.2` support pathway reporting, because they address sponsor evidence. But the sponsor's individual dashboard request is not the same as those stories. Our current backlog deliberately defines reporting as aggregated pilot evidence, not individual student monitoring."

**6:15-6:55 Tutor: "Which A1 deliverable supports that answer?" Xinzi**

> "The strongest A1 link is D4 for consent, privacy, retention, and safe messaging controls, plus D5 for aggregated pilot reporting. A1 gives us the boundary: student-facing check-in and aggregate evaluation. It does not authorise staff-facing individual wellbeing dashboards."

**6:55-7:35 Tutor: "Why not accept the change because Agile welcomes change?" Rui**

> "Agile welcomes change through transparent backlog refinement and trade-off decisions. It does not mean accepting a risky solution inside the sprint without checking the sprint goal, capacity, and Definition of Done. If the change is valuable, we inspect it, split it, estimate it, and decide what gets deferred."

**7:35-8:15 Tutor: "What trade-off would you make?" Wenlang**

> "We would defer any individual dashboard idea and keep the Release 1 vertical slice focused on opt-in entry, valid check-in, reflection, rules-based guidance, and aggregate evidence. The cost is that the sponsor receives less granular evidence early. The benefit is that students can trust the pilot and participation remains voluntary."

**8:15-8:55 Tutor: "What is the ethical risk?" Xinzi**

> "The ethical risk is that students may feel watched, especially first-year students who are still learning the university environment. MindFlow must not diagnose, risk score, or target individual students. It should provide non-clinical reflection to the student and aggregate evidence to the sponsor."

**8:55-9:35 Tutor: "What did you learn from A1 to A2?" Rui**

> "A1 helped us define scope and risks predictively. A2 made those boundaries visible in execution. For example, instead of just writing privacy as a risk, we show the impact through board decisions: own-entry visibility is prioritised, optional text is blocked until wording is safe, and aggregate reporting stays separate from individual data."

**9:35-10:00 Rui final close**

> "So the HD answer is not just no. It is: yes to sponsor evidence, no to individual monitoring, and yes to a safer aggregate backlog pathway with board-visible trade-offs."

### 中文 HD 解释

这个 10 分钟版本最重要的是不只回答 scenario，还把 Part B 必问内容接上：board 状态、A1 D4/D5、Sprint 1 capacity、trade-off、ethics、reflection。三个人分工也合理：Rui 控流程，Wenlang 控 stakeholder value 和 MoSCoW，Xinzi 控 AC/DoD/privacy。

---

## Run 2: Unclear Requirement About Supportive Wording

### Tutor scenario

> "Student Services says the wording should be supportive, but nobody agrees what supportive means."

### Part A, 0:00-5:00, team scenario discussion

**0:00-0:25 Rui**

> "I would treat this as an unclear requirement and a Definition of Ready issue. If the team cannot define supportive wording, the related story should not move to Done. On our Sprint 1 Day 3 board, this connects directly to `US-2.2` optional context note and `US-5.1` rules-based support guidance, both of which carry wording and privacy risk."

**0:25-1:25 Xinzi**

> "From quality and UX, supportive cannot stay as a subjective opinion. I would convert it into acceptance criteria. For example, the wording must be plain language, optional, non-judgemental, non-clinical, and linked only to approved Monash services. It must also avoid labels such as at risk, diagnosis, or treatment."

**1:25-2:20 Wenlang**

> "From stakeholder value, I would involve Student Services as a reviewer, but I would ask them for examples and non-examples. The goal is not to make the system provide counselling. The goal is to guide students toward existing support pathways in a safe and understandable way."

**2:20-3:25 Rui**

> "Agile response: we refine before building. I would either keep the story Blocked, or create a short refinement spike to produce wording standards and acceptance criteria. The board should show the blocker clearly, with Wenlang as action owner for service wording and Xinzi supporting quality criteria."

**3:25-4:25 Xinzi**

> "For Done, I would require evidence: the wording is reviewed against the safety checklist, optional text has a skip path, guidance does not make clinical claims, and the card has completed acceptance criteria. Without that evidence, moving the card to Done would be misleading."

**4:25-5:00 Rui close**

> "Our decision is to slow down the ambiguous wording, not the whole sprint. We protect the Sprint 1 goal by continuing with clear foundation stories and making wording blockers visible. That is Agile inspection and adaptation, not delay for its own sake."

### Part B, 5:00-10:00, project-specific defence

**5:00-5:35 Tutor: "Why is `US-2.2` Blocked?" Wenlang**

> "`US-2.2` is the optional context note. It is Blocked because free text can increase privacy and over-disclosure risk if students are not clearly told what to write and what not to write. The action is wording review, not technical coding."

**5:35-6:15 Tutor: "Why is `US-5.1` Blocked if it is Must Have?" Xinzi**

> "Must Have means necessary for Release 1, not automatically safe to complete today. `US-5.1` depends on approved support pathway wording. Until the service wording is approved, the card cannot meet Definition of Done because it could sound clinical or send students to unverified guidance."

**6:15-6:55 Tutor: "What would move the card out of Blocked?" Rui**

> "Three things: approved wording criteria, confirmed service pathway names, and updated acceptance criteria on the card. Once those are available, the card can move from Blocked to To Do or In Progress, depending on capacity and Sprint Goal impact."

**6:55-7:35 Tutor: "Which persona is most affected?" Wenlang**

> "Maya Chen and Arjun Patel are most affected as first-year students. Arjun especially needs wording that is clear for a student unfamiliar with Monash support channels. Sarah Nguyen is also affected as the Student Services reviewer because the guidance must match appropriate support language."

**7:35-8:15 Tutor: "How does this link to A1?" Xinzi**

> "A1 D3 defines rules-based guidance and referral, and A1 D4 defines consent, privacy, and safe messaging controls. A2 turns those into acceptance criteria and board blockers. The A1 plan becomes executable through Sprint 1 and Release 1 decisions."

**8:15-8:55 Tutor: "What is the trade-off?" Rui**

> "The trade-off is speed versus safe clarity. We could write faster, but that risks unclear or judgemental language. We choose slower review for guidance wording while continuing other Sprint 1 work, so the team does not stop but the unsafe card does not move falsely."

**8:55-9:35 Tutor: "What would you improve next sprint?" Xinzi**

> "I would prepare a wording checklist earlier in backlog refinement, before a story enters the sprint. That would improve Definition of Ready and reduce the chance that wording risk appears only after the card is already started."

**9:35-10:00 Rui final close**

> "So our response is to make the ambiguity visible, convert it into acceptance criteria, and continue safe sprint work around the blocker."

### 中文 HD 解释

这个 scenario 最容易答成 "we will communicate better"。HD 版本必须说清楚：模糊需求会影响 DoR、AC、DoD 和 board status。这里用 `US-2.2` 和 `US-5.1` 作为证据，能把口头答案拉回真实 board。

---

## Run 3: Team Dynamics Under Pressure

### Tutor scenario

> "One team member is quiet and falls behind near the deadline. The check-in validation work may not be finished before the next Daily Scrum."

### Part A, 0:00-5:00, team scenario discussion

**0:00-0:25 Rui**

> "I would first handle this as a team risk, not a personal blame issue. Scrum depends on transparency. If someone is quiet, I would ask what is blocking the work and whether the acceptance criteria, capacity, or technical task is unclear."

**0:25-1:20 Xinzi**

> "From quality, validation cannot be rushed into Done. `US-3.1` is a good example of a validation story that should only be Done when the card has evidence that empty or invalid entries are handled clearly and accessibly. If validation is unfinished, the card should stay In Progress or Blocked, not be hidden."

**1:20-2:15 Wenlang**

> "From product priority, validation is more important than some Should Have enhancements because invalid check-ins would reduce trust and data quality. If capacity is tight, we should protect Must Have foundation stories and defer a lower priority story such as field help or later reporting."

**2:15-3:25 Rui**

> "The team action is P-S-A: psychological safety, shared sprint goal, and action owner. I would ask the member what support they need, split the work if it is too large, or pair Xinzi on acceptance criteria while Wenlang checks whether a lower priority card can be deferred. I would then update the board so the blocker is visible."

**3:25-4:20 Xinzi**

> "The important point is that Done is based on acceptance evidence, not confidence. If the validation story has only partial checks completed, we can say exactly which acceptance criteria are done and what remains. That is more professional than claiming it is almost done without proof."

**4:20-5:00 Rui close**

> "Our decision is to protect the person and the sprint goal at the same time. We do not blame the member, and we do not lower quality. We adjust scope transparently, keep the board current, and use the next Daily Scrum to inspect whether the recovery action worked."

### Part B, 5:00-10:00, project-specific defence

**5:00-5:35 Tutor: "How does your board show team progress?" Rui**

> "It shows workflow and evidence, not just a task list. Cards move through Backlog, To Do, In Progress, Blocked, and Done. Each card records priority, owner, story points, sprint, acceptance criteria progress, and blockers. That makes team pressure visible early."

**5:35-6:15 Tutor: "Which card proves you use acceptance criteria?" Xinzi**

> "`US-3.1` is a strong example because validation is only Done if invalid or empty check-ins trigger clear prompts and do not create confusing data. The card status depends on acceptance criteria, not just whether someone wrote a draft."

**6:15-6:55 Tutor: "How did capacity affect sprint planning?" Wenlang**

> "We planned Sprint 1 around 10 story points after risk reserve. That is why not every attractive story enters Sprint 1. The team prioritised consent, valid check-in, validation, and own-entry privacy before enhancements."

**6:55-7:35 Tutor: "What would Rui do as Scrum Master?" Rui**

> "I would make the blocker visible, check whether the issue is skill, time, dependency, or unclear acceptance criteria, and agree an action owner. I would not solve it by silently moving cards to Done or pushing the person harder without changing scope."

**7:35-8:15 Tutor: "What if the team disagrees on what to defer?" Wenlang**

> "We would use MoSCoW and the Sprint Goal. Must Have stories that protect the vertical slice stay first. Should Have stories can be deferred if they do not break Release 1. That gives a fair decision rule instead of personal preference."

**8:15-8:55 Tutor: "What is the ethical angle in a team dynamics problem?" Xinzi**

> "If the team is under pressure, the ethical risk is cutting corners on privacy wording or validation. For MindFlow, rushed work could make students misunderstand the tool. So psychological safety matters because people must feel safe to report quality risk early."

**8:55-9:35 Tutor: "What did Agile change compared with A1?" Rui**

> "A1 gave a planned schedule, but A2 gave daily visibility. In Agile, a delay is not hidden until final submission. The board and Daily Scrum make the delay inspectable, so we can adapt by splitting, pairing, or deferring lower priority scope."

**9:35-10:00 Rui final close**

> "Our answer is: support the person, protect the Sprint Goal, keep Done evidence-based, and use the board to adapt before the deadline."

### 中文 HD 解释

三人版里，这个 scenario 更重要。不要把技术或进度问题推给缺席成员。现在的 HD 口径是三个人共同承担：Rui 控流程，Xinzi 控 AC/quality，Wenlang 控 priority/trade-off。这样不会突兀，也体现 shared ownership。

---

## Run 4: Stakeholder Expectations Conflict With Agile Values

### Tutor scenario

> "The sponsor wants the pilot launched quickly, but privacy wording and support pathway review are not finished."

### Part A, 0:00-5:00, team scenario discussion

**0:00-0:25 Rui**

> "I would acknowledge the urgency but not redefine Agile as speed only. Scrum supports early delivery, but the increment still has to meet Definition of Done. On our board, the privacy and guidance blockers are visible, especially `US-2.2` and `US-5.1`."

**0:25-1:20 Wenlang**

> "The sponsor's value is faster evidence. We can meet part of that value by demonstrating the safe Sprint 1 foundation: consent, check-in entry, validation, and own-entry privacy. But launching support guidance before review would risk student trust and conflict with our non-clinical boundary."

**1:20-2:20 Xinzi**

> "From quality, I would split what can be safely shown from what cannot be released. A prototype demonstration can show wording placeholders clearly marked as not approved. A pilot release, however, needs approved support pathway language, privacy wording, and completed acceptance criteria."

**2:20-3:25 Rui**

> "The Agile action is to inspect release options. Option one: release only the consented check-in foundation. Option two: delay Release 1 until guidance wording is approved. Option three: run a limited review demo without student release. I would not choose the option that launches unsafe guidance."

**3:25-4:20 Wenlang**

> "The trade-off is that a smaller safe increment may look less impressive to the sponsor, but it protects the long-term value of the pilot. If first-year students feel the tool is clinical or monitored, adoption and honest check-ins will suffer."

**4:20-5:00 Rui close**

> "Our decision is to protect Definition of Done and offer a smaller safe increment. The board update is to keep blocked cards visible, record the review dependency, and continue work that supports the Sprint Goal without pretending the guidance pathway is ready."

### Part B, 5:00-10:00, project-specific defence

**5:00-5:35 Tutor: "Which cards can you demonstrate safely?" Rui**

> "We can safely demonstrate `US-1.1` consent entry and `US-3.1` check-in validation if their acceptance criteria are complete. We should not demonstrate unapproved guidance as if it is ready because `US-5.1` is Blocked."

**5:35-6:15 Tutor: "Why is Release 1 not just everything in the backlog?" Wenlang**

> "Release 1 is the minimum vertical slice: opt-in boundary, valid check-in, own-entry privacy, immediate reflection, rules-based guidance when approved, and usefulness feedback. It is not the full MindFlow system or every reporting enhancement."

**6:15-6:55 Tutor: "What does Definition of Done mean here?" Xinzi**

> "For this pilot, Done means the feature works, the user wording is understandable, privacy and non-clinical boundaries are respected, acceptance criteria are complete, and the story can be demonstrated without misleading students or stakeholders."

**6:55-7:35 Tutor: "Which A1 artefact justifies slowing down?" Rui**

> "A1 D4 justifies it because consent, privacy, retention, and safe messaging are not optional extras. A1 also scoped the project as non-clinical and student-facing, so A2 cannot trade that boundary away for speed."

**7:35-8:15 Tutor: "What would you tell the sponsor?" Wenlang**

> "I would say: we can give you early evidence, but it must be aggregate and must not compromise consent or safe messaging. We can show current sprint progress and the blocker plan, but we cannot launch reviewed guidance before review is complete."

**8:15-8:55 Tutor: "What if the sponsor insists?" Xinzi**

> "We would escalate the decision and document the risk. Professionally, we should not mark privacy-sensitive or support-pathway content as Done without review. The team can adapt scope, but not remove the safety standard."

**8:55-9:35 Tutor: "What is your reflection?" Rui**

> "The key learning is that Agile delivery still needs governance. A1 made us identify quality and privacy constraints; A2 forced us to apply them under time pressure using visible blockers and release trade-offs."

**9:35-10:00 Rui final close**

> "So our position is fast feedback, not unsafe release. We use the board to show exactly what is safe now and what needs review before release."

### 中文 HD 解释

这个答案要避免两个低分极端：一个是 "sponsor 要就做"，另一个是 "privacy 没完所以什么都不能做"。HD 答法是拆 release：safe demo 可以做，unsafe launch 不做；同时给 sponsor aggregate evidence 和 blocker plan。

---

## Run 5: Technical Constraint Affects Sprint Delivery

### Tutor scenario

> "The Monash authentication or support-service catalogue integration is delayed, and it affects the Sprint 1 or Release 1 plan."

### Part A, 0:00-5:00, team scenario discussion

**0:00-0:25 Rui**

> "I would first identify which sprint or release goal is actually affected. If it affects own-entry visibility, then Sprint 1 privacy foundation is at risk. If it affects the support-service catalogue, then `US-5.1` and Release 1 guidance are at risk."

**0:25-1:20 Wenlang**

> "From product value, we should not invent service details just to keep moving. If the catalogue is delayed, we can use approved high-level service categories only, or keep the guidance story Blocked until the service owner confirms the wording. The user benefit must remain safe guidance to existing Monash services."

**1:20-2:20 Xinzi**

> "From quality, a workaround must still satisfy acceptance criteria. If authentication is not ready, we can design the student-facing flow and privacy copy, but we cannot claim access control is Done. If catalogue wording is not approved, we cannot claim support guidance is Done."

**2:20-3:25 Rui**

> "The Agile action is I-R-E-A: identify the affected card, assess risk to the Sprint Goal or Release 1, escalate with an action owner, and adjust the board transparently. We might split the story into a spike and delivery story, swap in a ready Must Have or Should Have, or reduce the release scope to a safe foundation."

**3:25-4:20 Wenlang**

> "The trade-off depends on the dependency. If the dependency affects `US-5.1`, we can still progress reflection and feedback stories, but Release 1 guidance cannot be called complete. If it affects `US-6.1`, we protect own-entry privacy first because without that, student trust is weakened."

**4:20-5:00 Rui close**

> "Our decision is to make the dependency visible, not hide it. We keep the affected card Blocked or split it, assign an escalation owner, and protect the 10 SP capacity by not pulling extra work blindly."

### Part B, 5:00-10:00, project-specific defence

**5:00-5:35 Tutor: "Which card is Blocked because of a dependency?" Wenlang**

> "`US-5.1` is Blocked because rules-based support guidance depends on approved service pathway wording. The dependency is external review, not lack of effort. That is why the board shows the blocker and action owner."

**5:35-6:15 Tutor: "Which card is In Progress and technical?" Rui**

> "`US-6.1` own-entry visibility is a strong example. It protects the privacy boundary by ensuring a student can see only their own check-in. If its technical access control is not proven, it cannot move to Done."

**6:15-6:55 Tutor: "Why is this 5 points rather than 3?" Xinzi**

> "A 5-point story has more uncertainty, review dependency, or privacy impact. Own-entry visibility is not just a simple UI task. It involves access behaviour, privacy expectation, acceptance criteria, and evidence that the wrong user cannot see the wrong data."

**6:55-7:35 Tutor: "Would you convert story points to hours?" Rui**

> "No. We use story points for relative complexity, uncertainty, and risk, not exact hours. Capacity still matters, but the 10 SP sprint capacity helps us avoid overcommitting when dependencies and review work are present."

**7:35-8:15 Tutor: "What would you defer?" Wenlang**

> "We would defer lower priority enhancements before cutting privacy or validation. For example, later aggregate reporting enhancements can wait if the foundation stories need protection. The vertical slice needs consent, valid check-in, own-entry privacy, reflection, and safe guidance."

**8:15-8:55 Tutor: "How do you avoid a technical workaround becoming unsafe?" Xinzi**

> "We check it against Definition of Done. A workaround must not expose individual data, use unapproved support wording, imply diagnosis, or hide a known blocker. If it fails those checks, it can be a prototype or spike, but not a Done release story."

**8:55-9:35 Tutor: "What did Daily Scrum help with?" Rui**

> "Daily Scrum makes technical constraints visible early. Instead of discovering the dependency at the end, we ask what changed, what is blocked, and what needs adjustment. That supports inspection and adaptation."

**9:35-10:00 Rui final close**

> "So the response is not panic or silent delay. It is visible blocker management, safe scope adjustment, and clear release communication."

### 中文 HD 解释

这个 10 分钟版本把 technical answer 分给三个人：Rui 讲 process 和 dependency management，Wenlang 讲 product value 和 what to defer，Xinzi 讲 DoD, AC, access/privacy quality。这样不会显得技术部分缺人。

---

# Part B Rapid Board Scripts

## 1. Show me your Scrum Board

Rui:

> "This is our final A2 Sprint 1 Day 3 board. It has five workflow columns: Backlog, To Do, In Progress, Blocked, and Done. It shows 16 representative stories from the 32-story backlog, two stories per epic. Each card has MoSCoW priority, story points, owner, sprint allocation, AC progress, and A1 traceability. The Sprint 1 goal is safe opt-in participation and a valid first digital-load check-in."

中文解释：这是 Part B 最高概率问题。必须先说 board evidence，不要先背 Scrum 定义。

## 2. Why is `US-2.2` Blocked?

Wenlang:

> "`US-2.2` is the optional context note. It is Blocked because optional free text can create privacy and over-disclosure risk. Before students are invited to type extra context, the wording must be approved. The A1 link is R01 privacy trust and D4 consent/privacy controls. The action owner is Wenlang for wording review, with Rui following up if it threatens the Sprint Goal."

中文解释：这张卡是 privacy blocker exemplar。要强调不是没做，而是外部安全审批没完成。

## 3. Why is `US-5.1` Blocked if it is Must Have?

Wenlang:

> "`US-5.1` is Must Have for Release 1, but it is Blocked because the support pathway catalogue is not approved. Must Have does not mean bypassing service-owner review. It links to A1 D3 rules-based guidance and R07 service alignment. We keep the blocker visible and work on adjacent safe stories until approval is ready."

中文解释：这是判断你们会不会把 Must Have 错当成 "必须马上硬做"。正确答案是 Must Have 也要过 DoD。

## 4. Why is `US-1.1` Done?

Xinzi:

> "`US-1.1` is Done because the acceptance criteria are complete. The pilot boundary appears before check-in, students can continue, review, or leave, no default opt-in is applied, and the wording is non-clinical and privacy reviewed. It satisfies Done because AC evidence and safe boundary wording are visible."

中文解释：Done 一定要用 AC 和 DoD 证明，不要说 "because we finished it"。

## 5. What trade-off did you make?

Wenlang:

> "We deferred some Should Have stories, such as `US-3.2` plain-language field help and later reporting stories, so Sprint 1 could protect Must Have consent, check-in, validation, and own-entry privacy. The trade-off is less enhancement early, but stronger trust and safer data capture."

中文解释：HD 要能讲 trade-off，不要说 "we did everything"。Agile planning 的关键就是 priority and capacity。

## 6. How did A1 affect A2?

Rui:

> "A1 gave the governance boundary: D1 check-in, D2 summary, D3 rules-based guidance, D4 consent/privacy controls, and D5 aggregate evaluation. A2 converted that into one Agile pilot backlog, not the full system. That is why Sprint 1 focuses on consent, check-in, validation, and privacy before reflection, guidance, and reporting."

中文解释：这能证明 A1-A2 continuity，不是重新发明一个项目。

## 7. Why is this non-clinical?

Xinzi:

> "MindFlow does not diagnose, score, treat, counsel, or monitor students. It provides student-facing reflection and rules-based guidance to existing Monash services. Staff only receive aggregate pilot evidence. That boundary protects student trust and keeps the pilot aligned with A1 exclusions."

中文解释：这句必须练熟。任何 individual monitoring, risk scoring, diagnosis 相关问题都可以用这个边界回答。

---

# 结束 Reflection Scripts

## Rui reflection

> "The biggest shift from A1 to A2 was moving from predictive planning to visible adaptation. In A1, risks and scope were documented upfront. In A2, the Scrum Board forced us to show whether those risks were actually affecting delivery, for example `US-2.2` and `US-5.1` as visible blockers."

中文解释：Rui 讲 planning 到 execution 的变化，体现 learning journey。

## Wenlang reflection

> "I learned that Agile prioritisation is not just ranking features by value. For MindFlow, value also depends on trust and safety. A support guidance story may be high value, but it cannot move ahead of approved wording and service alignment. That changed how I think about MoSCoW."

中文解释：Wenlang 讲 product value 和 ethical trade-off，体现不是泛泛说 MoSCoW。

## Xinzi reflection

> "I learned that Done must be evidence-based. A card is not Done because the team feels it is finished. It needs acceptance criteria, quality review, and safe wording evidence. For the next sprint, I would move privacy and safe messaging review earlier into Definition of Ready."

中文解释：Xinzi 讲 AC, DoD, improvement，非常适合最后 reflection。

---

# 三人最后安全口径

如果被问到三个人如何覆盖原本四个人的内容，不要解释个人缺席细节。用这句：

> "We redistributed the explanation by Scrum responsibility. Rui covers sprint control, blockers, capacity, and replanning. Wenlang covers stakeholder value, MoSCoW trade-offs, and support pathway dependencies. Xinzi covers acceptance criteria, Definition of Done, UX quality, and privacy wording evidence. The board remains the source of truth, so the answer is still evidence-based."

中文解释：这句话让三人团队听起来是主动调整后的 Scrum team，而不是少了一个人所以被动补洞。

## 绝对不要说

- "Agile means we accept every change."
- "We monitor individual students."
- "The system identifies at-risk students."
- "That was another member's part."
- "We can mark it Done and review later."
- "Staff can see individual trends."
- "The board is just for demonstration."

## 最高安全替代表达

- "Agile welcomes change through backlog refinement and transparent trade-offs."
- "The pilot uses opt-in student-entered check-ins."
- "The system provides non-clinical reflection and rules-based guidance."
- "Staff evidence is aggregate-only."
- "Done requires AC, DoD, privacy, and safe wording evidence."
- "The board is our living artefact for transparency, inspection, and adaptation."
