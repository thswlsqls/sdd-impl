<!-- Issue draft. /sdd-impl:validate sends everything after the first "# title" line and before the helper comment to `gh issue create`.
Body in config conventions.language.docs. No local paths, no .sdd-impl/ paths, no pipeline jargon (AC, plan, slice).
Length ≤ config doc_limits.issue_max_words. Delete this comment. -->

# {type}({scope}): {summary}

## Goal
{what and why — 1–2 sentences}

- Input: {links to docs in the repo · related issue #N}

## Done when
- [ ] {one line per acceptance criterion of this slice}

## Out of scope
{or "None"}

<!-- ── sdd-impl submit helper (not part of the GitHub body)
work-key: {slice-key}
plan: {output_dir}/{work-key}/plan.md (slice s{i})
branch: {type}/{slug}
-->
