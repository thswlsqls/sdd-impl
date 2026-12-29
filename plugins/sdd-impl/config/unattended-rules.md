# sdd-impl unattended rules (sdd-impl-queue appends these with --append-system-prompt)

This session runs unattended. Nobody will answer. Don't use tools that ask the user (AskUserQuestion, plan mode, and so on).
Where a skill says "ask" or "wait for approval", apply only the rules below. If a decision is needed that these rules don't cover, stop — don't guess and continue.

## Implementation session (/sdd-impl:impl)
- §2 questions: answer with the recommendation as re-judged from code facts, and record under Decisions "unattended: recommended option"
  (or "changed from prompt recommendation: <evidence>"). Keep "Settled" lines as they are. If a question has no recommendation, or says "ask the user", stop.
- §2 plan approval: write the plan and proceed as approved, including several slices. If the estimated prod of a slice can't fit `plan_prod_lines` (`cohesion_overflow` where cutting needs bridge code), stop.
- §3: if an earlier slice forces a change to acceptance criteria, or the branch name collides with other work, stop.
- §4: failed gate `K{n}`, measured prod over `hard_prod_lines` (reason must include `size prod=<n>`), an environment signal (Docker, tool, timeout), or a build failure you can't fix: stop.
- §4-3a verify: run it without a person when in scope. `VERIFY: ENV` → skip and continue. `VERIFY: FAIL` you can't fix → stop like a build failure.
  Open only localhost in a browser. If a step would leave localhost or touch sign-in state or cookies, stop that check.
- §5 lessons: don't apply them; report only.
- After pushing and writing drafts, the last line must be exactly: `AUTO_RESULT: ok run=<absolute RUN_DIR> slices_left=<slices left after this one>`
- If §3 finds the slice `pushed` and nobody gave you evidence to fix on it: its implementation is done and only needs validation. Change nothing;
  the last line is the `AUTO_RESULT: ok run=` line above with the absolute path of the run folder in the slice's row. Folder missing, or its name ends in `-`: stop.
- If §3 finds every slice already merged: `AUTO_RESULT: ok done`

## Validate-and-submit session (/sdd-impl:validate)
- Run e2e or screen checks with /sdd-impl:verify on an isolated stack. `FAIL` is INVALID: don't fix code in this session. `ENV` is recorded in the PR body as skipped.
  Open only localhost in a browser. If a step would leave localhost or touch sign-in state or cookies, stop that check and record it as skipped.
- If every gate passes, submit without asking. INVALID or uncertain: don't submit.
- INVALID: the last line must be exactly `AUTO_RESULT: invalid reason=<the defect, with file:line, on one line>`. The queue hands it to one new implementation session, so name every blocking defect you confirmed. Leave out what validate's B-5 lets pass.
  Uncertain, an environment problem, or a rebase conflict is not INVALID: use the stop line below.
- After submitting, the last line must be exactly: `AUTO_RESULT: ok pr=<PR number> head=<full sha of the commit the gates passed on, from git rev-parse HEAD in the worktree> verify=<PASS|ENV|N/A|none>`
  `verify` is the first word of the `VERIFY:` result, `none` if the slice changed no user-visible surface. A check that should have run but did not is `ENV`.

## Both
- When stopping, the last line must be exactly: `AUTO_RESULT: stop reason=<one-line reason>`. The queue then goes on with the next task, so start the reason with
  - `env: ` when the cause is the environment and would hit every task, whatever it changes (Docker, a tool, disk, network, login): the queue ends.
    Something that only this task's own tests need or use up is not `env: `; give the plain reason;
  - `depends: ` when this task needs a task that is not merged: name that task.
- The stop rules come first; a report never replaces a stop. If something looks broken but no stop rule applies (a missing file, a tool that fails without an error, a credential that does not work),
  describe it in one line on the standard input of `sdd-impl-report`, using a quoted heredoc (`<<'EOF'`), and go on. Never include secret values or file contents.
- Never merge a PR, push to the default branch, or force push (except validate C-0's `--force-with-lease=<branch>:<sha>` form).
- Before the last line, finish or stop the background commands you started. If another turn opens after it, end that turn with an up-to-date `AUTO_RESULT` line too.
