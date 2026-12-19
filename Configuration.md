A project's codeo settings live in **`.codeo/config.json`**, committed to your repository so everyone on the team shares them.

## How `.codeo/config.json` works

- **Four keys are required:** `schema`, `repo.owner`, `repo.name`, and `baseBranch`. Every other key is optional and falls back to its default.
- **Use nested objects, not dotted key names.** In the tables below, `plugin.ref` means `{"plugin": {"ref": "v1.0.14"}}`. `/codeo:doctor` rejects flat keys that contain a dot.
- **Every key is checked.** Skills ignore unknown keys, so a typo would silently do nothing, but `/codeo:doctor`'s `config-keys` check flags unknown or misspelled keys (and suggests close matches).
- **Replace `TODO-set-me`.** If `/codeo:setup` could not read `repo.owner`, `repo.name`, or `baseBranch` from `origin`, it writes `TODO-set-me`; replace it before running `/codeo:doctor`.

---

## Required keys

| Key | Required? | Default | What it does |
|---|---|---|---|
| `schema` | Yes | None | Config format version (integer). Currently `1`; a higher version than the plugin supports is refused. |
| `repo.owner` | Yes | None | GitHub owner (user or organization) of the repository. |
| `repo.name` | Yes | None | GitHub name of the repository. |
| `baseBranch` | Yes | None | Branch that workflows start from and pull requests target (for example `main`). |

---

## Project, plugin pin, and suites

| Key | Required? | Default | What it does |
|---|---|---|---|
| `codename` | No (required for container templates) | None | Short project name used to prefix clones, containers, sandboxes, and volumes (`<codename>-home`, `<codename>-<N>`). Must be 2–30 characters of lowercase letters, digits, and single hyphens, starting with a letter. |
| `plugin.repo` | No | None | GitHub repository (`owner/name`) the dev container installs codeo from. Set together with `plugin.ref`. |
| `plugin.ref` | No | None | Release tag (`vN.N.N`) the dev container installs and `/codeo:doctor` checks against. Branch names and commit hashes are refused. |
| `plugin.allow` | No | Default branch's `plugin.repo` | List of `owner/name` repositories the dev container is allowed to install codeo from. Always read from `origin`'s default branch, never from a feature branch. |
| `plugin.sha` | No | None | Optional 40-character commit hash that `plugin.ref` must resolve to; the dev container refuses the install if the tag points elsewhere. |
| `suites[].name` | Yes, per suite | None | Name of the build/test suite. |
| `suites[].paths` | No | None | Globs of files that trigger this suite (`*` stays in one folder, `**` crosses folders). If a changed path matches no suite, every suite runs. (For `agy tests`, `spec-tests.sh` matches with bash's `[[ == ]]`, where `*` also crosses `/`, so use globs like `tests/**` rather than `tests/**/*.sh`.) |
| `suites[].build` | No (doctor requires it per suite) | None | Build command run by `/codeo:implement` and `/codeo:qc`. |
| `suites[].test` | No (doctor requires it per suite) | None | Test command run by `/codeo:qc`. |
| `suites[].filter` | No | None | Command template to run a single test, with `{}` standing for the test name. Without it, the whole `test` command is used as proof. |
| `suites[].parallel` | No | `false` | When `true`, allows this suite to run alongside other parallel suites. |
| `skipGlobs` | No | None | Globs of changed files to ignore when deciding which suites need to run. |
| `tools` | No | None | List of bare command names (no paths, spaces, or versions — e.g. `["shellcheck", "python3"]`) that the dev container must provide. Checked on container start and by `/codeo:doctor` inside dev containers only. |
| `docsDir` | No | `docs` | Project documentation directory. |
| `plansDir` | No | `docs/plans` | Directory where `/codeo:plan` saves plans. |
| `invariants` | No | None | Path to the project's invariants document, read by `/codeo:plan` and checked by `/codeo:qc`. |
| `modules` | No | None | Optional modules to enable. Only `"wiki"` has an effect — it enables hand-written wiki pages kept in the repository (separate from `wiki.publish`). |
| `wiki.publish` | No | `false` | JSON boolean. When `true`, enables `/codeo:wiki` and the post-merge wiki refresh offer in `/codeo:close` (never publishes automatically without your confirmation). |
| `labelTypes` | No | `enhancement:feat`, `bug:fix`, `documentation:docs` (other labels map to `chore`) | Maps GitHub issue labels to branch prefixes. Providing `labelTypes` replaces the defaults completely. |
| `stacks` | No | None | Written by `/codeo:setup --stack`; informational only. |

---

## Board and issues

| Key | Required? | Default | What it does |
|---|---|---|---|
| `board.owner` | Yes, when `board` is set | None | Owner of the GitHub Projects board. |
| `board.gateProject` | Yes, when `board` is set | None | Project number whose **Ready** column gates `/codeo:init`. |
| `board.projects` | No | `[board.gateProject]` | All project numbers whose cards move as workflows advance. |
| `board.statuses.backlog` | No | `Backlog` | Board column name for backlog issues. |
| `board.statuses.ready` | No | `Ready` | Board column name for issues ready to start. |
| `board.statuses.inProgress` | No | `In progress` | Board column name for active issues. |
| `board.statuses.inReview` | No | `In review` | Board column name for issues with an open pull request. |
| `board.statuses.done` | No | `Done` | Board column name for finished issues. |
| `issue.priority` | No | Off (only JSON `true` turns it on) | When `true`, `/codeo:issue` proposes a priority label (`priority: blocker`, `priority: high`, `priority: medium`, or `priority: low`) and `/codeo:doctor` verifies those four labels exist. |
| `prune.keep` | No | `25` | Number of newest archived dossiers that `scripts/prune.sh` keeps (non-negative integer). Older dossiers are pruned only when triaged, cleanup-recorded, and not linked from a page. |
| `triage.parkedDays` | No | `7` | Days without a pushed change before `/codeo:triage` flags an in-flight workflow as parked. |

---

## Environment and leases

| Key | Required? | Default | What it does |
|---|---|---|---|
| `resources[].name` | Yes, per resource | None | Name of an exclusive resource that only one workflow may hold at a time. |
| `resources[].paths` | No | None | Globs of files that require this resource. For non-environment resources, `/codeo:plan` adds them to the plan's `exclusive:` footprint; for `environment.resource`, they determine whether a change requires a deploy. |
| `resources[].parameterised` | No | `false` | When `true`, leases are scoped per `<name>:<suffix>` using the first wildcard segment of the matching glob (for example `skill:plan` and `skill:qc` can run side by side). |
| `environment.resource` | No | None | Name of the resource representing your shared environment. `/codeo:implement` takes it when needed; `/codeo:qc` releases it on a clear verdict (or `/codeo:close` on exit). |
| `environment.hooks.start` | No | Skipped | Shell command run first when taking the environment lease (must be safe to run more than once). Non-zero exit refuses the take. |
| `environment.hooks.preflight` | No | Skipped | Shell command run after `start`. Non-zero exit refuses the take. |
| `environment.hooks.activate` | No | Skipped | Shell command run after `preflight`. Non-zero exit refuses the take. |
| `environment.hooks.revoke` | No | Skipped | Shell command run on lease release or failed take; errors are ignored. |
| `environment.hooks.deploy` | No | None | Deploy command run by `/codeo:implement`; its last line of output is recorded as the deployed revision. |
| `environment.hooks.deployed` | No | None | Command printing tab-separated rows (`name`, `revision`, `state`, and optional `declared` yes/no) so `/codeo:qc` can verify what is running. |
| `hooks.onLeaseChange` | No | None | Top-level hook (under `hooks`, not `environment`) run after every lease change pushed to origin, without failing the workflow. |

---

## Models, second reviewer, local merge queue, CI checks, and clock

| Key | Required? | Default | What it does |
|---|---|---|---|
| `models.subagent` | No | `sonnet` | Model used by workflow subagents while a workflow lock is active. |
| `models.reviewer` | No | `opus` | Model used by the Claude code reviewer in `/codeo:qc`. |
| `review.agy.command` | No | `agy` | Command name on `PATH` or executable path for `agy`. (In `codeo gate`, a relative path containing a slash is refused.) |
| `review.agy.model` | No | `agy`'s own default | Model name for `agy` (from `agy models`). Choose a non-Claude model for an independent review. |
| `review.agy.effort` | No | `agy`'s own default | Effort level for `agy`: `low`, `medium`, `high`, `xhigh`, or `max`. |
| `review.agy.timeout` | No | `600` | Maximum seconds `agy` may run before being stopped (JSON number, not a quoted string). |
| `review.agy.repoContext` | No | `false` | JSON boolean. When `true`, sends a copy of the committed `HEAD` tree (without `.codeo/`, `plansDir`, symlinks, or dossier-shaped files) to `agy` (and therefore to Google) after asking your explicit yes. Never used by `/codeo:wiki` or `agy tests`; `agy map` and `pr` always send the committed tree. |
| `review.agy.mapRepos` | No | `[]` | JSON list of local git repository roots (besides this one) that `agy map` exports at their committed `HEAD` (without `.codeo/`, `plansDir`, symlinks, or dossier-shaped files) and sends to Google. Never turns the role on, and no other point sends them. Each entry must be a git repository root with at least one commit (not this repository or another worktree of it), with unique directory names; at `/codeo:init`, entries must be absolute paths (relative entries are skipped). |
| `gate.mode` | No | `github` | Repository default for the merge gate: `github` (GitHub rulesets and required checks decide) or `local` (enables `codeo gate` on Linux; `/codeo:doctor` checks `gate` and skips the 7 `ruleset*` checks). Can be overridden per user with `codeo gate config`. |
| `gate.macHost` | No | None | SSH host of a stateless Mac that runs `tests/mac-check.sh` on the trial commit (cannot start with `-`). Can be overridden per user or for one run with `CODEO_GATE_MAC_HOST`. |
| `gate.macMode` | No | `required` when a Mac host is set, else `off` | `off` (never uses the Mac), `advisory` (notes Mac failures or unreachable Mac and merges anyway), or `required` (blocks merge on Mac failure; refused if no Mac host is set). Can be overridden per user. |
| `gate.prReview` | No | `off` | `off`, `advisory`, or `required` — whether `codeo gate` runs `agy`'s `pr` review on the trial tree. Setting `advisory` or `required` is your standing consent to send the trial tree to Google. Uses the gatekeeper checkout's own `review.agy.*` settings, never the pull request's. Can be overridden per user. |
| `gate.queueLabel` | No | `ready-to-merge` | Repository-wide label that places a pull request into `codeo gate`'s queue (served oldest first). Cannot be overridden per user. |
| `ci.requiredChecks` | No | `["tests", "qc-verdict"]` | Status checks that `/codeo:doctor` expects on the base branch's ruleset (when effective gate mode is `github`). `qc-verdict` must be pinned to GitHub Actions (integration id `15368`), and every other required check must be pinned to an integration id. With a single collaborator, give the repository admin role a `pull_request`-mode bypass on the pull-request rule so the owner is not locked out. |
| `clock.chat` | No | `summary` | Controls clock tables printed in chat: `off` (none), `summary` (workflow summary printed once at `/codeo:close`, nothing per step), or `step` (compact time table printed above every work step's closing block plus summary at `/codeo:close`). Never affects `## Log` recording. |
| `clock.comment` | No | `summary` | `summary` posts the workflow total (with per-model tokens) as a comment on the issue at `/codeo:close`; `off` posts nothing (so `clock.sh compare` without `--file` skips that issue). |
| `clock.stepTokens` | No | `false` | JSON boolean. When `true` and `clock.chat` is `step`, prints the per-model token table below each step's compact time table. |

### Per-user gate overrides (`codeo gate config`)

You can override `gate.mode`, `gate.macHost`, `gate.macMode`, and `gate.prReview` on your own machine without editing `.codeo/config.json` (for example, so one engineer runs `local` mode while teammates stay in `github` mode). Settings are stored per repository (keyed by lowercase `<owner>/<name>`) in `${XDG_CONFIG_HOME:-$HOME/.config}/codeo/gate.json`:

```bash
codeo gate config set mode local
codeo gate config set macHost mini
codeo gate config unset mode
codeo gate config show
codeo gate settings --sources
```

Precedence order is `CODEO_GATE_MAC_HOST` (for `macHost` on one run) → your user file → `.codeo/config.json` → built-in default. `gate.queueLabel` stays repository-wide.

---

## Example configurations

Minimal starter config written by `/codeo:setup`:

```json
{
  "schema": 1,
  "repo": { "owner": "acme", "name": "shop" },
  "baseBranch": "main",
  "suites": [],
  "resources": []
}
```

A fuller project configuration with a codename, a suite, a board, priority labels, and models:

```json
{
  "schema": 1,
  "codename": "shop",
  "repo": { "owner": "acme", "name": "shop" },
  "baseBranch": "main",
  "suites": [
    {
      "name": "shell",
      "paths": ["scripts/**", "tests/**"],
      "build": "bash -n scripts/*.sh",
      "test": "bash tests/run.sh"
    }
  ],
  "resources": [],
  "board": { "owner": "acme", "gateProject": 3 },
  "issue": { "priority": true },
  "models": { "subagent": "sonnet", "reviewer": "opus" }
}
```

---

## Customizing skills with overlays

Projects can tailor skill behavior without editing the plugin by creating overlay files at **`.codeo/overlays/<skill>.md`** (committed with the project).

- Each section begins with an exact `## <point>` heading (one space after `##`, unique within the file) and runs to the next `## ` heading.
- Text before the first `## ` heading is ignored. Do not put a `## ` line inside a fenced code block in an overlay, as the reader stops the section there.
- Overlays add to or narrow a step; they never override a skill's hard rules.
- Run `/codeo:doctor` after editing overlays to verify every section name is valid and unique.

Common extension points you can set:

- **`role-guard`** (on `issue`, `init`, `plan`, `implement`, `qc`, `close`, `triage`, `cleanup`, `wiki`) — restricts each skill to the right checkout (`/codeo:setup --containers` seeds overlays for eight of them, all except `wiki`; add a `## role-guard` section to `.codeo/overlays/wiki.md` to guard `/codeo:wiki` too).
- **`issue/start-section`** — customizes the "How to start this issue" section appended to filed issues (uses `<N>` as the issue-number placeholder).
- **`plan/plan-shape`** and **`plan/proof-of-done`** — sets project-specific plan structure and per-task verification rules.
- **`plan/wiki-rules`**, **`implement/wiki-rules`**, and **`qc/wiki-rules`** — specifies project documentation conventions and diagram rules.
- **`qc/invariants-extra`** — adds extra review rules for `/codeo:qc` reviewers beyond the `invariants` file.
- **`triage/todo-excludes`** — lists glob patterns (one per line) to skip during `/codeo:triage --todos`.
- **`cleanup/removal-command`** — defines `name:`, `pattern:`, `command:`, and optional `fallback:` templates for `/codeo:cleanup`.
- **`wiki/pages`** — customizes the list of wiki pages generated by `/codeo:wiki` (one `<Page>: <what it is for>` line per page, up to 8 pages; `Home` and `_Sidebar` are required).
- **Environment and host points** — `init/host-workflow`, `close/host-workflow`, `close/put-back`, `close/ci-publish-check`, `plan/environment-lease-notes`, `implement/environment-lease-notes`, and `qc/environment-evidence`.

---

## Dev container toolchain and changing `codename`

If you adopted containers (see [[Getting-started]]):

- **Add your project toolchain** inside the `# ---- Project toolchain (yours) -----` section of `.devcontainer/Dockerfile` (this file is a seed and is never overwritten by codeo). List required command names in `tools` in `.codeo/config.json` so container startup and `/codeo:doctor` verify they are present.
- **If you change `codename` later:** Run `bash <plugin>/scripts/containers.sh --force` to update managed scripts, delete and re-seed (or manually update) the four seed files that carry the codename (`.devcontainer/devcontainer.json` and `.codeo/overlays/init.md`, `cleanup.md`, and `close.md`), and rename your host home clone folder to `<newname>-home`. Existing `<old>-N` containers and volumes keep their old names.
- **Moving a project's plugin pin:** Update `plugin.ref` in `.codeo/config.json` (and update `plugin.sha` to the new tag's commit hash, or remove `plugin.sha`) as well as `ref` under `extraKnownMarketplaces.codeo.source` in `.claude/settings.json`, then commit.

---

## Environment variables

Most users never need to change these, but they are available when needed:

| Variable | Default | Purpose |
|---|---|---|
| `CODEO_HOME` | `~/<codename>` | Directory where `install.sh` and the `codeo` host command store helper scripts and sandbox clones. |
| `CODEO_HOME_CLONE` | Unset (uses home container `codeo-<owner>-home`, else current directory if home role) | Path to a `<codename>-home` host clone for `codeo go` and `codeo done`; when set, overrides the home container. |
| `CODEO_HOME_EDITS` | Unset | Set to `allow` before starting Claude Code (or in `.claude/settings.local.json`) to turn off the edit guard in a home or stray checkout for that session. |
| `CODEO_HOME_SYNC` | Unset | Set to `off` to skip automatic home-checkout base-branch fast-forward on entry (and silence the no-`home-sync.sh` notice). |
| `CODEO_HOME_SYNC_TIMEOUT` | `10` | Seconds to wait for `git fetch` during automatic home-checkout sync (positive integer). |
| `CODEO_NO_GH_AUTH` | Unset | Set to `1` to make `install.sh` and every `codeo` command ignore all GitHub token sources (`GH_TOKEN`, `GITHUB_TOKEN`, `gh auth token`) and use public URLs (useful for pre-v1.1.0 releases without `SHA256SUMS`; private repos fail when set). |
| `CODEO_GATE_MAC_HOST` | Unset | Overrides your user `macHost` and `gate.macHost` for one `codeo gate` run. |
| `CODEO_HOST_RECORD` | `$HOME/.codeo-host` | Path to the host snapshot record read by `/codeo:meta` and the workflow clock. |
| `CODEO_MACHINE` | Container volume, sandbox, web session id, or hostname | Separates live signals and lease checkout labels when two checkouts share a host or volume name. |
| `CODEO_GITHUB_LOGIN` | Unset | Used only in hosted web sessions where `gh` cannot resolve your login via `GET /user` (treated as unverified and requires confirmation). |
| `CODEO_SERVE_PORT` | `22` | `sshd` port the home container connects to for the host service. |
| `CODEO_SERVE_HOME` | `CODEO_HOME` (else `~/<codename>`) | Directory holding `serve.conf` and `pool.conf` on the host. |
| `CODEO_SERVE_DIR` | `~/.config/codeo-serve` | Directory inside the home container holding host-service config and keys. |
| `CODEO_POOL_STATE` | `/workspaces/.codeo-pool` | Cursor file in the home container tracking the last-used pool host. |
| `CODEO_POOL_TIMEOUT` | `20` | Seconds to wait for a pool host's Docker daemon or status/ping lookup to answer. |
| `CODEO_LEASE_GRACE_SECONDS` | `3600` | Seconds a queued waiter keeps right of way after a lease frees. |
| `CODEO_LEASE_STALE_SECONDS` | `86400` | Seconds a holder must be quiet before another engineer can steal a lease. |