# Competency Map Builder

Turn standards, job roles, product docs or an existing syllabus into a versioned competency map:
measurable, verb-led competencies, each traced to its source and to an outcome, with proficiency levels
and evidence.

## How to use it in a prompt

Once the skill is installed, you do not call it by name. Ask your assistant for a competency map and
attach or paste your material. The assistant picks the skill up from what you ask.

### Have these ready

| What | Examples |
| --- | --- |
| **Context** | K–12, higher ed, corporate training, customer education, certification |
| **Scope** | One course, a whole program, one role, one product area |
| **Sources** (at least one) | The standards, a job description, procedures, product docs, a syllabus, or an older map |
| **Outcomes** | What the program is for: a business number, an accreditation outcome, a program goal |

Attach the sources or paste them in. The skill works only from what you give it. If you name a standard
without its text, it asks for the text.

### Prompts to copy

Change the parts in square brackets.

**A course**

> I teach [BUS 240]. Our accreditor wants a competency map for the course, tied to the program
> standards. The standards and the syllabus are attached. The program outcomes are [PO1 and PO2 in the
> file].

**A job role**

> Build a competency map for a [Tier 2 customer support agent]. The job description and our
> troubleshooting procedure are attached. Outcomes: [cut escalations by 20%, ramp new agents in 6 weeks].

**A standards framework**

> Unpack these [NICE framework] statements into competencies for a [6-week onboarding program for new
> SOC analysts]. The statements, with their IDs, are pasted below. Goal: [analysts work tickets alone by
> week 6].

**Refresh a map you already have**

> Refresh the attached competency map, version [1.2], for a [sales engineer]. The product added [an AI
> module], and its docs are in the same file. Tell me what you added, changed and retired, and why.

**If your assistant does not pick the skill up**, name it:

> Use the colony-competency-map-builder skill. [Then your request.]

### What you get back

- A short summary: how many competencies, what needs your decision, and open questions for your
  subject-matter experts.
- The map: 5 to 8 competencies for a course, or 10 to 15 for a program, grouped into domains. Each one
  has an action verb, a Bloom level, behaviors at four levels, a target level, the evidence that would
  show it, the source it came from and the outcome it serves.
- A coverage table: every source line, and the competencies it produced, or "not covered" and why.
- Flags: competencies that serve no outcome, sources nothing covers, and levels it had to draft.
- A YAML block at the end, so another skill or tool can read the map without retyping.

A full map runs to about 2,500 words.

### What it will ask you

If context, scope, sources or outcomes are missing, it asks for all of them in one message and waits.
It does not write a map from general knowledge. A map that cites nothing gives you nothing to check.

### Prompts for after the map

> Merge C3 and C4. They share a verb and an object.

> Our scale has three levels: Novice, Practitioner, Expert. Redo the behaviors on that scale.

> The target for C6 should be level 2 for new hires. Change it and bump the version.

> Give me only the flags and the open questions, as a list I can send to our subject-matter experts.

### What it will not do

- Score or rate people, even if you ask. It can say what evidence a manager could gather.
- Pick courses, vendors or tools.
- Fill a gap with a guess. It flags the gap.

Do not paste personal or confidential employee data.

## What comes next

A map does not put modules in order or say how mastery is scored. In backward design those steps follow,
and The Colony has a skill for each. Each one reads the YAML block at the end of your map.

1. **colony-curriculum-alignment-matrix**: places each competency across your modules as introduced, developed or mastered.
2. **colony-mastery-rubric-builder**: writes a scoring rubric for each mastery point.
3. **colony-curriculum-alignment-auditor**: checks the map, the matrix and the rubrics for gaps.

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

- Google Drive connector (MCP), optional
- SharePoint connector (MCP), optional

## Tested

Tested on 28 December 2026 with Claude Sonnet: 77 of 78 checks passed with the skill, 34 of 78 without it. 5 prompts, 3 runs each, marked by a separate grader that did not know which answers had the skill. Picked up on 8 of 8 requests it should be, and on 0 of 8 it should not. That check was run live on 28 December 2026: each request 3 times, with its sample file in the folder and the four Colony skills installed. A request counts when 2 of 3 runs agree. One assistant only. The prompts and checks are in `evals/`.

## License

MIT. See `LICENSE`.
