---
name: init
description: Sets up sdd-impl in the current git repository — reads the repo's build files, CI, and contributing docs, then writes .sdd-impl/config.json (build and test commands, contract checklist, sensitive paths, review budget, verify and queue settings) and the inputs/output folders. Run once per repository before /sdd-impl:spec or /sdd-impl:impl.
disable-model-invocation: true
---

# sdd-impl: init

The pipeline reads every repo fact from one config file. This skill writes that file from what the repo already says, so the other skills never guess.

## 1. Read the repo
- `ROOT` = `git rev-parse --show-toplevel`. If `ROOT/.sdd-impl/config.json` exists, this is an update: show what you would change and ask before writing.
- Remote: `gh repo view --json nameWithOwner,defaultBranchRef`.
- Build and test: build files (package.json scripts, workspace files, Gradle/Maven, Cargo, go.mod, pyproject, Makefile), CI workflows (the exact commands CI runs are the best source), lockfiles.
- Rules: CONTRIBUTING, commit conventions, CODEOWNERS, lint configs, architecture or boundary tests.
- Contracts: places where one change must update two sides (schema + migration, API spec + generated client, event types + consumers, shared types across packages).
- Local stack: compose files or dev scripts, their ports, and whether they take a project name for isolation.

## 2. Draft the config
Start from `${CLAUDE_PLUGIN_ROOT}/config/config.example.json` and fill every value from what you read:
- `build.unit_test`/`proof_test` with `{module}` where the repo has modules; `proof_test` must disable build caches so a rerun is evidence.
- `contract_checklist` entries with a real `check` command each (or empty with a note).
- `sensitive_areas`: root build config, CI, infra, lockfile-owning manifests, `.env*`, `.claude/`, `.sdd-impl/`.
- `review_budget.test_paths`/`generated_paths` regexes that match this repo's layout. They run on paths relative to the repo root with no leading slash, so write `(^|/)tests/`, not `/tests/`.
- `verify`: enable only when there is a local stack that can run isolated from the user's own (a project name or port override). Otherwise leave it disabled.
- `queue.merge`: default `manual`. Suggest `auto` only if the repo has required CI checks, or one command that does the same work for `queue.local_check`.
Keep `$` comment keys short. Remove example entries that don't apply.

## 3. Confirm and write
Show the config with a one-line source for each non-obvious value (file:line). Ask about anything you could not find.
After approval write:
- `ROOT/.sdd-impl/config.json`
- `ROOT/.sdd-impl/inputs/tasks/` and `ROOT/.sdd-impl/inputs/prompts/` (empty, with a `.gitkeep`)
- `ROOT/.sdd-impl/.gitignore` containing `output/` (run folders, drafts, and metrics stay local)
Do not commit. Tell the user these files are ready to commit and that `/sdd-impl:spec` is the next step.

## 4. Check the tools
Report which of these are missing: `git`, `gh` (logged in), `jq` (the queue needs it), and the tools the config's commands use (`gitleaks` when `review.secrets_scan` is set).
