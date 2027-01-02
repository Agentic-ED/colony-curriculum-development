---
name: colony-competency-map-builder
description: "Turn standards, job roles, product docs or an existing syllabus into a versioned competency map: measurable, verb-led competencies, each traced to its source standard and to an outcome, with proficiency levels and evidence. Use when starting or refreshing a curriculum, a certification, a customer or partner education program, or an enablement path; when someone asks to unpack or deconstruct a standards framework (NICE, ABET, Common Core, NGSS, a vendor exam blueprint) into competencies; or when they ask what learners or employees must be able to do."
license: MIT
compatibility: "Can use these MCP connectors: Google Drive, SharePoint."
metadata:
  guild: colony
  creature: beaver
  stage: analyze
  risk: R1 # Reads; blast radius: only you
  version: "0.2.0"
  icon: "map"
---

# Competency Map Builder

Build the first link in a backward-design chain: **sources → competencies**. A source says what matters
(a standard, a role, a product, a syllabus). A competency says what a learner can *do*, in terms you can
observe and score. This skill produces the competency map that later steps build on: an I-D-M alignment
matrix, mastery rubrics, and an alignment audit.

Everything in the map must trace two ways: **back** to a source, so a reviewer can check it, and
**forward** to an outcome, so the program can prove it matters. A competency with neither is a guess.

## Inputs

Gather these before you draft. Read `references/source-types.md` for how to read each kind of source.

| Input | Required | Examples |
| --- | --- | --- |
| Context | Yes | K–12, higher ed, corporate L&D, customer education, partner or sales enablement, certification |
| Scope | Yes | One course, a whole program, one role, one product area |
| Sources | Yes, at least one | External standards; role sources (job description, SOPs); product docs; an existing syllabus; output of another skill, such as an earlier competency map |
| Outcomes | Yes | The results the program serves: business metrics, accreditation outcomes, program goals |
| Proficiency scale | No | If none is given, use the four-level default below |
| Existing map | No | Triggers refresh mode (step 7) |

If context, scope, sources or outcomes are missing, ask for them in **one** message and stop. List what
you have and what you need. Do not draft a map from general knowledge of the role or the standard: a map
that sounds right but cites nothing gives the curriculum team nothing to check.

If the person names a standards framework but does not paste it, ask for the exact statements (or the
version and the strands in scope). Standards change between versions, and recalled wording is not a source.

## Steps

1. **Confirm the frame.** Restate the context, scope, sources and outcomes in three or four lines. Name
   your assumptions. In a live chat, confirm them before going on; if no one can answer, state them and continue.

2. **Inventory the sources.** Give every source statement an ID you can cite: keep the framework's own IDs
   (`NICE T0023`, `CCSS.MATH.6.RP.A.3`), or assign short ones (`JD-3`, `SOP-4`, `DOC-2`, `SYL-M2`).

3. **Deconstruct each statement into competencies.** Standards and job lines are often too broad to score.
   For each one, ask: *what would a person do, with what, to what standard, that shows this?* Write each
   competency as:
   - **ID:** `C1`, `C2`… for a new map. In refresh mode, keep the old map's scheme (`A1`, `B2`…) and
     continue it. IDs stay stable across versions; never reuse a retired one.
   - **Statement:** one action verb from `references/bloom-verbs.md`, the object, and the context or
     condition. "Interpret p-values to support a pricing decision", not "Understand statistics".
   - **Bloom level:** the level of the main verb (Remember … Create).
   - **Source:** the IDs it came from. One competency may cover several statements.

   Example. Standard: "Understand data analysis and statistical inference." Competencies: "C4 Clean a raw
   dataset for analysis (Apply)", "C5 Select a statistical test that fits the data type and question
   (Analyze)", "C6 Interpret test results to support a business decision (Evaluate)".

4. **Group and right-size.** Group competencies into 3 to 7 domains. Aim for **5–8 competencies per
   course** or **10–15 per program**. Above that, merge ones that share a verb and object or demote detail
   to behaviors; below it, check for whole source areas you skipped. Too many makes tracking bloat; too few
   makes the data useless. Say how many you have and why.

5. **Describe performance.** For each competency, write an observable behavior at every level of the
   scale and mark the target level for this audience. Default scale:
   1 Emerging (with help) · 2 Developing (on routine cases) · 3 Proficient (independently; target for most
   roles) · 4 Exemplary (on novel cases, and can coach others).
   When the sources describe only one level, draft the others and tag them `draft, to confirm`. Leave no
   level empty, and use no vague modifiers ("good", "some", "adequate"): describe what someone sees.

6. **Name evidence and trace outcomes.** For each competency give the evidence that would show it at the
   target level, matched to its Bloom level: a recall quiz can show Remember, but not Evaluate or Create;
   those need a work sample, a performance task or an observation. Name the outcome it serves.
   Flag any competency that traces to no outcome, and any source statement that produced no competency.

7. **Refresh mode (existing map given).** Keep the old ID scheme and every ID that still fits. List every competency added, changed,
   retired or merged, with the reason and the source behind it. Fix weak statements ("understands",
   "knows", "is familiar with") but keep their flags if the map gives no evidence or outcome for them.

8. **Version and hand off.** Add an owner placeholder, a version (0.1.0 for a new map; otherwise bump the
   old one: 1.2 becomes 1.3, or 2.0 if competency IDs changed meaning), a one-line changelog entry and
   open questions for subject-matter experts.

## Output

Use the template in `references/output-template.md`. It has five parts:

1. **Header:** title, version, owner, context, scope, sources, outcomes, scale.
2. **Competency table:** ID, domain, statement, Bloom level, behaviors by level, target, evidence,
   source, outcome.
3. **Traceability:** source coverage (each source statement → competencies, or "not covered" and why) and
   flags (untraced competencies, uncovered sources, `draft, to confirm` levels).
4. **Changes** (refresh mode only) and **open questions**.
5. **Handoff block:** the competency list as YAML, in the shape the template gives, so the next step can
   read it without retyping.

Write the map as a document the person can keep. Keep the reply around it short: the counts, the flags
that need a decision, and the open questions.

## What comes next

A map does not put modules in order or say how mastery is scored. Those come next: mapping each
competency across modules as Introduced, Developed or Mastered; writing analytic rubrics for the Mastered
points; and auditing the result for gaps. Mention that these steps follow. Name a specific skill only if
you can see it among the person's skills.

## Limits

- Works only from the material provided. It flags gaps; it does not fill them with guesses.
- Doesn't pick courses, vendors or tools, and doesn't rate or score individual people, even if asked.
  Say so and offer what it can do instead, such as the evidence a manager could gather.
- If asked to read from a connector it doesn't have, it says so and works from what was given.
- Don't paste personal or confidential employee data.
- Stays at risk R1 (reads): it reads files or connected data you point it at, and changes nothing.
