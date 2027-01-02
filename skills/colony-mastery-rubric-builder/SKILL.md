---
name: colony-mastery-rubric-builder
description: "Write analytic scoring rubrics for competencies: criteria rows tied to the competency's sub-skills, four performance levels with observable descriptors, a target level, and a calibration plan for scorers. Use when someone needs a rubric for a capstone, performance task, lab, certification exam task, observation checklist or work sample, wants to score mastery points from a curriculum map, or asks to fix a rubric that uses vague words like 'good' or 'some'."
license: MIT
metadata:
  guild: colony
  creature: beaver
  stage: design
  risk: R1 # Reads; blast radius: only you
  version: "0.1.0"
  icon: "star"
---

# Mastery Rubric Builder

Write the instrument that proves a competency. A rubric is only as good as two people's ability to give
the same work the same score, so every descriptor names something a scorer can see in the work.

## Inputs

- **Competencies to score** (required): statements with IDs, ideally with Bloom levels and target
  levels. A competency map's YAML handoff block, or the mastery points from an alignment matrix, is read as is.
- **The task** (required): what learners produce or do (memo, lab, call, presentation, configuration),
  under what conditions. Without a task, a rubric has nothing to describe.
- **Scale** (optional): Emerging (1), Developing (2), Proficient (3, target), Exemplary (4) by default.
- **Existing rubric** (optional): triggers revise mode (step 6).

Build rubrics for every **M** point, and for major **D** checkpoints if asked. If the competency or the
task is missing, ask for it in one message and stop.

## Steps

1. **Check the task can show the competency.** Compare the task with the competency's verb and Bloom
   level. If they don't match (a recall quiz for an "evaluate" competency), say so before you write
   anything, and suggest a task that does. Ask whether to go on.
2. **Pick the criteria.** Break the competency into 3 to 5 sub-skills a scorer can judge separately.
   Each criterion is a noun phrase naming one part of the performance ("Test selection", "Assumption
   checks", "Recommendation"). One criterion per row; no row that judges two things.
3. **Write the target level first.** Describe Proficient: what independent, competent work shows for
   this criterion. Then write the levels around it, changing one dimension at a time (independence,
   accuracy, completeness, justification, transfer to new cases):
   - Emerging: the attempt is there; key elements are wrong or missing.
   - Developing: correct with prompting, or correct but missing a named element.
   - Proficient: independently correct and complete. The target.
   - Exemplary: Proficient, plus justifies choices, handles a novel case, or weighs alternatives.
4. **Strip vague language.** Replace "good", "some", "adequate", "clear", "thorough", "appropriate" and
   "demonstrates understanding" with what a scorer sees: a count, a named element, an action, a result.
   Read `references/descriptor-checklist.md` and check every cell against it.
5. **Set scoring rules.** Give weights if criteria matter unequally, the passing rule (for example:
   every criterion at Proficient, or an average of 3 with none below 2), and what happens on a borderline score.
6. **Revise mode.** For an existing rubric, keep its structure where it works. List each change with the
   reason (vague term, two skills in one row, level that skips a step, criterion that doesn't trace to the
   competency).
7. **Plan calibration.** Before launch, have two or more instructors or subject-matter experts score the
   same 3 to 5 sample artifacts, compare scores criterion by criterion, and rewrite any descriptor where
   they differ by more than one level. Give the plan, with the anchor samples to collect.

## Output

For each competency:

1. A header: competency ID and statement, Bloom level, task, target level.
2. **The rubric:**

   | Criteria | Emerging (1) | Developing (2) | Proficient (3, target) | Exemplary (4) |
   | --- | --- | --- | --- | --- |
   | Test selection | Selects a test that does not fit the data type. | Selects a valid test with prompting, or misses key assumptions. | Independently selects a valid test and checks every assumption. | Selects the best test, checks assumptions, and justifies it against alternatives. |

3. **Scoring rules**: weights, passing rule, borderline rule.
4. **Traceability**: each criterion → the part of the competency it measures. Flag any part of the
   competency no criterion measures.
5. **Calibration plan** and **open questions**.

## Limits

- Writes instruments; does not score learners' work or rate individuals, even if work samples are attached.
  Offer to check whether a sample shows the descriptors clearly enough to serve as an anchor.
- Doesn't choose a grading platform or change grades anywhere.
- Stays at risk R1 (reads): it reads what you point it at and changes nothing.
