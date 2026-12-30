# Mastery Rubric Builder

Write the scoring rubric that proves a competency: one row for each sub-skill, four levels a scorer can tell apart, a passing rule, and a plan to get two scorers to agree.

## How to use it in a prompt

Once the skill is installed, you do not call it by name. Ask your assistant in your own words, and attach or paste your material. The assistant picks the skill up from what you ask.

### Have these ready

| What | Examples |
| --- | --- |
| **The competency** | Its statement, and its Bloom level and target level if you have them. A map from Competency Map Builder is read as it is |
| **The task** | What learners produce or do, and under what conditions: a memo, a lab, a call, a presentation |
| **Your scale** (optional) | Emerging, Developing, Proficient, Exemplary is the default |
| **A rubric you already have** (optional) | It revises yours and lists each change with the reason |

If the task cannot show the competency (a recall quiz for a skill of judgment), it says so first, suggests a task that can, and asks before it writes.

### Prompts to copy

Change the parts in square brackets.

**A new rubric**

> Write a rubric for this competency: [C4, Assess whether a test result supports a business claim]. Bloom level [Evaluate], target [Proficient]. The task: [each student gets a dataset and a manager's claim, runs the test alone, and writes a one-page memo]. [A panel of three managers] reads the memos.

**Fix a rubric**

> Our rubric for [C2] is attached, with the task we use. Fix it, and tell me what you changed and why.

**From a curriculum map**

> Here are the mastery points from our curriculum map. Write a rubric for each one. The tasks are [described in the attached outline].

**If your assistant does not pick the skill up**, name it:

> Use the colony-mastery-rubric-builder skill. [Then your request.]

### What you get back

- A header: the competency, its Bloom level, the task and the target level.
- The rubric: 3 to 5 rows, each judging one sub-skill, with a descriptor at every level that names what a scorer sees.
- Scoring rules: weights, the passing rule, and what to do with a borderline score.
- A table showing which part of the competency each row measures, and any part no row measures.
- A calibration plan: which sample pieces of work to collect, and how two or more scorers compare scores before the rubric counts.

### Prompts for after

> Our managers cannot judge the statistics. Split the rows between the instructor and the panel.

> Make it three levels, not four: [Not yet, Meets, Exceeds].

> Row B is too hard to score from a one-page memo. What should we ask students to include?

### What it will not do

- Score learners' work or rate people, even if you attach the work. It can say whether a sample is clear enough to use as a scoring example.
- Choose a grading platform or change grades anywhere.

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

Tested on 28 December 2026 with Claude Sonnet: 54 of 54 checks passed with the skill, 44 of 54 without it. 3 prompts, 3 runs each, marked by a separate grader that did not know which answers had the skill. Picked up on 8 of 8 requests it should be, and on 0 of 8 it should not. That check was run live on 28 December 2026: each request 3 times, with its sample file in the folder and the four Colony skills installed. A request counts when 2 of 3 runs agree. One assistant only. The prompts and checks are in `evals/`.

## License

MIT. See `LICENSE`.
