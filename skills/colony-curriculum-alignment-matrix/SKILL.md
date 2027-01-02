---
name: colony-curriculum-alignment-matrix
description: "Map each competency across a course's or program's modules as Introduced, Developed or Mastered (I-D-M), so every competency is scaffolded toward a mastery point. Use when someone has a competency map or learning objectives and a module list, syllabus or program of study and asks for a curriculum map, alignment matrix, I-D-M or I-R-M matrix, or where each skill is taught and assessed. It maps modules that exist; it does not design a scope and sequence from objectives alone."
license: MIT
metadata:
  guild: colony
  creature: beaver
  stage: design
  risk: R1 # Reads; blast radius: only you
  version: "0.1.0"
  icon: "compass"
---

# Curriculum Alignment Matrix

Place every competency on the curriculum's timeline. The matrix answers three questions a curriculum
team must answer before writing lessons: where is each competency first met, where is it practiced, and
where must the learner prove it alone?

## Inputs

- **Competencies** (required): a competency map, ideally with IDs, Bloom levels and target levels. A
  YAML handoff block from a competency map is read as is. A plain list of objectives works; give each an
  ID (`C1`…) and say so.
- **Modules** (required): the courses, modules, units or weeks in order, with what each teaches and
  assesses. A syllabus or course outline works.
- **Scale** (optional): I-D-M by default. Keep the person's own if they have one (I-R-M, I-P-A, 1-2-3).

If competencies or modules are missing, ask for them in one message and stop. Do not invent modules: a
matrix over imagined modules hides the real gaps.

## Steps

1. **List the columns.** Modules in teaching order, then the final assessment or capstone as its own
   column if one exists. Note what each module assesses.
2. **Mark each cell.** For each competency and module, mark from evidence in the module's description:
   - **I (Introduced):** learners meet the concept and practice foundational skills, with support.
   - **D (Developed):** learners apply it in more complex, guided scenarios, with feedback.
   - **M (Mastered):** learners show it independently, on a transfer-level task that is scored.
   - **—:** not addressed.
   Mark M only where an assessment asks for the competency at its Bloom level. Write a one-line reason
   for every mark, citing the module text, so a reviewer can disagree with a specific cell.
3. **Mark uncertain cells.** Where the module text is too thin to tell, mark `I?`, `D?` or `M?` and add
   the cell to the questions. Don't upgrade a mark to make the matrix look complete.
4. **Check the scaffolding.** For each row, flag:
   - **M without prior I or D:** an instructional gap. Learners are assessed on what was never taught.
   - **No M:** the competency is never proven. Either add a mastery point or drop it from the claims.
   - **I with nothing after it:** introduced and abandoned.
   - **M before D**, or a jump from I straight to M in the next module: little guided practice.
   For each column, flag modules that touch no competency and modules with more M marks than one
   assessment can credibly score.
5. **Suggest fixes, don't make them.** For each flag, propose one specific change (add a guided
   practice to Module 2; move the C4 mastery task to the capstone). Leave the decision to the team.

## Output

1. A short header: program or course, version of the map used, scale.
2. **The matrix**: competency ID and short statement, aligned standard or source, one column per
   module, then the capstone or final assessment.

   | Competency | Standard | M1 | M2 | M3 | Capstone |
   | --- | --- | --- | --- | --- | --- |
   | C1 Synthesize primary sources | 1.2 | I | D | — | M |

3. **Cell notes**: the one-line reason for each mark, grouped by competency.
4. **Flags and suggested fixes**, worst first.
5. **Mastery points**: a list of every M cell with the assessment that scores it. This is the input for
   writing mastery rubrics.
6. **Open questions.**

## Limits

- Works only from the competencies and modules given. It does not write lessons, choose assessments or
  reorder the program; it suggests and the team decides.
- It describes the curriculum, not learners. It does not score or rank people.
- Stays at risk R1 (reads): it reads what you point it at and changes nothing.
