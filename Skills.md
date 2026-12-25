# Skills

codeo provides twelve `/codeo:` slash commands that run natively on either Claude Code or `agy` (the Antigravity CLI): six pipeline skills that carry one issue from start to merge, three between-workflow skills that work across the project, and three standalone setup and diagnostic skills.

Every skill writes only its own files and ends with a closing block telling you what was done and the exact command to run next. If a session is interrupted, run the same skill again — it reads its dossier and GitHub state to pick up where it left off.

## The six pipeline skills

These six skills run in order for a single issue. After `/codeo:init` takes the workflow lock (`.codeo/active`), each later step (`plan`, `implement`, `qc`, `close`) verifies the lock, the branch, your ownership, and the codeo version before acting.

### `/codeo:issue`

**What it does:** Turns a raw idea, bug report, or out-of-scope finding into a well-formed GitHub issue — problem statement, requirements, and checkable acceptance criteria — through a numbered question-and-answer pass.

**When to use it:** Whenever you want to file a new issue, or when `/codeo:plan`, `/codeo:implement`, `/codeo:qc`, or `/codeo:triage` discovers out-of-scope work that belongs in its own issue.

- Shows you the full draft and files nothing on GitHub until you approve.
- Creates the issue via GitHub's REST API (including Issue Type), appends a "How to start this issue" section, adds a priority label if `issue.priority` is `true`, and moves the card to Backlog if a board is configured.
- Commits its dossier (`.codeo/intake/<N>/issue.md`) only to the `codeo/intake` branch — never to your working branch.
- Runs outside the workflow lock (in the home checkout when a role guard is active). Never designs a solution or writes code.
- **Optional second reviewer:** Include `agy` (or `agy & claude` / `both`) to have `agy` review the issue draft before you approve it (advisory only; requires cross-engine opt-in when running on Claude Code).

### `/codeo:init`

**What it does:** Starts work on an already-filed GitHub issue (`/codeo:init <number> [--approved]`).

**When to use it:** When an issue is ready to work on (in the **Ready** column if you use a project board).

- Verifies your GitHub login (refusing bots and organizations) and records you as the issue's owner.
- Checks the project board's Ready status (if configured) and checks `origin` for an existing claim (`codeo-claim/<N>`).
- Cuts the issue branch (`<type>/<N>-<slug>`) off the updated base branch and pushes the branch and `codeo-claim/<N>` in one atomic create-only push, so two people cannot start the same issue simultaneously.
- Writes `.codeo/<N>/init.md` (with the acceptance criteria copied verbatim) and adopts `issue.md`, assigns you on GitHub, moves the board card to In progress, lists any active leases held by other issues, and takes `.codeo/active` (or hands off to your container workflow).
- `--approved` skips the final review gate when nothing is open (used by `codeo go <N>`).
- **Optional context map (`agy map`):** Say `agy map` to ask `agy` for a `## Context map` of the new branch's committed tree (and any `review.agy.mapRepos`). It shows the exact files and bytes first and sends nothing until you say yes.

### `/codeo:plan`

**What it does:** Explores the codebase, asks clarifying questions in `.codeo/<N>/plan.md`, checks the planned change's footprint against every other workflow in flight, and writes a reviewed implementation plan under `docs/plans/` (or a reference doc under `docs/`).

**When to use it:** Right after `/codeo:init` hands off, or when `/codeo:qc` sends work back because the plan itself was wrong.

- Pushes its questions in `plan.md` and stops until you write your answers under `**Answer:**` and run `/codeo:plan` again.
- Compares its footprint with every other in-flight workflow; overlaps become numbered questions in `plan.md`.
- Takes leases on any exclusive resources its footprint names (such as a parameterised `skill:<dir>` resource) at hand-off, stopping if another issue holds one.
- Saves the plan file only after your explicit approval, leaving it uncommitted for you to review and commit. Never writes application code.
- **Optional second reviewer:** Include `agy` (or `agy & claude` / `both`) to have `agy` review the plan draft (advisory only; requires cross-engine opt-in when running on Claude Code).

### `/codeo:implement`

**What it does:** Executes the approved, committed plan task by task through the plan's superpowers execution skill, confirms the change builds, and hands off to `/codeo:qc`.

**When to use it:** After you have reviewed and committed the plan from `/codeo:plan`, or after `/codeo:qc` or `/codeo:close` sends work back for fixes.

- Starts each round by merging `origin/<base>` into your branch.
- Takes the shared environment lease and deploys when a task requires it (never releasing that lease itself).
- Updates the code, tests, and documentation pages named in the plan, committing task by task and writing `implement.md`.
- Builds each configured suite, but does not run full test grading or judge its own work. If the plan turns out to be wrong, it stops and routes back to `/codeo:plan` instead of silently changing the design.
- **Optional blind spec tests (`agy tests`):** Say `agy tests` before implementation begins to have `agy` write blind spec tests from the acceptance criteria, approved plan, and suite conventions (never seeing implementation files). codeo shows the diff and lands the test files only after you approve.

### `/codeo:qc`

**What it does:** Grades what `/codeo:implement` produced — build, test suites, acceptance criteria, project invariants, documentation, shared environment state, and an independent code review — then reports findings and routes the workflow forward or back.

**When to use it:** Right after `/codeo:implement` finishes a round.

- Merges `origin/<base>` first (`--abort-on-conflict`) and records `Graded base:` in `qc.md`.
- Never fixes anything it finds — reporting and routing are the entire job.
- Releases the shared environment lease on a clear verdict.
- Routes to one of four places: `/codeo:close` (clear), `/codeo:implement` (code/test/doc fixes), `/codeo:plan` (plan was wrong), or `/codeo:qc` again (if no independent review ran).
- **Optional second reviewer:** By default the host engine runs the independent review. When cross-engine review is opted in, say `agy` to use `agy` instead, or `agy & claude` / `both` to run both in parallel without either seeing the other's output (each is reported under its own label alongside a comparison summary).

### `/codeo:close`

**What it does:** Opens the pull request, waits for your merge, routes any review feedback or conflicts back, verifies the merge, cleans up, and releases the lock. Also parks or abandons a workflow.

**When to use it:** After a clear `/codeo:qc` verdict, again after you merge the pull request on GitHub, or with `--stash` to park a workflow.

- **Opening the PR:** Archives `.codeo/<N>/` to `.codeo/done/<N>/` and pushes it, opens the pull request, and moves the board card to In review. (Under `gate.mode: "local"`, tells you how to queue the PR with `codeo gate queue <PR#>`.)
- **Waiting and send-backs:** Never merges or approves the pull request itself. If review asks for changes, the branch conflicts with the base branch, the base branch changed files that QC graded (`— base moved`), or the local gate fails (`— gate failure`), it un-archives the dossier, moves the card back to In progress, and routes back to `/codeo:implement` → `/codeo:qc`. If the branch is merely behind with a clean merge and no graded files moved, it merges `origin/<base>` for you.
- **Finishing after merge:** Proves the merge, offers to refresh the wiki if `wiki.publish` is `true` and docs changed, asks once whether to delete the remote branch, sweeps your leftover `codeo-live/` branches, releases `codeo-claim/<N>`, releases all leases and the lock, moves the card to Done, and prints/posts the workflow clock summary.
- **Stashing (`/codeo:close --stash`):** Parks the workflow, keeps `codeo-claim/<N>`, removes your assignee, moves the card back to Ready, releases leases and the lock. Resume later with `/codeo:init #<N>`.
- **Abandoning:** If a pull request is closed unmerged, `/codeo:close` asks whether to reopen, stash, or abandon. Abandoning releases the claim, unassigns you, moves the card to Backlog, and releases leases and the lock.

## Between-workflow skills

These three skills run outside the workflow lock (in the home checkout when a role guard is active).

### `/codeo:triage`

**What it does:** Scans for loose ends left behind by development — unfiled non-blocking QC findings, implementation deviations, stashed or abandoned workflows, branches with no PR, unfiled issue drafts, unstarted issues, unresolved review threads on merged PRs, and board mismatches — and walks through them with you one by one.

**When to use it:** After `/codeo:close` finishes a merge, or whenever you want to review backlog items and mark issues Ready.

- Optional flags: `--docs` (scans Not-built lists in docs), `--todos` (scans `TODO`/`FIXME` comments), `--all` (both).
- Files items you approve through `/codeo:issue` and moves issues to **Ready** or **Backlog** on your answer. Never edits code, closes issues, or deletes branches.
- **Optional second reviewer:** Include `agy` (or `agy & claude` / `both`) to have `agy` review the collected items and add advisory notes under affected questions (requires cross-engine opt-in when running on Claude Code).

### `/codeo:cleanup`

**What it does:** Checks every finished issue under `.codeo/done/` on the base branch, proves it is truly done (issue closed, PR merged, remote branch deleted, dossier gone from other branches, no leases or waits), and prints the host commands to remove old dev containers and leftover `codeo-claim/` or `codeo-live/` branches.

**When to use it:** Periodically after merging issues, to see which containers and leftover refs are safe to remove.

- Never runs container commands itself; you run the printed commands on the host after checking `git status`.
- Tell `/codeo:cleanup` which issues you removed so it records them on `codeo/intake` and stops listing them.

### `/codeo:wiki`

**What it does:** Generates user-facing GitHub wiki pages (`<repo>.wiki.git`) from `README.md`, top-level docs, and skill descriptions on `origin/<base>` using the configured review backend (`agy` by default, or headless `claude` via `review.backend`), shows you the diff alongside accuracy notes, and pushes only when you answer **publish**.

**When to use it:** On demand to publish or refresh the GitHub wiki (requires `"wiki": {"publish": true}` in `.codeo/config.json`). Pass `--fresh` to regenerate all pages from scratch without reading the current wiki pages.

- Always shows the manifest of files and bytes and waits for your explicit yes before calling the generator.
- Fingerprints your repository and git config around generation and aborts if anything outside the scratch copy changed.
- Lets you choose **publish**, **regenerate** (feeding notes back as guidance), or **discard**. Never edits files in your repository.

## Setup, diagnostics, and inspection

These three skills are standalone, lock-free, and run outside the role guard.

### `/codeo:setup`

**What it does:** Creates `.codeo/` with a starter `config.json`, `.codeo/.gitignore`, and `docs/plans/`.

**When to use it:** Once when setting up a project for codeo, or later with `--containers` to add dev container, sandbox, and overlay files (plus `codename` and the `plugin` pin). Also supports `--codename <name>` and `--stack <name>`. Never overwrites an existing `config.json`.

### `/codeo:doctor`

**What it does:** Checks every requirement codeo depends on — config syntax, schema, plugin pin and allow-list, unknown config keys, GitHub auth and scopes, board columns, branch/tag/claim rulesets, suite commands, dependencies, git identity, overlays, superpowers, and (where applicable) priority labels, Actions policy, container scripts, agy, container tools, image freshness, host service, wiki, local gate, container config, GCP project allowlist (`cloud-gcp`), and workspace runtime/capabilities.

**When to use it:** Right after `/codeo:setup`, after updating codeo, or whenever a step fails unexpectedly. Reports every check in one table (`✅` pass/info, `⚠️` unverified, `❌` fail).

### `/codeo:meta`

**What it does:** Shows live facts for the current container, sandbox, or checkout (runtime OS/arch/user, memory and CPU limits, checkout role/branch/status, workflow lock, codeo version and pin match, image freshness) followed by the host record snapshot captured when the environment was created (machine name, user, OS, arch, CPUs, memory, container engine, pool role/host, LAN IP, Wi-Fi — never your public IP).

**When to use it:** When you want to check which machine or container you are in, whether your container image is stale, or your active lock and config. Pass `--verbose` or `--full` for workspace/disk space, uptime/timezone, git identity, auth/SSH presence, project config summary, and CLI/tool versions.

## Using `agy` and cross-engine reviews across skills

Every skill runs natively on whichever host engine you use (Claude Code or `agy`). By default, **single-engine isolation** is active: calling `agy` from a Claude Code session (or calling headless `claude` from an `agy` session) is refused with exit `16` until the project sets `"review": {"crossEngine": true}` in `.codeo/config.json` or your session sets `CODEO_CROSS_ENGINE=1` (`0` forces it off over the config). When running natively on `agy`, `agy`'s own review calls need no opt-in.

No key in `.codeo/config.json` turns a second reviewer on automatically for interactive skills (only `gate.prReview` runs unattended in `codeo gate`). Once cross-engine calls are permitted (or when running natively on `agy`), you ask for `agy` in your prompt or set your personal `CODEO_REVIEW_DEFAULT` environment variable (`agy`, `both`, or `claude`) for the four review skills:

| Skill | How to ask for `agy` | What `agy` does |
|---|---|---|
| `/codeo:qc` | `agy`, `agy & claude`, `agy and claude`, `both` (or `CODEO_REVIEW_DEFAULT`) | Reviews the diff instead of or beside Claude; blocking findings route back |
| `/codeo:plan` | `agy`, `agy & claude`, `agy and claude`, `both` (or `CODEO_REVIEW_DEFAULT`) | Advisory review of the plan draft |
| `/codeo:issue` | `agy`, `agy & claude`, `agy and claude`, `both` (or `CODEO_REVIEW_DEFAULT`) | Advisory review of the issue draft |
| `/codeo:triage` | `agy`, `agy & claude`, `agy and claude`, `both` (or `CODEO_REVIEW_DEFAULT`) | Advisory review of collected triage items |
| `/codeo:init` | `agy map` only | Writes a `## Context map` section into `init.md` after you approve sending the committed tree |
| `/codeo:implement` | `agy tests` only | Writes blind spec tests staged as a diff for your approval before landing |
| `/codeo:wiki` | Answer **yes** at the manifest offer | Generates wiki pages from staged docs |
| `/codeo:close`, `/codeo:cleanup`, `/codeo:setup`, `/codeo:doctor`, `/codeo:meta` | None | No `agy` review role (they still run natively on `agy` as host); passing an `agy` review cue prints one line saying so and stops |

Before sending data to Google, codeo prints the exact files and byte counts in a manifest. Dossier files and anything under `.codeo/` are always refused. `scripts/review.sh` also supports a read-only headless `claude -p` backend (`review.backend: "claude"` or `--backend claude`) and an opt-in Linux read-only OS-user boundary (`--boundary a|b`, used with profile `b` by `/codeo:implement agy tests` and profile `a` by `/codeo:qc` and `/codeo:init agy map`, falling back cleanly to copy-only when unavailable). See [[Configuration]] for `review.*` settings and [[Troubleshooting]] if a review fails to run.