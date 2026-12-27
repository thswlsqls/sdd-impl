---
name: validate
description: Validate-and-submit session. In a fresh context, re-checks the issue/PR drafts that /sdd-impl:impl left in a run folder against the plan, the diff, and a cache-free rebuild, then creates the issue and PR only if every gate passes. On failure it leaves branch and drafts untouched and reports the evidence. Not for new implementation.
argument-hint: <run folder, e.g. .sdd-impl/output/20261130120000>
disable-model-invocation: true
---

# sdd-impl: validate and submit

This session is separate from the implementation session for one reason: it must not inherit the implementer's confidence.
It checks the drafts' claims only against the diff and the build. It writes no new code and makes no new plan.
It looks only for defects that should block submission (taste and weak suspicion are not failures). It re-runs the build itself instead of trusting the draft's numbers; B-3 names the one exception.

Arguments: $ARGUMENTS

**Irreversible-action boundary**: create an issue/PR only when VALID. Never push to the default branch. The only force push is the C-0 `--force-with-lease` form. Never delete drafts, branches, or worktrees.

## Input
- Run folder (or a draft inside it). Relative paths are relative to the repo root `ROOT` (`git rev-parse --show-toplevel`).
  Not found → ask. A folder name ending in `-` was already submitted: report and stop.
- Config `ROOT/.sdd-impl/config.json`: `project`, `build`, `contract_checklist`, `conventions`, `sensitive_areas`, `doc_limits`, `review`, `verify`, `metrics_file`.
- From the drafts' "sdd-impl submit helper" comment read work-key, plan, branch, commit, worktree. From plan.md read this slice's acceptance criteria, contract impact, out of scope, and decisions.

## A. Pin the target
1. Branch and commit exist: `git -C <ROOT> log --oneline origin/<default_branch>..<branch>` contains the draft's commit and its title matches the draft title. Extra commits the draft doesn't know: check why (follow-up fixes are fine).
   If the plan's slice row points to another run, these are old drafts: report uncertain and name the latest run.
2. Pushed: `git -C <wt> ls-remote --heads origin <branch>`. Missing, or the remote is an ancestor of HEAD → `git -C <wt> push -u origin <branch>`.
   Remote not an ancestor of HEAD → uncertain (the tested code and the PR code would differ).

## B. Gates (fail only on evidence from code or build)
1. **Drafts ↔ plan ↔ diff**: changed files = `git -C <wt> diff --name-only origin/<default_branch>...HEAD`.
   Every criterion of this slice has an implementation in the diff and a covering test in the commits ("(checked by diff)" criteria by diff lines; criteria that state input → output still need a test).
   Issue "Done when" not matching the criteria, or a PR that names a test that doesn't exist (its "Deleted tests" line aside) → INVALID (false report).
   Touching `sensitive_areas` without a plan decision, deleting tests, or adding skip/disable markers → INVALID (out of scope).
   Deleted tests are fine only when the plan's `Input` asks to remove the behavior and each deleted test checked nothing else. Open the file or issue itself (can't → uncertain): the plan is the implementer's own reading of it.
   If the draft doesn't list them, add a "Deleted tests" line to the PR body's "Tests".
   A contract item marked "applies" without the other side's change → INVALID, unless the plan's decisions narrowed the scope.
2. **Branch hygiene**: any `.sdd-impl/` file in the diff → INVALID.
   Staleness: `git -C <wt> fetch origin && git -C <wt> log --oneline HEAD..origin/<default_branch> -- <changed files>`. Any output → note it and rebase in C-0.
3. **Proof build**: affected modules = modules of the changed files + `build.dependents_command` output (from this worktree, not the draft's list).
   In `<wt>/<build.workdir>` run `build.proof_test` per module (keep its cache-disabling flags), `build.full_build` when `build.full_build_when` holds, and the `check` of every applicable contract item.
   Every test the PR names, except deleted ones, must appear in the run's output or reports, and pass. Missing or failing → INVALID (false pass).
   Port in use, lock held, Docker or a tool unavailable, timeout: environment, not a defect. Report uncertain; never dress it up as a pass. Docs-only slices skip this gate and say so.
   If config `verify.enabled` and a user-visible surface changed, run `/sdd-impl:verify`. `FAIL` → INVALID; don't fix it here. `ENV` → write "skipped" and the reason in the PR body's "Manual check".
4. **Submission format**: issue and PR titles follow `conventions.commit_title` and equal the commit title. The PR body has a `Closes #` placeholder.
   Remove local absolute paths, `.sdd-impl/` paths, and pipeline jargon (AC, plan, slice) from the bodies (outside the helper comment). Over `doc_limits` → remove duplicates first; if only facts remain, keep them.
   Fill every `{...}` placeholder except `Closes` with real values (unfillable → INVALID).
5. **Code review and secrets**: if `review.code_review`, run the built-in `/code-review` once with the slice branch as its target: `/code-review <level> <branch>` (report only, no `--fix` or `--comment`).
   Pass the branch explicitly: this session runs in the main checkout, so a bare `/code-review` compares the default branch with itself and sees an empty diff. If the review reports an empty diff anyway, it reviewed the wrong target — run it again before trusting "no findings".
   Level: all changed paths match `review.level_low_paths` → low; any matches `review.level_high_paths` → high; else `review.level_default`.
   Confirm each finding in code yourself. A confirmed behavior bug → INVALID (with file:line). Style or cleanup suggestions → report only.
   A confirmed behavior problem you let pass because the task or plan allows it or leaves it out of scope → still VALID, but add it to the PR body under "Known limits": what goes wrong and when, with file:line.
   Most serious first, at most 5. The session report is not read in unattended runs; the PR body is what the reviewer sees. Over `doc_limits` → shorten other sections first.
   If `review.secrets_scan` is non-empty, run it in `<wt>` with `{base}` = `origin/<default_branch>`: in the main checkout `HEAD` is not the slice, so the scan would cover nothing and pass. Any finding → uncertain (unattended runs stop; a person decides).

Verdict: all gates pass → VALID → C. Any defect proven by evidence → INVALID → report and end (drafts and branch unchanged). No conclusion → uncertain → ask the user (unattended runs stop).

## C. Submit (VALID only)
0. If B-2 printed staleness: `git -C <wt> rebase origin/<default_branch>`. Conflicts → don't auto-resolve; stop. After a rebase, re-run B-3.
   B-3 fails → don't submit; tell the user the undo command `git -C <wt> reset --hard <pre-rebase HEAD>`. Passes → `git -C <wt> push --force-with-lease=<branch>:<pre-rebase remote sha> origin <branch>`.
1. Issue: look for the same title in `gh issue list -R <repo> --author @me --state open --limit 1000 --json number,title`. Reuse it, else `gh issue create -R <repo> --title "<title>" --body-file <tmp body>`.
2. PR: reuse `gh pr list -R <repo> --head <branch> --state open --json number,url` if present, else replace `Closes` with the real number and
   `gh pr create -R <repo> --base <default_branch> --head <branch> --title "<title>" --body-file <tmp body>`.
3. Record: in the plan's slice table set PR to `#<number>` and State to `submitted` (the queue looks for exactly that). Append `-` to the run folder name (if `<RUN>-` exists, don't; report it).

## D. Report
Per work-key: VALID / INVALID / uncertain, one line of evidence per gate (what you opened or ran).
VALID → issue and PR URLs and per-module rerun results. INVALID → the defect and how to fix it (re-run `/sdd-impl:impl <same input>` with the INVALID evidence).
If config `metrics_file` is set, append one tab-separated line (real tabs) for every verdict, submitted or not. It shows which gates find defects, so copy what this run did; don't guess:
`kind=validate	at=<date +%Y-%m-%dT%H:%M>	work=<WORK_KEY>	slice=<SLICE_KEY>	verdict=<VALID|INVALID|uncertain>	failed_gates=<list|none>	found_by=<list|none>	verify=<PASS|FAIL|ENV|N/A|none>	review_findings=<n|none>	review_blocking=<n|none>	run=<RUN_ID>`
- WORK_KEY is the plan's folder name, SLICE_KEY the draft's file name without `-pr.md`, RUN_ID the run folder name without the trailing `-`.
- `failed_gates`: the gates that failed or reached no conclusion, comma-separated: `target` (A), `plan` (B-1), `hygiene` (B-2), `build` (B-3), `verify` (the screen check in B-3), `format` (B-4), `review` (the code review in B-5), `secrets` (the scan in B-5).
- `found_by`: one entry per blocking defect, comma-separated. Join the gates that each found the same defect with `+`: `plan+review,review` is two defects, one found by both gates and one by the review alone.
- `verify`: the `VERIFY:` result, `none` if it didn't run. `review_findings`: what `/code-review` reported; `review_blocking`: those you confirmed as INVALID; both `none` if it didn't run.

Merging and worktree cleanup are the user's (or the queue's): `git worktree remove <path>`, then merge the PR.
