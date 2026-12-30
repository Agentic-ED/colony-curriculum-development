# Curriculum Alignment Matrix

Place every competency on your curriculum's timeline: where it is introduced, where it is developed, and where a learner must prove it alone. You get a matrix, a reason for every mark, and the gaps.

## How to use it in a prompt

Once the skill is installed, you do not call it by name. Ask your assistant in your own words, and attach or paste your material. The assistant picks the skill up from what you ask.

### Have these ready

| What | Examples |
| --- | --- |
| **Competencies** | A competency map, or a plain list of learning objectives. A map from Competency Map Builder is read as it is |
| **Modules, in order** | The courses, modules, units or weeks, with what each teaches and what it assesses. A syllabus works |
| **Your scale** (optional) | Introduced, Developed, Mastered is the default. It keeps yours if you have one |

It maps a curriculum that exists. It does not design the modules for you: without them it asks, and it invents none.

### Prompts to copy

Change the parts in square brackets.

**A course**

> Here is the competency map for [BUS 240] and the syllabus. Build me a curriculum map that shows where each competency is taught and where it is assessed.

**A program**

> These are the [12] competencies for our [new-manager program] and the outline of its [six] sessions. Show me where each one is introduced, practiced and proven.

**Your own scale**

> Map these objectives across the attached course outline. We use [Introduced, Reinforced, Mastered]. Keep that scale.

**If your assistant does not pick the skill up**, name it:

> Use the colony-curriculum-alignment-matrix skill. [Then your request.]

### What you get back

- The matrix: one row for each competency, one column for each module, then the capstone or final assessment.
- A one-line reason for every mark, quoting the module, so a reviewer can disagree with one cell.
- Uncertain marks, shown with a question mark, where the module's text is too thin to tell.
- Gaps, worst first, each with one suggested fix: assessed but never taught, never proven, introduced and then dropped.
- The mastery points: where each competency is proven and what scores it. This is what a rubric is written for.

### Prompts for after

> Module 3 has a graded lab I left out: [describe it]. Update the marks for C5.

> Give me only the gaps and the fixes, as a list for our curriculum meeting.

> We moved the C4 assessment to the capstone. Redo the matrix and tell me what changed.

### What it will not do

- Write lessons, choose assessments or reorder the program. It suggests, and your team decides.
- Design a scope and sequence from objectives alone.
- Score or rank learners.

Do not paste personal or confidential data about learners or employees.

## Video

_Recorded at the weekly skills.md Workshop. Link goes here._

## Install

Copy this folder into your assistant's skills directory.

| Assistant | Where it goes |
| --- | --- |
| Claude | Customize > Skills > upload the zip, or `~/.claude/skills/` |
| ChatGPT | Plugins > Skills > upload the zip |
| Gemini | Settings > Skills > upload the zip |
| GitHub Copilot | `.github/skills/` in your repo |
| Grok | `~/.grok/skills/` |
| Other tools that read Agent Skills | Often `.agents/skills/` in your project, or `~/.agents/skills/` |

## Dependencies

- None. Instructions only.

## Tested

Tested on 28 December 2026 with Claude Sonnet: 48 of 48 checks passed with the skill, 33 of 48 without it. 3 prompts, 3 runs each, marked by a separate grader that did not know which answers had the skill. Picked up on 7 of 8 requests it should be, and on 0 of 8 it should not. That check was run live on 28 December 2026: each request 3 times, with its sample file in the folder and the four Colony skills installed. A request counts when 2 of 3 runs agree. One assistant only. The prompts and checks are in `evals/`.

## License

MIT. See `LICENSE`.
