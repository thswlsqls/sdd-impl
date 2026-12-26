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

> [!NOTE]
> **First principle: get the most out of the model provider's coding-agent harness, and gain from every upgrade to it.**
> sdd-impl does none of the agent's work. Design, coding, and testing stay in Claude Code's own main loop, and it hands off reading only when that helps. There are no role subagents and no pinned model or effort. The plugin only shapes what the agent is given and when, so each model and harness release carries straight through.

A Claude Code plugin that turns written specs into merged pull requests. You write a task/prompt spec pair. One session reads the code, plans, cuts the work into PR slices a reviewer can read at once, and implements one slice in a git worktree. A second session, with a fresh context, re-checks the slice against the plan, the diff, and a cache-free rebuild before it opens the issue and PR. A queue runs tasks back to back, unattended.

What the plugin adds around the harness, in order of priority:

1. **Unattended queue**: tasks run back to back without a person. Each session ends with one result line (`AUTO_RESULT`), and the queue moves on from it: next slice, next task, or stop with the reason.
2. **Slicing for right-sized context**: PR boundaries are drawn after reading the code, by a review budget (`review_budget`), so each session works on one slice with the context that slice needs. One slice = one branch = one worktree = one PR.
3. **Fresh-session re-check**: the validation session does not share context with the implementer, so it doesn't inherit its confidence. Only it may open issues and PRs.

The task/prompt pair carries the intent into all three: the goal, acceptance criteria, what to read first, open questions with recommended answers, and decisions already made.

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

`/sdd-impl:verify` is called by impl and validate when `verify.enabled` is on. It starts an isolated local stack, walks the changed flow in a browser or with requests, runs the e2e command, and always tears the stack down.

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
- Sessions run without auto memory (`queue.auto_memory`, off by default), so stale MEMORY.md status lines cannot contradict gh and the plan's slice table.
- Anything that does not end in a merge stops that task, and the queue goes on with the next one. A task that depends on a stopped one stops itself. The queue ends on a usage limit, an environment problem, or two task stops in a row. `summary.log` gives each reason and ends with the tasks that stopped or did not run, and the number of problems that sessions reported without stopping (`reports.tsv` in the same folder). Fix the cause and run those tasks again. `SDD_IMPL_IMPL_NOTE`, `SDD_IMPL_RESUME_RUN`, and `SDD_IMPL_RESUME_PR` resume a stopped task (see the header of `sdd-impl-queue`).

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
```

> [!IMPORTANT]
> The deny list is a guard, not a security boundary: a prefix rule can be sidestepped by a differently shaped command. Protect the default branch on the server (no direct pushes, required checks, reviews where you can), and give the sessions a token that cannot push to or merge into it.

## Requirements

- Claude Code 2.1.332 or later
- `git`, `gh` (logged in), `jq`, `bash`, `perl`
- `gitleaks` when `review.secrets_scan` is set (on by default)
- A GitHub repository. `queue.merge=auto` also needs required CI checks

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
| `queue` | Merge mode, required checks, permission mode, optional model/effort pin, caps |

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
