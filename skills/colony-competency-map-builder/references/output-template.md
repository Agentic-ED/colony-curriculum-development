# Output template

Use these headings in this order. Replace the angle-bracket text. Drop "Changes" for a new map.

```markdown
# Competency map: <role, course or program>

| | |
| --- | --- |
| Version | <0.1.0, or bumped> |
| Owner | <owner, to assign> |
| Context | <e.g. customer education, higher ed> |
| Scope | <course, program, role, product area> |
| Sources | <list with IDs and versions> |
| Outcomes | <O1 …, O2 …> |
| Scale | 1 Emerging · 2 Developing · 3 Proficient · 4 Exemplary (or the scale given) |
| Changelog | <version · date · one line> |

## Competencies

<count> competencies in <count> domains.

### Domain A: <name>

| ID | Competency | Bloom | Target | Evidence | Source | Outcome |
| --- | --- | --- | --- | --- | --- | --- |
| C1 | <verb + object + context> | Analyze | 3 | <work sample, observation…> | JD-4, SOP-3 | O1 |

**C1 behaviors by level**
1. <observable behavior>
2. <…>
3. <…> (target)
4. <…> `draft, to confirm`

## Traceability

### Source coverage

| Source ID | Statement (short) | Competencies |
| --- | --- | --- |
| SOP-6 | Escalate only with a full form | C5 |
| JD-7 | Write KB articles | C7 |
| NICE K0001 | … | not covered: out of scope for this course |

### Flags

- <C7 traces to no named outcome.>
- <Known Errors table is referenced but not provided.>
- <Levels 1 and 4 for C2–C4 are drafts.>

## Changes from <old version>

| Change | ID | Reason | Source |
| --- | --- | --- | --- |
| Added | <new ID, next in the old scheme> | New AI module | DOC-1, DOC-3 |
| Reworded | B2 → C5 | "Understands" is not observable | — |

## Open questions for subject-matter experts

1. <…>

## Handoff

```yaml
map: <slug>
version: <x.y.z>
scale: [Emerging, Developing, Proficient, Exemplary]
outcomes: {O1: "<…>", O2: "<…>"}
competencies:
  - id: C1
    domain: A
    statement: "<…>"
    bloom: Analyze
    target: 3
    evidence: "<…>"
    sources: [JD-4, SOP-3]
    outcomes: [O1]
    flags: []
```
```

Keep the handoff block in sync with the tables. The alignment matrix and rubric steps read it.
