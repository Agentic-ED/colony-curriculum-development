# Curriculum Alignment Auditor

Find where a curriculum's promises and its proof come apart. Give it whatever you have (competencies, a curriculum map, assessments, rubrics, a syllabus) and it reports the gaps, rated by how serious they are.

## How to use it in a prompt

Once the skill is installed, you do not call it by name. Ask your assistant in your own words, and attach or paste your material. The assistant picks the skill up from what you ask.

### Have these ready

| What | Examples |
| --- | --- |
| **At least one of these** | Competencies or learning objectives; a curriculum map; assessments or task descriptions; rubrics; a syllabus or module plan |
| **What the curriculum claims** (optional) | The standards and outcomes it says it serves |

The more you give it, the more it can check. With one layer only, it runs the checks it can and names the ones it could not, and what each needs.

### Prompts to copy

Change the parts in square brackets.

**Before a review**

> Our accreditation visit is in [March]. Everything we have for [BUS 240] is attached: the standards, competencies, curriculum map, assessments and the capstone rubric. Review it and tell me what is wrong.

**A quick check**

> Can you gap-check our [customer onboarding course]? The learning objectives are: [list them].

**One question**

> Students do well on the quizzes and badly on the capstone. The map, the quizzes and the capstone rubric are attached. Where do they stop matching?

**If your assistant does not pick the skill up**, name it:

> Use the colony-curriculum-alignment-auditor skill. [Then your request.]

### What you get back

- Scope: what it reviewed, the checks it ran, and the checks it could not run and why.
- A summary: how many findings at each level, and the three to fix first.
- A findings table. Each finding has a number, a severity, where it is, the evidence and one fix.
- A coverage table: each standard or outcome, its competencies, and where each is proven.
- Open questions.

Critical means learners are assessed on what was never taught, or a claimed standard has no proof. Major means an assessment or rubric measures something else than its competency. Minor weakens the chain without breaking it.

### Prompts for after

> Give me findings F1 to F3 as a one-page plan with owners and dates left blank.

> We fixed F2: [describe the change]. Check that row again.

> Here are the accreditor's requirements. Show which of them our evidence supports, and which it does not.

### What it will not do

- Confirm that you meet an accreditor's or a vendor's rules. It says what your evidence shows.
- Edit the curriculum, the learning platform or any file. It reports and suggests.
- Judge learners, instructors or teaching.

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

Tested on 28 December 2026 with Claude Sonnet: 54 of 54 checks passed with the skill, 46 of 54 without it. 3 prompts, 3 runs each, marked by a separate grader that did not know which answers had the skill. Picked up on 7 of 8 requests it should be, and on 1 of 8 it should not. That check was run live on 28 December 2026: each request 3 times, with its sample file in the folder and the four Colony skills installed. A request counts when 2 of 3 runs agree. One assistant only. The prompts and checks are in `evals/`.

## License

MIT. See `LICENSE`.
