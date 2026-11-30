<!-- PR draft. /sdd-impl:validate creates the issue first, fills the Closes number, then sends this to `gh pr create`.
Body in config conventions.language.docs. Results (numbers), not claims. Length ≤ config doc_limits.pr_max_words. Delete this comment. -->

# {type}({scope}): {summary}

Closes #{issue}

## Summary
- {what and why. For a contract checklist item, the other side's change too. Sensitive paths touched, if any}

## Tests
- `{command}`: {N tests, 0 failures}
- Done-when ↔ tests: {criterion → test name, ...}

## Manual check
{steps and result, or "None" with the reason}

<!-- ── sdd-impl submit helper (not part of the GitHub body)
work-key: {slice-key}
plan: {output_dir}/{work-key}/plan.md (slice s{i})
branch: {type}/{slug}
commit: {sha}
worktree: {absolute path}
-->
