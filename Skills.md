codeo provides 12 slash commands (`/codeo:<skill>`) in Claude Code: six pipeline skills that carry an issue from start to merge, three maintenance skills that run between workflows, and three standalone setup and diagnostic skills.

## All skills at a glance

| Skill | Category | Where it runs (with role guard) | Purpose |
|---|---|---|---|
| `/codeo:issue` | Pipeline | Home checkout | Turn an idea, bug, or finding into a filed GitHub issue |
| `/codeo:init` | Pipeline | Home checkout | Claim a Ready issue, cut the branch, and start its workflow |
| `/codeo:plan` | Pipeline | Issue checkout | Design the change, check overlaps, and write an approved plan |
| `/codeo:implement` | Pipeline | Issue checkout | Execute the committed plan task by task and verify builds |
| `/codeo:qc` | Pipeline | Issue checkout | Run builds, tests, criteria checks, and an independent review |
| `/codeo:close` | Pipeline | Issue checkout | Archive dossier, open PR, handle review, verify merge, clean up |
| `/codeo:triage` | Maintenance | Home checkout | Collect loose ends, file issues, and mark issues Ready |
| `/codeo:cleanup` | Maintenance | Home checkout | Prove finished issues and print host container-removal commands |
| `/codeo:wiki` | Maintenance | Home checkout (when guarded; or close checkout at merge) | Generate and publish the user-facing GitHub Wiki with `agy` |
| `/codeo:setup` | Standalone | Anywhere | Create `.codeo/config.json`, `docs/plans/`, and optional containers |
| `/codeo:doctor` | Standalone | Anywhere | Check that codeo and the repository are configured properly |
| `/codeo:meta` | Standalone | Anywhere | Show live container/sandbox/checkout info and host snapshot (or live host facts on a host checkout) |

*(Projects set up with plain `/codeo:setup` have no role guard, so all skills run in the same checkout. Projects using `--containers` and a role guard separate home-checkout skills from issue-checkout skills, and home skills with updated overlays also fast-forward the home checkout's base branch when safe. Every skill ends with a three-part closing block naming the exact next command to run. The five work steps — `init`, `plan`, `implement`, `qc`, and `close` — record wall time and tokens on their `## Log` line; by default only `/codeo:close` prints the workflow summary in chat, while setting `clock.chat` to `"step"` also prints a compact time table above each step's closing block.)*

---

## Pipeline skills

The six pipeline skills run in order for one issue. `/codeo:init` binds a checkout to that issue with a lock file (`.codeo/active`), and `/codeo:close` releases it. Each step owns one dossier file under `.codeo/<N>/` and never edits another step's dossier.

### `/codeo:issue`

**When to use it:** When you have an idea, bug report, or out-of-scope finding to file as a GitHub issue ("file an issue", "write up a bug report"). Other skills (`plan`, `implement`, `qc`, `triage`) can also call it mid-flow without disturbing an active workflow lock.

**What it does:**
- Walks through clarifying questions with you (problem statement, requirements, acceptance criteria — the *what* and *why*, not the implementation design) and drafts the issue under `.codeo/intake/`.
- Shows the complete draft for your approval before filing anything on GitHub, including a "How to start this issue" section filled with the new issue number.
- Files the issue with its GitHub Issue Type, moves the card to **Backlog** when a board is configured, and optionally proposes a `priority:` label if `issue.priority` is `true` (never sets Effort).
- Commits its dossier only to the `codeo/intake` branch; never touches code, plans, or your active branch.
- Supports an optional advisory review by `agy` when requested in your prompt.

### `/codeo:init`

**When to use it:** When you are ready to start working on a filed GitHub issue (`/codeo:init #<N>`, or pass a number or URL). If your project uses a board, the card must be in **Ready** first.

**What it does:**
- Verifies your GitHub login is a human account (bots and organizations are refused) and checks the board's **Ready** column if a board is configured.
- Atomically pushes the new issue branch (`<type>/<N>-<slug>`) and an empty claim ref (`codeo-claim/<N>`) so two engineers can never start the same issue at the same time.
- Adopts `.codeo/intake/<N>/issue.md` (if present), writes `.codeo/<N>/init.md` with the acceptance criteria copied verbatim, assigns you on GitHub, moves the board card to **In progress**, and prints any leases currently held or waited on by other issues.
- Takes the workflow lock (`.codeo/active`) in the local checkout (or hands off to the issue's container when a container host workflow is configured).
- Passing `--approved` (used by `codeo go`) approves the init review gate in advance, though open questions or stops still halt the run.
- Supports an optional context map from `agy` when you include `agy map` in your prompt: after pushing the branch, it shows the files and bytes to send and waits for your explicit yes, then writes an editable `## Context map` section into `init.md` (treated as data, not instructions). A decline or failure never delays or fails `/codeo:init`.

### `/codeo:plan`

**When to use it:** Right after `/codeo:init`, or whenever a change needs to be designed or re-planned before writing code.

**What it does:**
- Explores existing codebase conventions, docs, plans, and your configured `invariants` file.
- Writes clarifying questions into `.codeo/<N>/plan.md` and stops until you answer them there, then continues on the next `/codeo:plan` run.
- Produces Mermaid diagrams and a plan under `plansDir` (`docs/plans/`) and/or a reference doc under `docsDir` (`docs/`), saving the file only after your explicit review and leaving it uncommitted for you to inspect and commit.
- Checks the planned file footprint against every other workflow in flight, raising numbered overlap questions in `plan.md` and taking leases on any exclusive resources at hand-off.
- Never edits application code. Supports an optional advisory review by `agy` when requested in your prompt.

### `/codeo:implement`

**When to use it:** Right after reviewing and committing the plan from `/codeo:plan`, or after `/codeo:qc` or `/codeo:close` sends work back for fixes.

**What it does:**
- Merges the latest `origin/<base>` into the issue branch first.
- Executes the committed plan task by task through the plan's `superpowers` execution skill (`executing-plans` or `subagent-driven-development`), committing each task and updating documentation pages named in the plan.
- Takes the shared environment lease and runs the configured deploy hook when a task needs the shared environment (never releases the lease itself; records a wait if another issue holds it).
- Runs the build command of each configured suite and hands off to `/codeo:qc`. Does not run the full test suites or grade its own work. If the plan turns out to be wrong or stale, it stops and recommends re-running `/codeo:plan` instead of silently deviating.
- Supports optional blind spec tests from `agy` when you include `agy tests` in your prompt: before the first task, it shows the files and bytes to send (acceptance criteria, approved plan, and suite conventions — never implementation files) and waits for your explicit yes, then shows the staged diff and lands the test files only after you approve all or selected files. A decline or failure never fails `/codeo:implement`.

### `/codeo:qc`

**When to use it:** Right after `/codeo:implement` finishes, or after fixing findings from a previous round.

**What it does:**
- Merges `origin/<base>` into the branch (aborting and sending back to `/codeo:implement` on conflict) and records `Graded base: <sha>`.
- Runs configured builds and test suites, checks every acceptance criterion, checks project invariants and documentation, and verifies what the shared environment actually runs (if configured).
- Runs an independent code review by Claude by default, or by `agy` or both when requested in your prompt.
- Records all results in `.codeo/<N>/qc.md` and routes to exactly one next step without fixing anything itself:
  - **`/codeo:close`** when the verdict is clear (and releases the shared environment lease if held).
  - **`/codeo:implement`** when code, tests, or docs have blocking findings.
  - **`/codeo:plan`** when the code followed the plan but the plan itself was wrong.
  - **`/codeo:qc`** again if no independent review ran.

### `/codeo:close`

**When to use it:** After a clear `/codeo:qc` verdict, again after merging the PR on GitHub, or anytime you want to park (`/codeo:close --stash`) or abandon a workflow.

**What it does:**
- Runs in resumable phases based on actual state (lock, dossier location, and GitHub PR state), so it is safe to run again at any time.
- **Opening the PR:** Archives `.codeo/<N>/` to `.codeo/done/<N>/` and pushes it, opens the pull request, records the PR in `close.md`, and moves the board card to **In review**.
- **Waiting for merge:** Never merges or approves the PR itself. On re-runs before merge, checks for review feedback, conflicts with the base branch, or base-branch changes to files QC already graded (`— base moved`); if any apply, it un-archives the dossier, moves the card to **In progress**, and sends the branch back to `/codeo:implement`. If the branch is simply behind with no conflict and no graded files changed on base, it pushes a clean merge of `origin/<base>`.
- **After you merge:** Verifies the merge on GitHub, optionally offers to refresh the wiki (when `wiki.publish` is `true` and docs changed), asks once before deleting the remote branch, sweeps your leftover `codeo-live/` branches, deletes `codeo-claim/<N>`, releases every lease, moves the card to **Done**, prints the workflow summary in chat (unless `clock.chat` is `off`) and posts the workflow total comment (per-step and total wall-time buckets, per-model tokens including `agy` runs, and machine label) on the issue (unless `clock.comment` is `off`), and deletes `.codeo/active`.
- **Stashing and abandoning:** `/codeo:close --stash` parks the workflow, releases leases and the lock, unassigns you, keeps the claim ref, moves the card back to **Ready**, and prints/posts the workflow total (as configured). If a PR is closed unmerged, `/codeo:close` asks whether to reopen, stash, or abandon (abandoning releases the claim and leases, unassigns you, moves the card to **Backlog**, and prints/posts the workflow total as configured).

---

## Maintenance skills

These run outside any workflow lock, between workflows.

### `/codeo:triage`

**When to use it:** After a merge, or whenever you want to check for loose ends ("what did we forget", "any loose ends") and move backlog issues to **Ready**.

**What it does:**
- Scans across branches, dossiers, PRs, and issues for unfiled non-blocking QC findings, implementation deviations, parked or abandoned workflows (using `triage.parkedDays`, default 7), branches without PRs, unfiled issue drafts, never-started issues, and unresolved review threads on merged PRs.
- Tracks which archived dossiers have been fully settled (recording a `scan:<N>` row in its ledger on `codeo/intake`) so settled dossiers are skipped on future runs (dossiers with deferred or undecided items are read again until decided) and can later be pruned by `scripts/prune.sh`.
- Supports optional flags: `--docs` (scans Not-built lists in docs/wiki), `--todos` (scans `TODO`/`FIXME` comments), and `--all` (both).
- Walks through items with you one by one, calls `/codeo:issue` for anything you choose to file, and moves board cards to **Ready** or **Backlog** on your answer. Never edits code, closes issues, or changes branches.
- Supports an optional advisory review by `agy` when requested in your prompt.

### `/codeo:cleanup`

**When to use it:** After merging issues in a project that uses dev containers, to see which containers and leftover branches are safe to remove.

**What it does:**
- Inspects every issue under `.codeo/done/` on the base branch and proves it is completely finished (issue closed, PR merged, remote branch deleted, no branch still carries its dossier, and no active or waiting leases).
- Prints the host removal command (from your project's `cleanup/removal-command` overlay) and the `git push origin --delete` command for leftover `codeo-claim/` and your own `codeo-live/` branches, or names the proof that failed.
- Never executes container commands itself. Tell it which issues you have removed so it records them on `codeo/intake` and stops listing them on future runs (unless a proof later fails). Recording removals also marks those dossiers eligible for pruning by `scripts/prune.sh` (issues already pruned from `.codeo/done/` are no longer listed).

### `/codeo:wiki`

**When to use it:** When you want to generate or refresh the project's user-facing GitHub Wiki (`<repo>.wiki.git`) on demand. Requires `"wiki": {"publish": true}` in `.codeo/config.json` and a wiki that already has at least one page saved in GitHub's wiki editor.

**What it does:**
- Stages `README.md`, top-level pages under `docsDir`, and each skill's name and description from `origin/<base>` (never `docs/plans/`, `.codeo/`, or dossiers), along with the current wiki pages (omitted if you pass `--fresh`).
- Shows the exact files and byte counts that will be sent to Google via `agy` and waits for your explicit yes.
- Validates the generated pages, checks that nothing outside `agy`'s scratch directory changed, and shows you the diff against the current wiki along with Claude's notes on any statement not supported by the sources.
- Pushes to `<repo>.wiki.git` only if you answer *publish* (you can also choose *regenerate* or *discard*). Publishing mirrors the generated pages: any other top-level `*.md` file in the wiki (such as a hand-edited page not in the page list) is overwritten or removed, with the deletion shown in the diff first. Never edits the main repository or touches workflow locks.

---

## Standalone setup and diagnostic skills

These run anywhere and never take or require a workflow lock.

### `/codeo:setup`

**When to use it:** Once when setting up codeo in a project, or with `--containers` to add container and sandbox files.

**What it does:** Creates `.codeo/`, `.codeo/.gitignore`, a starter `.codeo/config.json`, and `docs/plans/`. Never overwrites an existing `config.json` (except `--containers`, alone or with `--codename`, which adds a missing `codename` and plugin pin and writes missing container/overlay files). See [[Getting-started]].

### `/codeo:doctor`

**When to use it:** After setup, after changing configuration or rulesets, or whenever a codeo command fails unexpectedly.

**What it does:** Runs 21 core checks (config, schema, plugin pin and allow-list, codename, config keys, `gh` auth and scopes, board, rulesets, suites, dependencies, git identity, overlays, and superpowers) plus up to 8 conditional checks (`priority-labels`, `containers`, `agy`, `wiki`, `tools`, `image`, `host-service`, and `gate`), printing a table of passes (✅), unverifiable checks (⚠️, which do not fail the run), and failures (❌). Read-only. See [[Troubleshooting]].

### `/codeo:meta`

**When to use it:** Inside a dev container, sandbox, or host checkout when you want to see live runtime details and which machine you are running on ("which machine is this", "host info", "meta", "where is this container running").

**What it does:**
- In a dev container or sandbox, displays a **live table first** (`### This container, now` or `### This sandbox, now`) showing runtime OS/arch/user, live memory usage/limit (and OOM kills when non-zero), CPU limit, checkout role/branch/short SHA/clean-dirty counts/ahead-behind, active workflow lock, codeo version and `plugin.ref` match, and image freshness — **followed by** the snapshot record saved at creation time (`$HOME/.codeo-host`) with host machine name, user, OS, architecture, CPUs, memory, container engine, LAN IP, Wi-Fi network, and pool role/host.
- Passing **`--verbose`** (or **`--full`**) adds extended developer details to the live table: workspace path and free disk space, uptime and timezone, git identity, auth/SSH presence (never secret values), project config summary, core CLI versions, and project tools from `.codeo/config.json`.
- On a host checkout (with no record), displays `### This checkout, now` followed by the host's own facts read live without storing anything. Read-only, lock-free, and never calls the network or reads your public IP.

---

## Using `agy` (second reviewer, context map, spec tests, and PR review)

Four skills support optional reviews from `agy` (the Antigravity CLI): **`/codeo:qc`**, **`/codeo:plan`**, **`/codeo:issue`**, and **`/codeo:triage`**. Two more skills each have one dedicated `agy` role: **`/codeo:init`** (`agy map`) and **`/codeo:implement`** (`agy tests`). There is also a standalone cross-cutting pull request review point (`pr`).

- **How to turn on a skill review:** Include `agy`, `agy & claude`, `agy and claude`, or `both` in your invocation (for example, `/codeo:qc agy & claude`). No configuration setting enables `agy` for skills — only your words in that run do (and for `/codeo:wiki`, your explicit yes at the offer).
  - In **`/codeo:qc`**, `agy` runs instead of Claude's code reviewer; `agy & claude` (or `agy and claude` / `both`) runs both reviewers independently on the same criteria and diff and reports each under its own label without merging or ranking them.
  - In **`/codeo:plan`**, **`/codeo:issue`**, and **`/codeo:triage`**, Claude still drafts as usual and `agy` provides an advisory review shown alongside the draft or items.
- **How to turn on a role beyond review:**
  - **`/codeo:init` with `agy map`:** Sends the new branch's committed tree, each repository listed in `review.agy.mapRepos` (entries must be absolute paths at init), and the issue's title and body — only after showing the manifest and getting your explicit yes. Writes `agy`'s notes into `.codeo/<N>/init.md` as `## Context map` (treated as data, not instructions). Any other `agy` wording at `/codeo:init` stops with a one-line message.
  - **`/codeo:implement` with `agy tests`:** Sends only the acceptance criteria, the approved plan, and suite conventions (suite names, test commands, `paths` globs, and file names under those globs — never file contents, implementation files, dossiers, or a repository copy) after showing the manifest and getting your explicit yes. Stages the returned files as a diff and lands them (unstaged) only after you approve all or selected files; landed tests are changed, weakened, or deleted only on your word, and `/codeo:qc` grades them like any other test. Any other `agy` wording at `/codeo:implement` stops with a one-line message.
- **Cross-cutting PR review (`pr`):** No skill calls it. Run it on demand from a terminal (`bash scripts/review.sh manifest pr [--base <ref>]` to inspect what would be sent, then `bash scripts/review.sh run pr [--base <ref>]`) to review the whole `<base>...HEAD` diff (excluding `.codeo/`, `plansDir`, symlinks, and dossier-shaped files; capped at 400,000 bytes with `diffstat.txt` added) alongside the committed tree at `HEAD`. `codeo gate` also runs it automatically when `gate.prReview` is set to `advisory` or `required` (which acts as your standing consent to send the trial tree to Google).
- **Other skills:** Skills with no `agy` review point or role (`close`, `cleanup`, `setup`, `doctor`, `meta`) stop with a one-line message if given an `agy` cue.
- **Privacy, sign-in, and token reporting:** Before calling `agy`, codeo prints every file and byte count that will be sent to Google and never passes `.codeo/` dossier files. `review.agy.repoContext` is never used by `/codeo:wiki` or `agy tests`, while `agy map` and `pr` always send the committed tree. `agy` runs in plan mode from a temporary scratch directory (note that `agy` runs as your OS user and is not kernel-confined to that directory). Successful `agy` runs are recorded locally so their tokens appear in `## Log` lines, step token tables (when `clock.chat` is `step` and `clock.stepTokens` is `true`), and `/codeo:close` workflow totals. Sign in once by running `agy` in a terminal; in the dev container, `~/.gemini` is not stored on a persistent volume, so a container rebuild signs `agy` out. See [[Configuration]] for `review.agy.*` and `gate.prReview` settings and [[Troubleshooting]] if `agy` does not run.