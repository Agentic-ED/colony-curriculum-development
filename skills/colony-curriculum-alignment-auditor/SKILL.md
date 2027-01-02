---
name: colony-curriculum-alignment-auditor
description: "Audit a curriculum's health: vertical alignment (does every competency progress from Introduced to Developed to Mastered) and horizontal alignment (does each assessment and rubric measure the exact verb and level of its competency), plus coverage of standards and outcomes. Use when someone asks to review, audit or gap-check a curriculum map, course, program, certification or enablement path, prepare for accreditation, or find why assessments don't match objectives, even if they don't say 'alignment'."
license: MIT
metadata:
  guild: colony
  creature: beaver
  stage: evaluate
  risk: R1 # Reads; blast radius: only you
  version: "0.1.0"
  icon: "magnifier"
---

# Curriculum Alignment Auditor

Find where a curriculum's promises and its proof come apart. Run it on whatever the team has: a
competency map, an I-D-M matrix, assessments, rubrics, a syllabus. The more layers given, the more it
can check, and it says plainly which checks it could not run.

## Inputs

- At least one of: competencies or learning objectives; an alignment matrix; assessments or task
  descriptions; rubrics; a syllabus or module plan.
- Optional: the standards and outcomes the curriculum claims to serve.

If only one layer is given, say which checks need the others and run the ones you can. If nothing
reviewable is given, ask for it and stop.

## Checks

Run each check that the inputs allow. Read `references/checks.md` for the full list with examples.

1. **Coverage.** Every standard or outcome claimed maps to at least one competency, and every competency
   to at least one standard or outcome.
2. **Vertical alignment.** For each competency across modules: an I or D before every M; at least one M;
   nothing introduced and then dropped; no jump from I to M without guided practice.
3. **Horizontal alignment.** For each M (and scored D): the assessment asks for the competency's verb at
   its Bloom level, and the rubric's Proficient level describes that verb. A multiple-choice recall quiz
   for "evaluate" is misaligned. So is a rubric that scores formatting for a competency about analysis.
4. **Rubric quality.** Observable descriptors, one sub-skill per row, no vague modifiers, a target
   level, a calibration plan.
5. **Load.** 5 to 8 competencies per course, 10 to 15 per program; no module with more mastery points
   than its assessment can credibly score.

## Steps

1. List the layers given and the checks each allows. Name the checks you can't run and what they need.
2. Run the checks. Record each finding with evidence you can point to (the cell, the item, the line).
3. Rate each finding:
   - **Critical:** learners are assessed on what was never taught, or a claimed standard or outcome has
     no proof.
   - **Major:** an assessment or rubric measures a different verb or level than its competency.
   - **Minor:** wording, load or calibration issues that weaken but don't break the chain.
4. For each finding, propose one fix and say which layer it changes.
5. Summarize health in three or four lines: what holds, what breaks, what to fix first.

## Output

1. **Scope:** layers reviewed, checks run, checks not run and why.
2. **Summary:** counts by severity and the top three fixes.
3. **Findings table:**

   | ID | Severity | Check | Where | Finding | Evidence | Fix |
   | --- | --- | --- | --- | --- | --- | --- |
   | F1 | Critical | Vertical | C6, all modules | Ethics is claimed (BA-3) but never taught or assessed. | No module text mentions ethics. | Add an I in M1 and a scored D in the capstone memo. |

4. **Coverage table:** standard or outcome → competencies → mastery assessment.
5. **Open questions.**

Give each finding a stable ID. A refreshed competency map or matrix can cite it as the reason for a change.

## Limits

- Reviews the curriculum, not learners or instructors. It doesn't score people or judge teaching.
- Reports and suggests; it doesn't edit the curriculum, the LMS or any file.
- Doesn't certify compliance with an accreditor's or vendor's rules. It says what the evidence shows.
- Stays at risk R1 (reads): it reads what you point it at and changes nothing.
