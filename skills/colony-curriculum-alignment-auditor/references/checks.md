# Alignment checks, with examples

## 1. Coverage

| Finding | Example | Usual fix |
| --- | --- | --- |
| Standard with no competency | BA-3 ethics is in the program standards; no competency cites it. | Add a competency, or record that this course doesn't claim BA-3. |
| Competency with no standard or outcome | "Format pivot tables" traces to nothing claimed. | Trace it to an outcome, or demote it to a behavior under another competency. |
| Outcome with no mastery assessment | PO2 communication has competencies, but none is marked M. | Add a scored mastery point. |

## 2. Vertical alignment (across modules)

| Pattern in a row | Meaning | Severity |
| --- | --- | --- |
| `— — M` | Assessed, never taught | Critical |
| `I D —` | Never proven | Major, or Critical if a claimed outcome depends on it |
| `I — —` | Introduced and dropped | Minor |
| `I M` (adjacent) | No guided practice before mastery | Major |
| `M D` | Mastery before development | Major |

## 3. Horizontal alignment (competency ↔ assessment ↔ rubric)

Compare the competency's verb and Bloom level with what the assessment makes the learner do, then
with what the rubric's Proficient column rewards.

| Competency | Assessment | Verdict |
| --- | --- | --- |
| Evaluate test results to support a decision | 10 multiple-choice recall items | Misaligned: recall cannot show Evaluate |
| Evaluate test results to support a decision | Memo recommending an action from the results | Aligned |
| Configure a sandbox with sample data | Written description of the steps | Weak: describes, doesn't perform |
| Present a recommendation to a panel | Rubric rows: slide design, font, timing | Misaligned: scores form, not the recommendation |

Bloom levels, lowest to highest: Remember, Understand, Apply, Analyze, Evaluate, Create. An assessment
below the competency's level is misaligned. One above it is aligned but costs more to score.

## 4. Rubric quality

Flag: vague modifiers (good, some, adequate, clear, thorough); two sub-skills in one row; levels that
change several things at once; no target level; Proficient that doesn't describe the competency's verb;
no calibration plan.

## 5. Load

- More than 8 competencies in a course, or 15 in a program: tracking bloat; suggest merges.
- Fewer than 5 in a course: data too coarse to act on, or missed source areas.
- A single assessment holding more than 3 or 4 mastery points: hard to score each credibly.
