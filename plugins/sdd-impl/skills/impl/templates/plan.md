<!-- Written by /sdd-impl:impl, read by /sdd-impl:validate (acceptance criteria come from this file).
- Write N/A for empty sections. One line = one fact. Acceptance criteria must be checkable by a test or by the diff.
- Words above "## Slices" ≤ config doc_limits.plan_max_words (× number of tasks). Delete this comment in the final file. -->

# Plan: {title} ({work-key})

- Input: {task file path(s) | doc path(s) | issue #N}

## Requirements
- {what and why}

## Acceptance criteria
- AC1: Given {X}, it returns {Y}.
- AC2: {doc/config wording} (checked by diff)

## Decision gates
- K1: {condition} — pass: {metric} {number} — check: {command}
- N/A

## Contract impact
- {config contract_checklist id}: applies | does not apply — {reason}

## Out of scope
- {what this work does not do}

## Decisions
- Q {question} → {answer} ({evidence file:line | user | unattended: recommended option | changed from prompt recommendation: evidence})

## Slices
| Slice | Criteria | Files (gist) | Est. prod | Branch | Commit | Run | PR | State |
|---|---|---|---|---|---|---|---|---|
| s1 | AC1, AC2 | {…} | {n} | | | | | planned |

<!-- State: planned → pushed (impl) → submitted (validate, PR filled) → merged | closed (next run checks with gh) -->

## Change log
- {date} {what changed and why}
