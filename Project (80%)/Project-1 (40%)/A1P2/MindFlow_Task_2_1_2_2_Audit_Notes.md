# MindFlow Task 2.1/2.2 Audit Notes

## Working folder
- Prompt folder checked: `D:\Documents\Collection\FIT5057\Project (80%)\Project-1\A1P2`
- Prompt folder existed: `False`
- Actual source/output folder used: `D:\Documents\Collection\FIT5057\Project (80%)\Project-1 (40%)\A1P2`
- Rationale: the prompt path without `(40%)` did not exist, while all listed MindFlow source files were found in the actual A1P2 folder.

## Files read or inspected successfully
- `FIT5057_S1_2026_Assignment_1_Part_2.pdf`: exists, 315443 bytes
- `FIT5057_A1- Part 2 Marking Rubric.pdf`: exists, 227976 bytes
- `A1_P1_0610.pdf`: exists, 613944 bytes
- `A1_0610_30874157.docx`: exists, 16057 bytes
- `A1_0610_30874157.pdf`: exists, 141215 bytes
- `MindFlow Digital Load Tracke WBS.pdf`: exists, 93598 bytes
- `MindFlow Digital Load Tracke Gantt Chart.pdf`: exists, 21019 bytes
- `MindFlow_Gantt_A3_Report_Screenshot.png`: exists, 1216513 bytes
- `MindFlow_Gantt_Report_Section_A.docx`: exists, 1102703 bytes
- `MindFlow_Milestone_Justification_Table.md`: exists, 6096 bytes
- `MindFlow_XML_Task_Hierarchy.md`: exists, 24092 bytes
- `MindFlow_XML_Task_Extract.csv`: exists, 24352 bytes
- `MindFlow_XML_Dependency_Map.md`: exists, 17230 bytes
- `MindFlow_WBS.pod`: exists, 1998850 bytes

Additional supporting theory/course guidance inspected:
- `A Guide to the Project Management Body of Knowledge ... .pdf`: opened via glob path and metadata/pages inspected.
- `Information technology project management (Schwalbe, Kathy) ... .pdf`: opened; title/copyright pages and WBS-related text inspected.
- `Week5/Building a Gantt Chart using Project Libre .docx`: opened and text extracted.
- `Week5/ProjectLibre Guide - Ex A.pdf`: opened; ProjectLibre/Gantt/predecessor guidance inspected.

## Files that could not be directly read as normal text
- `MindFlow_WBS.pod`: exists and appears to be a binary Java-serialized ProjectLibre project file, not directly human-readable text. The report therefore relies on the readable exported artefacts that identify their source as the embedded Project XML: `MindFlow_XML_Task_Extract.csv`, `MindFlow_XML_Task_Hierarchy.md`, `MindFlow_XML_Dependency_Map.md`, and `MindFlow_Milestone_Justification_Table.md`.

## Extracted schedule facts
- Task rows in CSV: 119
- Summary tasks: 27
- Leaf or milestone rows: 92
- Zero-duration milestones in CSV: 10
- Critical task rows in CSV: 69
- Project start from source schedule: 1 June 2026, 8:00am.
- Final scheduled activity from source schedule: Sponsor review and rollout workshop, 9 June 2027, 5:00pm.
- M10 evaluation milestone: 4 June 2027, 5:00pm.
- Part 1 charter planned finish: 30 June 2027.
- Compliance interpretation: the schedule remains inside the assignment 13-month maximum and finishes before the Part 1 planned finish date.
- Screenshot verified: `MindFlow_Gantt_A3_Report_Screenshot.png` (7200 x 5091 px, RGB).

## Selected eight written milestones
- M2: Requirements and Planning Confirmed - 21 July 2026
- M3: Solution Design Approved - 17 September 2026
- M4: Privacy and Governance Framework Approved - 21 September 2026
- M5: Integrated MindFlow MVP Build Accepted - 27 January 2027
- M7: UAT Completed and Signed Off - 6 April 2027
- M8: Privacy/Governance Release Approval - 19 April 2027
- M9: Pilot Go-Live Confirmed - 29 April 2027
- M10: Pilot Evaluation Report Accepted - 4 June 2027

## Assumptions made
- The assignment asks for a minimum of eight milestones and the prompt requested an eight-row written table. The actual source schedule contains M1-M10 and the milestone file recommends M2-M10 as substantive, which is nine milestones. To satisfy the requested eight-row table without inventing milestones, the report uses M2, M3, M4, M5, M7, M8, M9 and M10.
- M1 is treated as a supporting planning baseline rather than a core written milestone. It is not a project start date, but the milestone file marks it as supporting rather than core.
- M6 is treated as an internal system/integration testing checkpoint supporting M7. The report still acknowledges testing logic, but the selected table uses M7 as the formal acceptance gate.
- No M11 milestone was found in the readable source artefacts.
- The report uses the actual milestone names and dates from the source schedule, because the prompt-provided preferred milestone names were contradicted by the actual files.

## Remaining manual checks before submission
- Confirm the group wants exactly eight written milestones. If the tutor prefers all substantive source milestones, add M6 to the milestone table and explain it separately.
- Confirm that the compiled group report figure numbering still uses Figure 1 or update the caption number.
- Check the screenshot readability after insertion into the final group report. The A3 screenshot is high resolution, but whole-project scaling is visually dense.
- Confirm any verbal Week 7 tutor feedback from the demonstration has been reflected elsewhere in the final group report if required.
- Confirm the final group report uses the same actual path and source files, because the path in the prompt omitted `(40%)` from `Project-1 (40%)`.

## Quality-control checklist result
- Task 2.1 addressed: yes.
- Task 2.2 Step 1 WBS addressed: yes.
- Task 2.2 Step 2 Gantt chart addressed: yes.
- Task 2.2 Step 3 milestone justification addressed: yes, with eight selected milestones.
- Task 2.2 Step 4 milestones in Gantt addressed: yes, based on zero-duration milestones visible in schedule artefacts and screenshot.
- One main Gantt screenshot included in DOCX: yes.
- Milestones avoid project start/end dates: yes.
- Timing, dependency/order logic and SMART justification included for every selected milestone: yes.
- 13-month maximum discussed: yes.
- WBS connected back to Part 1 charter and scope statement: yes.
- Unsupported claims avoided: yes, with limitations noted.
- DOCX visual QA: rendered with the document artifact renderer into 6 page images after the APA 7 citation pass and inspected. The final render showed no table clipping, image overflow, caption overflow, or broken portrait/landscape section orientation.

## APA 7 citation pass
- Completed a full paragraph-level APA 7 citation pass for the DOCX and Markdown report section.
- Source-to-claim mapping used:
  - FIT5057 teaching team (2026a): assignment requirements for Task 2.1/2.2, Gantt screenshot evidence, 13-month limit, ProjectLibre/Gantt software requirement, milestone timing/precedence/SMART requirement.
  - FIT5057 teaching team (2026b): rubric expectations for WBS consistency, Gantt quality, dependencies, milestones, screenshot quality and SMART milestone write-up.
  - FIT5057 teaching team (2026c): Week 5 ProjectLibre/Gantt tool guidance.
  - Project Management Institute (2021): WBS decomposition, scope decomposition, scheduling artefacts, milestones, critical path and development approach tailoring.
  - Schwalbe (2014): WBS, activity sequencing, Gantt charts, milestones and critical path scheduling concepts.
  - Team 0610 (2026a): MindFlow Part 1 charter, scope statement, deliverables D1-D5, exclusions, hybrid approach, budget and finish-date baseline.
  - Team 0610 (2026b): actual MindFlow WBS/Gantt artefacts, dates, phases, dependencies, critical flags, milestone names and screenshot evidence.
- Table note added below the milestone table to state that milestone names, dates and dependency logic come from the exported MindFlow schedule artefacts, while SMART interpretation is assessed against the assignment and rubric.
- Reference list revised to use APA 7-style year-letter labels for sources with the same organisational author and year.
- Post-citation render check completed: the DOCX still contains exactly one embedded Gantt image, one milestone table and the expected portrait/A3 landscape/portrait section sequence.
