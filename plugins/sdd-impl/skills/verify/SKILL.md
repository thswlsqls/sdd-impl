---
name: verify
description: End-to-end check of a change on an isolated local stack, used by /sdd-impl:impl and /sdd-impl:validate when config verify.enabled is true and a user-visible surface (UI page, HTTP endpoint) changed. Starts the stack from config, drives the flow in a browser or with requests, runs the e2e command, and always tears the stack down. Not for library-only, test-only, or docs-only changes.
argument-hint: <worktree path> [flow to check]
---

# sdd-impl: verify

Arguments: $ARGUMENTS

Config: `<repo root>/.sdd-impl/config.json`, block `verify`. If `verify.enabled` is false → `VERIFY: N/A disabled`.

## 1. In scope?
- In scope: surfaces listed in `verify.surfaces`.
- Not in scope: library internals only, migrations only, tests/docs only → `VERIFY: N/A <reason>`.
- Pick the flows from the plan's acceptance criteria. One flow per criterion is enough.

## 2. Start the stack (in the worktree, one Bash call per command)
Never touch a stack, database, or container the user started.
- `STACK` = the worktree directory name. Expand `{stack}` in `verify.up` / `verify.down` to it (for example `COMPOSE_PROJECT_NAME={stack}`), so each worktree gets its own stack.
- Lock so two sessions don't start stacks at once:
```bash
L=/tmp/sdd-impl-verify.lock; n=0; until mkdir "$L" 2>/dev/null; do n=$((n+1)); [ $n -ge 300 ] && { echo "VERIFY: ENV LOCK_STALE $L"; exit 3; }; sleep 2; done; echo locked
```
- For each port in `verify.ports`: if something already listens (`lsof -nP -iTCP:<port> -sTCP:LISTEN`), don't stop it (it may be the user's) → `VERIFY: ENV PORT_BUSY <port>`.
- Run `verify.up` (timeout up to 600000 ms). If it fails, read its logs: caused by this change → FAIL, by the environment → ENV.
- Afterwards, whatever the result, run `verify.down` and `rmdir /tmp/sdd-impl-verify.lock`.

## 3. Check in a browser
- `verify.browser` = `none` → go to 4.
- Otherwise use the browser tool this session has. Open a fresh tab or space for this check only; never use or close the user's own tabs, profiles, or sign-ins.
- Open only `verify.base_url` and other localhost addresses. Don't navigate to other sites. Don't read or clear other sites' cookies or storage.
- Click and type through the chosen flows like a person. Look at the text and state changes, console errors, and 4xx/5xx requests. Judge the flows by the acceptance criteria. New console errors or 4xx/5xx responses caused by this change are failures, unless the acceptance criteria call for them (for example, a 400 on bad input). Check empty, error, or loading states when the change touches them.
- Keep screenshots in the session scratchpad, never in the repo.
- No browser tool available → do 4 only.

## 4. e2e command
If `verify.e2e` is set, run it against the same stack. On failure, check whether the default branch also fails in the same environment: default branch passes → FAIL; it also fails → record that.
No browser and no e2e command → `VERIFY: ENV TOOL_UNAVAILABLE browser`.

## 5. API flows
For endpoint changes without a screen, call the affected endpoints on the running stack (curl or the repo's integration-test client).

## 6. Result
Exactly one last line:
- `VERIFY: PASS <flows run, one line>`
- `VERIFY: FAIL <screen/request and observation, cause file:line>` — impl: fix and run again; validate: change nothing and report INVALID
- `VERIFY: ENV <signal>` — not a defect; just record that it was skipped
- `VERIFY: N/A <reason>`
