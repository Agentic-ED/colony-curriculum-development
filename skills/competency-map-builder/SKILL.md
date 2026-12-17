---
name: competency-map-builder
description: "Create a competency map of domains, observable behaviors, proficiency levels, evidence and traced outcomes. Use when starting or refreshing a curriculum for a role."
license: MIT
compatibility: "Can use these MCP connectors: Google Drive, SharePoint."
metadata:
  guild: colony
  creature: beaver
  stage: analyze
  risk: R1 # Reads; blast radius: only you
  version: "0.1.0"
---

# Competency Map Builder

Create a competency map of domains, observable behaviors, proficiency levels, evidence and traced outcomes.

## Inputs

- Use when starting or refreshing a curriculum for a role.
- Optional MCP connectors: Google Drive, SharePoint.
- If something is missing, ask for it before you start.

## Steps

1. Restate the role, scope and target outcomes in two or three lines, and confirm any assumptions.
2. Pull candidate tasks and knowledge from the source material, citing where each came from.
3. Group them into 3 to 7 competency domains, and write each competency as a verb-led "can do" statement.
4. For each competency, add the observable behaviors at each proficiency level and the target level for this role.
5. Name the evidence that would show each competency (work sample, observation or assessment) and the outcome it traces to. Flag any competency that traces to no outcome.
6. If an existing map was given, list what was added, changed or removed, and why.
7. Assign an owner placeholder, a version (start at 0.1.0 or bump the old one) and a changelog entry, then list open questions for subject-matter experts.

## Output

A versioned competency map (domains, competencies, observable behaviors, proficiency levels, evidence and traced outcomes) to use as the base for curriculum design.

## More instructions

- Keep competencies observable. Avoid "understands" and "knows."
- Prefer fewer, sharper competencies over an exhaustive list.
- Hand the map off to curriculum-sequencing or curriculum-mapper for ordering and coverage.

## Limits

- It works only from the material provided. Gaps are flagged, not filled with guesses.
- It doesn't pick courses, vendors or tools, and it doesn't rate individual people.
- Don't paste personal or confidential employee data.
- Stays at risk R1 (reads): reads files or connected data you point it at.
- Does not act beyond that, even if asked.
