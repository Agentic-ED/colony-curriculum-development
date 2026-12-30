# Changelog

Changes to this skill, newest first. The Guild steward adds a line when a pull request merges.
If you share a changed copy under Apache 2.0, add a line here saying what you changed.

## 0.2.0 · 2026-12-18

- Reads five kinds of source: external standards, role sources, product docs, an existing syllabus, and the output of other skills.
- Breaks broad standards into measurable competencies, each with a Bloom level and an action verb from a bundled list.
- Gives every competency a stable ID and traces it to source IDs and to an outcome, both ways, with a source coverage table.
- Checks that the evidence can reach each competency's Bloom level.
- Aims for 5 to 8 competencies per course and 10 to 15 per program.
- Ends with a YAML handoff block that the alignment matrix and rubric skills read.
- Asks for the text of a standard instead of recalling it.
- Adds `references/` (Bloom verbs, source types, output template) and two test prompts, with checks written for each prompt.
- The README shows how to use the skill in a prompt: what to have ready, prompts to copy, what comes back and what to say next.
- 2026-12-28: tested in full, 5 prompts, three runs each, with and without the skill. Added `evals/triggers.json`. The skill itself is unchanged.
- 2026-12-28: three checks in `evals/evals.json` corrected. One wrongly asked for an outcome on a competency that traces to none.

## 0.1.1 · 2026-12-17

- Gives the source of each competency in the map.
- Drafts every proficiency level, and marks the ones the material did not describe.
- No longer names two skills that do not exist.
- Says so when it is asked to read from a connector it does not have.
- The test prompts come with sample material and say what a good answer is.

## 0.1.0 · 2026-12-05

- First version, built in The Colony.
- 2026-12-28: `evals/triggers.json` rewritten so each request carries its material, and run live. The skill itself is unchanged.
