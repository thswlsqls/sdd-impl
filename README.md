<p align="right">
  <strong>English</strong> | <a href="./README.ko.md">한국어</a> | <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="sdd-impl" width="240">
  </picture>
</p>

<p align="center">
  A thin layer that gets the most out of Claude Code
</p>

A Claude Code plugin that turns written specs into merged pull requests. You write a task/prompt spec pair. One session reads the code, plans, cuts the work into PR slices a reviewer can read at once, and implements one slice in a git worktree. A second session, with a fresh context, re-checks the slice against the plan, the diff, and a cache-free rebuild before it opens the issue and PR. A queue runs tasks back to back, unattended.

## Intent and measured results

Give a coding agent a long piece of work, and a person has to check each session's result and start the next one. sdd-impl was built so that once you have written the specs, implementation, validation, and PRs keep going while you are away.

> [!NOTE]
> **First principle: get the most out of the model provider's coding-agent harness, and gain from every upgrade to it.**
> sdd-impl does none of the agent's work. Design, coding, and testing stay in Claude Code's own main loop, and it hands off reading only when that helps. There are no role subagents and no pinned model or effort. The plugin only shapes what the agent is given and when, so each model and harness release carries straight through.

| Problem | What sdd-impl does | What the measurements confirmed |
|---|---|---|
| A person has to start the next step after every session | **Unattended queue**: reads the one result line (`AUTO_RESULT`) each session leaves and moves on to the next slice or task. When it stops, it records why | In the predecessor's records, 1,269 of 1,563 points where a session ended (81%) were passed automatically. sdd-impl's queue ran and merged an independent task even after two earlier tasks had stopped |
| A large change is hard to handle in one go | **Slicing**: PR boundaries are set after reading the code, to fit a review budget (`review_budget`). Each slice has one branch, one worktree, and one PR | When 2 small test tasks were sliced, the actual slice size was 1.06 times the estimate (median), and 1.45 times at most |
| Defects remain even when the implementing session says it is done | **Fresh-session re-check**: a session that shares no context with the implementer checks again. Only it may open issues and PRs | In the predecessor's records, defects were found in 71 of 565 finished implementations (13%) before a PR was opened. sdd-impl's validation sessions listed all 5 behavior problems they had confirmed and let through (3 PRs) in the PR bodies |
| When a spec is ambiguous, the agent guesses | **Task/prompt pair**: gives the sessions the goal, acceptance criteria, what to read first, questions with recommended answers, and decisions already made | It stopped on an ambiguous test task, and took the same task with a recommended answer through to merge |
| An unattended run could merge a risky change | **Merge gate**: merges only after confirming the required checks, the sensitive paths, and the validated commit | All 58 queue tests, including those for the merge gate, passed. A real queue run refused to auto-merge a PR that changed `.github/` |

"The predecessor's records" are the run records, from November 2026 on, of the private pipeline sdd-impl grew out of. An AI model judged what counted as a defect in them. The other results come from running sdd-impl v0.1.7 and the code that went into v0.1.10 in December 2026.

## How it works

```mermaid
flowchart TD
  I["/sdd-impl:init<br/>.sdd-impl/config.json"] --> S["/sdd-impl:spec<br/>task + prompt"]
  S --> P["/sdd-impl:impl<br/>plan + slices"]
  P --> A{{"Approve the plan<br/>(once)"}}
  A --> W["Implement one slice<br/>in a worktree<br/>tests, push, drafts"]
  W --> V["/sdd-impl:validate<br/>fresh session<br/>5 gates"]
  V -->|VALID| PR["Issue + PR"]
  V -->|INVALID or uncertain| R["Report evidence<br/>nothing submitted"]
  PR --> M["Merge<br/>manual or auto"]
  M -->|slices left| W
```

| Step | Command | What it does |
|---|---|---|
| 0 | `/sdd-impl:init` | Reads the repo's build files, CI, and contributing docs, and drafts `.sdd-impl/config.json` (saved after your approval) |
| 1 | `/sdd-impl:spec <design doc \| issue=#N \| text>` | Writes task/prompt pairs: acceptance criteria, constraints, questions with recommended answers |
| 2 | `/sdd-impl:impl task=01` | Shows the plan and slices for one approval, implements one slice in a worktree, pushes it, and leaves issue/PR drafts |
| 3 | `/sdd-impl:validate <run folder>` in a new session | Runs 5 gates, then opens the issue and PR |
| 4 | `/sdd-impl:queue 01 02+03` or `sdd-impl-queue 01 02+03` in a terminal | Repeats 2 → 3 → merge for each task, unattended |

`/sdd-impl:verify` is called by impl and validate when `verify.enabled` is on. It starts an isolated local stack, walks the changed flow in a browser or with requests, runs the e2e command, and always tears the stack down. If another stack is using the lock or a port, it waits (`verify.wait_min`, 30 minutes by default) and then skips the check. The PR says so, and so does the queue's `summary.log`. With `verify.required` true, `merge=auto` leaves such a PR to a person.

<details>
<summary>Slice lifecycle</summary>

The plan's slice table is the only state. The next run reads it and refreshes PR states with `gh`, so a slice never starts before the previous one is on the default branch.

```mermaid
stateDiagram-v2
  direction LR
  [*] --> planned
  planned --> pushed: impl pushes the branch and writes drafts
  pushed --> submitted: validate passes the gates and opens the PR
  submitted --> merged: a person or the queue merges
  submitted --> closed: closed without merge
  merged --> [*]
```

Slices are cut where a reviewer can judge a group of acceptance criteria on its own. Estimated production lines per slice stay under `plan_prod_lines` (320 by default; measured size usually comes out about 1.25× the estimate). Measured size over `hard_prod_lines` (500) stops the session.

</details>

<details>
<summary>Validation gates</summary>

The validation session exists so it does not inherit the implementer's confidence. It checks the drafts' claims only against the diff and the build, and fails only on evidence.

```mermaid
flowchart TD
  A["A. Pin the target<br/>branch, commit, push"] --> B1["B1. Drafts vs plan vs diff<br/>every criterion implemented and tested"]
  B1 --> B2["B2. Branch hygiene<br/>no .sdd-impl/ files, staleness"]
  B2 --> B3["B3. Proof build<br/>caches off, named tests ran"]
  B3 --> B4["B4. Submission format<br/>titles, placeholders, length"]
  B4 --> B5["B5. /code-review + secrets scan"]
  B5 --> D{Verdict}
  D -->|VALID| C["C. Rebase if stale<br/>open issue + PR"]
  D -->|INVALID| X["Report the defect<br/>branch and drafts untouched"]
  D -->|uncertain| H["Ask a person<br/>the task stops"]
```

A bug that the code review confirms blocks the PR when it breaks a requirement, harms data or access, or happens in normal use. Other confirmed bugs go to the PR body under "Known limits". When a slice is validated again after a fix, bugs that were there before the fix block only if they harm data or access, or make a criterion fail on its main case.

Port in use, Docker or a tool missing, or a timeout is the environment, not a defect: the verdict is uncertain, never a pass.

</details>

## Unattended queue

```mermaid
sequenceDiagram
  participant Q as sdd-impl-queue
  participant I as impl session
  participant V as validate session
  participant G as GitHub
  Q->>I: claude -p "/sdd-impl:impl task=NN" + unattended rules
  I->>G: push the slice branch
  I-->>Q: AUTO_RESULT: ok run={dir} slices_left={n}
  Q->>V: claude -p "/sdd-impl:validate {dir}"
  V->>G: open issue + PR
  V-->>Q: AUTO_RESULT: ok pr={number} head={sha}
  Q->>G: is this the run's PR? (head branch, base, author)
  alt queue.merge = auto
    Q->>G: wait for checks, merge pinned to the checked head
  else queue.merge = manual
    Q->>G: poll until a person merges
  end
  Q->>Q: next slice, then next task
```

- Each session gets [unattended-rules.md](plugins/sdd-impl/config/unattended-rules.md) through `--append-system-prompt`. Every point where a skill would ask becomes "adopt the recommendation" or "stop".
- Blocked tools: `gh pr merge`, force push (except validate's `--force-with-lease=<branch>:<sha>`), pushes to the default branch, wakeups and monitors. The implementation session also cannot run `gh issue/pr create` or `git add -A`/`.`.
- After each merge the queue removes the slice's worktree, local branch, and remote branch (`queue.cleanup_merged`, on by default). It removes each only when it is still at the merged PR head and the worktree has no uncommitted changes; otherwise it keeps it and logs why. A failed cleanup never stops the queue.
- If the plugin was updated after your shell was opened, `sdd-impl-queue` may still be the old one. It checks which version new sessions load and lets that version's queue run instead. Update between queues, not during one: sessions started after the update would get the new skills with the old queue.
- Sessions run without auto memory (`queue.auto_memory`, off by default), so stale MEMORY.md status lines cannot contradict gh and the plan's slice table.
- When validate finds a slice INVALID, the queue gives the evidence to one new implementation session and validates the fix in another new session. A second INVALID on that slice stops the task. With `queue.fix_invalid` false the first one does, so a person can look before anything is changed. The evidence is kept: when the slice is validated again, in this queue or a later one, the new session gets it. Running the task again without a change to that slice stops at once.
- Anything else that does not end in a merge stops that task, and the queue goes on with the next one. A task that depends on a stopped one stops itself. The queue ends on a usage limit, an environment problem, or two task stops in a row; a PR left for a person because it changes a sensitive path does not count as one. `summary.log` gives each reason and ends with the tasks that stopped or did not run, and the number of problems that sessions reported without stopping (`reports.tsv` in the same folder). Fix the cause and run those tasks again. When a task can be picked up midway, a `resume:` line under its stop gives the command to paste (its variables are explained in the header of `sdd-impl-queue`).

### Merge gate

The PR number comes from model output, so the queue checks it against GitHub before it waits or merges.

```mermaid
flowchart TD
  S["AUTO_RESULT: ok pr=N head=SHA"] --> O{"This run's PR?<br/>head branch = draft branch<br/>base = default branch<br/>author = gh login"}
  O -- no --> STOP(["Stop the task"])
  O -- yes --> M{"queue.merge"}
  M -- manual --> W["Wait until a person merges"]
  M -- auto --> F{"Full file list read?<br/>no sensitive path?<br/>head = the commit validate checked?"}
  F -- no --> STOP
  F -- yes --> C{"Checks on the pinned head<br/>every required name SUCCESS"}
  C -- no --> STOP
  C -- yes --> G["gh pr merge --match-head-commit"]
  C -- "CI gave no result,<br/>queue.local_check is set" --> L{"Run it on the pinned head<br/>in its own worktree"}
  L -- fails --> STOP
  L -- passes --> G
```

`queue.local_check` is one command that does what your CI does. The queue runs it only when CI gave no result: the repository requires no checks and none failed, or the required checks never started because of a GitHub billing problem. A check that ran and failed always stops the task. The command runs on the PR's commit with the default branch merged in, so two PRs that only break together are caught; if they conflict, the task stops. It runs the PR's code on your machine, as validate already does.

> [!IMPORTANT]
> The deny list is a guard, not a security boundary: a prefix rule can be sidestepped by a differently shaped command. Protect the default branch on the server (no direct pushes, required checks, reviews where you can), and give the sessions a token that cannot push to or merge into it.

## Requirements

- Claude Code 2.1.332 or later
- `git`, `gh` (logged in), `jq`, `bash`, `perl`
- `gitleaks` when `review.secrets_scan` is set (on by default)
- A GitHub repository. `queue.merge=auto` also needs required CI checks, or a `queue.local_check` command

## Installation

```bash
claude plugin marketplace add thswlsqls/sdd-impl
claude plugin install sdd-impl@sdd-impl
```

For a team repository, add this to the repo's `.claude/settings.json`. It does not install anything by itself: each person runs `claude plugin install sdd-impl@sdd-impl --scope project` once.

```json
{
  "extraKnownMarketplaces": {
    "sdd-impl": { "source": { "source": "github", "repo": "thswlsqls/sdd-impl" } }
  },
  "enabledPlugins": { "sdd-impl@sdd-impl": true }
}
```

Plugin option `worktree_root` (optional) sets where worktrees go on your machine. Set it with `/plugin configure sdd-impl@sdd-impl` or `claude plugin install sdd-impl@sdd-impl --config worktree_root=<dir>`.

## Project files

```
<repo>/.sdd-impl/
├── config.json          # repo facts: build/test commands, contract checklist, sensitive paths, review budget, verify and queue
├── inputs/tasks/        # task-NN-*.md
├── inputs/prompts/      # prompt-NN-*.md
├── .gitignore           # output/
└── output/              # (not in git) <work-key>/plan.md, <run>/{issues,prs}/, _queue/ logs, _metrics.tsv
```

| Config block | What it holds |
|---|---|
| `project`, `paths` | Repo slug, default branch, code root, where inputs, outputs, and worktrees live |
| `build` | Unit test, cache-free proof test, full build and when to run it, dependents of a module |
| `contract_checklist` | Places where one change must update two sides in the same commit, each with a check command |
| `conventions`, `sensitive_areas` | Commit title format, languages, test and lint rules; paths not to touch without a spec |
| `review_budget`, `doc_limits` | Slice size limits; issue, PR, and plan length limits |
| `verify`, `review` | Isolated stack commands and e2e; code review level by path, secrets scan |
| `queue` | Merge mode, required checks, local check, permission mode, optional model/effort pin, caps |

The full example with comments is [config.example.json](plugins/sdd-impl/config/config.example.json). Keys starting with `$` are comments.

## Repository layout

```
.claude-plugin/marketplace.json     # this repo is a one-plugin marketplace
plugins/sdd-impl/
├── .claude-plugin/plugin.json
├── skills/{init,spec,impl,validate,verify,queue}/SKILL.md
├── skills/impl/templates/          # plan.md, issue.md, pr.md
├── skills/spec/templates/          # task.md, prompt.md
├── bin/sdd-impl-queue              # on the Bash tool's PATH while the plugin is enabled
├── bin/sdd-impl-size
├── bin/sdd-impl-report             # sessions report problems that did not stop them
├── bin/sdd-impl-stack              # one local verify stack at a time: waits, locks, takes it down
└── config/{config.example.json,unattended-rules.md}
```

## Status and limitations

- v0.1. Tested: plugin and marketplace validation, install from GitHub, headless skill loading, and a queue run on a scratch repository through impl (push, drafts) and validate (gates). The merge gate is unit-tested with stubbed `gh` responses.
- Run end to end on a real GitHub repository ([thswlsqls/sdd-impl-e2e](https://github.com/thswlsqls/sdd-impl-e2e), 2026-11-30) with the installed plugin: 2 queued tasks, the second depending on the first. Validate opened each issue and PR, and the queue merged both on a green required check, pinned to the checked commit. About 6 minutes and $2.3 in Claude usage for 4 sessions.
- `sdd-impl-queue` is a bash script tested on macOS. It uses only portable tools (`perl -pi` instead of `sed -i`), but Linux has not been tried.
- One slice at a time per task: a slice starts only after the previous one is merged.

## Development

```bash
claude --plugin-dir ./plugins/sdd-impl              # load without installing
claude plugin validate . --strict                     # marketplace
claude plugin validate ./plugins/sdd-impl --strict    # plugin
SDD_IMPL_PLUGIN_DIR=$PWD/plugins/sdd-impl plugins/sdd-impl/bin/sdd-impl-queue 01   # queue with the dev copy
```

Bump `version` in `plugin.json` with every release; installed copies update only when it changes.

## License

[MIT](LICENSE)
