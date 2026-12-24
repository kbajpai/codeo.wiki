# Configuration

A project's shared codeo settings live in `.codeo/config.json`, committed to the repository so everyone shares them. Per-user overrides for the local merge queue live outside the repository in `$XDG_CONFIG_HOME/codeo/gate.json`, and skill customizations live in `.codeo/overlays/<skill>.md`.

## `.codeo/config.json`

Four keys are required: `schema`, `repo.owner`, `repo.name`, and `baseBranch`. None may be missing or left at the `TODO-set-me` marker that `/codeo:setup` writes when it cannot read a value.

- Dotted names in the tables below represent nested JSON objects (for example, `plugin.ref` is written `{"plugin": {"ref": "v1.0.14"}}`). `/codeo:doctor` fails flat keys containing dots and fails any unknown key (with a `did you mean` hint when one edit away).
- Every other key is optional and uses the default shown below.

### Required keys

| Key | Default | What it does |
|---|---|---|
| `schema` | *(required)* | Config format version integer (currently `1`). A value newer than the plugin understands is refused. |
| `repo.owner` | *(required)* | GitHub owner of the repository. |
| `repo.name` | *(required)* | GitHub name of the repository. |
| `baseBranch` | *(required)* | Branch workflows start from and pull requests target (for example, `main`). |

### Project and suites

| Key | Default | What it does |
|---|---|---|
| `codename` | none (required for container scripts; written by `/codeo:setup --containers`) | Short project name used for clones, containers, and sandboxes (`<codename>-home`, `<codename>-<N>`). Lower-case letters, digits, and single hyphens, starting with a letter, 2–30 characters. |
| `plugin.repo` | none | Codeo plugin repository (`owner/name`) installed inside dev containers. Set together with `plugin.ref`. |
| `plugin.ref` | none | Release tag (`vN.N.N`) of codeo installed inside dev containers. Branch names and commit SHAs are refused. |
| `plugin.allow` | default branch's `plugin.repo` | List of repositories (`owner/name`) a dev container is allowed to install codeo from. Read only from `origin`'s default branch, so a feature branch cannot widen it. |
| `plugin.sha` | none | Optional 40-character commit SHA that `plugin.ref` must resolve to. Refuses container install if the tag points elsewhere or cannot be looked up. |
| `suites[].name` | *(required per suite)* | Suite name. |
| `suites[].paths` | none | Globs of changed files that trigger this suite (`*` stays in a folder, `**` crosses folders). When a changed path matches no suite, every suite runs. |
| `suites[].build` | none (`/codeo:doctor` requires it) | Build command run by `/codeo:implement` and `/codeo:qc`. |
| `suites[].test` | none (`/codeo:doctor` requires it) | Test command run by `/codeo:qc`. |
| `suites[].filter` | none (whole `test` command) | Command template to run a single test, with `{}` replaced by the test name. |
| `suites[].parallel` | `false` | Set `true` to allow this suite to run in parallel with other parallel suites. |
| `skipGlobs` | none | Globs of changed files to ignore when deciding which suites run. |
| `tools` | none | List of bare command names (e.g. `["shellcheck", "python3"]`) that must exist inside the dev container; checked on container start and by `/codeo:doctor`. Also install them in `.devcontainer/Dockerfile`. |
| `docsDir` | `docs` | Project documentation directory. |
| `plansDir` | `docs/plans` | Relative path where `/codeo:plan` saves implementation plans. |
| `invariants` | none | Path to the project's invariants document; read by `/codeo:plan` and checked by `/codeo:qc`. |
| `modules` | none | Optional modules. Only `wiki` has an effect: it means hand-written wiki pages kept in the repository (separate from `wiki.publish`). |
| `wiki.publish` | `false` | Boolean. Turns on `/codeo:wiki` and the post-merge refresh offer in `/codeo:close` when docs change. |
| `labelTypes` | `enhancement:feat`, `bug:fix`, `documentation:docs` (others `chore`) | Maps GitHub issue labels to branch prefixes. Setting this replaces the defaults whole. |
| `stacks` | none | Written by `/codeo:setup --stack <name>`; informational only. |

### Board and issues

| Key | Default | What it does |
|---|---|---|
| `board.owner` | none (required when `board` is set) | Owner of the GitHub Projects board. |
| `board.gateProject` | none (required when `board` is set) | Project number whose Ready column gates `/codeo:init`. |
| `board.projects` | just `board.gateProject` | List of project numbers whose cards move as a workflow advances. |
| `board.statuses.backlog` | `Backlog` | Column name for backlog issues. |
| `board.statuses.ready` | `Ready` | Column name for issues allowed to start. |
| `board.statuses.inProgress` | `In progress` | Column name for active workflows. |
| `board.statuses.inReview` | `In review` | Column name for open pull requests. |
| `board.statuses.done` | `Done` | Column name for merged issues. |
| `issue.priority` | `false` | Set `true` so `/codeo:issue` proposes and applies one of `priority: blocker`, `priority: high`, `priority: medium`, or `priority: low` (`/codeo:doctor` checks those labels exist). |
| `prune.keep` | `25` | Number of newest archived dossiers kept by `scripts/prune.sh` (older ones are pruned only when triaged, cleanup-recorded, and unlinked). |
| `triage.parkedDays` | `7` | Days without a pushed change before `/codeo:triage` flags an in-flight workflow as parked. |

### Environment and leases

| Key | Default | What it does |
|---|---|---|
| `resources[].name` | *(required per resource)* | Name of an exclusive resource that only one workflow may lease at a time. |
| `resources[].paths` | none | Globs of files needing this resource (used by `/codeo:plan` for footprints, or for deploy detection when the resource is `environment.resource`). |
| `resources[].parameterised` | `false` | Set `true` to lease per matched path segment (`<name>:<suffix>`, e.g., `skill:plan` and `skill:qc` running side by side). |
| `environment.resource` | none | Resource name representing the project's shared environment. Leased by `/codeo:implement` when needed, released by `/codeo:qc` on a clear verdict (or by `/codeo:close`). |
| `environment.hooks.start` | skipped | Command run first on environment lease take (non-zero refuses take; must be safe to run twice). |
| `environment.hooks.preflight` | skipped | Command run after `start` (non-zero refuses take; safe to run twice). |
| `environment.hooks.activate` | skipped | Command run after `preflight` (non-zero refuses take; safe to run twice). |
| `environment.hooks.revoke` | skipped | Command run on release or failed take (failures ignored). |
| `environment.hooks.deploy` | none | Project deploy command; its last line of output is recorded as the deployed revision. |
| `environment.hooks.deployed` | none | Command printing tab-separated workload rows (`name`, `revision`, `state`, optional `declared`) for `/codeo:qc`. |
| `hooks.onLeaseChange` | none | Top-level `hooks` key (not under `environment`). Command run after every lease change pushed to `origin` without failing the workflow. |

### Models, reviews, gate, CI, and clock

| Key | Default | What it does |
|---|---|---|
| `models.subagent` | `sonnet` | Model for workflow subagents in `claude` host mode (enforced by a hook while `.codeo/active` exists). |
| `models.reviewer` | `opus` | Model for the Claude code reviewer in `/codeo:qc` (the one subagent allowed to differ). |
| `models.agy.subagent` | mapped from `models.subagent` (`flash`) | Optional `agy` subagent model tier (`flash_lite`, `flash`, `pro`, `inherit`) enforced by `hooks/subagent-model.sh` in `agy` host mode. When unset, Claude tiers map automatically (`haiku`→`flash_lite`, `sonnet`→`flash`, `opus`→`pro`). |
| `models.agy.reviewer` | mapped from `models.reviewer` (`pro`) | Optional `agy` QC reviewer model tier (`flash_lite`, `flash`, `pro`, `inherit`) enforced by `hooks/subagent-model.sh` in `agy` host mode. |
| `review.backend` | `agy` | Default headless backend for `scripts/review.sh`, `scripts/wiki.sh`, and `gate.prReview`: `agy` or `claude` (overridden per call with `--backend <agy\|claude>`). |
| `review.crossEngine` | `false` | Boolean opt-in enabling cross-engine calls (`agy` from `claude` host mode, or headless `claude` from `agy` host mode) across `review.sh`, `/codeo:wiki`, and `gate.prReview`. Single-engine isolation is the default; per-session `CODEO_CROSS_ENGINE=1` (or `0` to force off) overrides this key. |
| `review.agy.command` | `agy` | Command name on `PATH` or path to the `agy` CLI. |
| `review.agy.model` | `agy`'s own | Model name for `agy` (from `agy models`). |
| `review.agy.effort` | `agy`'s own | Effort level for `agy`: `low`, `medium`, `high`, `xhigh`, or `max`. |
| `review.agy.timeout` | `600` | Timeout in seconds for an `agy` run (positive JSON integer). |
| `review.agy.repoContext` | `false` | Boolean. When `true`, sends a copy of the committed tree at `HEAD` (without `.codeo/`, `plansDir`, symlinks, or dossier files) to Google for reviews. `map` and `pr` always send the copy; `tests` and `wiki` never do. |
| `review.agy.mapRepos` | `[]` | Additional local git repository roots (at committed `HEAD`) sent to Google during `/codeo:init agy map`. Must be absolute paths for `/codeo:init`. |
| `review.agy.points.<point>.model` | `review.agy.model` | Per-point model override for any of the eight points: `qc`, `plan`, `issue`, `triage`, `wiki`, `map`, `tests`, `pr`. |
| `review.agy.points.<point>.effort` | `review.agy.effort` | Per-point effort override (`low`, `medium`, `high`, `xhigh`, `max`) for any of the eight points. |
| `review.claude.command` | `claude` | Command name on `PATH` or absolute path for headless `claude -p` read-only reviews (relative paths with a slash are refused by `codeo gate`). |
| `review.claude.model` | `claude`'s own | Optional model name passed as `--model` to `claude -p`. |
| `review.claude.effort` | `claude`'s own | Optional effort passed as `--effort` (`low`, `medium`, `high`, `xhigh`, or `max`). |
| `review.claude.timeout` | `600` | Timeout in seconds for headless `claude -p` (positive JSON integer). |
| `review.claude.repoContext` | `false` | Boolean. Whether to export a copy of the committed tree at `HEAD` (without `.codeo/`, symlinks, or dossier-shaped files) into the scratch directory for `claude -p` (`map` and `pr` always export it; `wiki` and `tests` never do). |
| `review.claude.mapRepos` | `[]` | Additional local git repository roots exported for `review.sh --backend claude` at the `map` point (same rules as `review.agy.mapRepos`). |
| `review.claude.points.<point>.model` | `review.claude.model` | Per-point model override for headless `claude -p` across the eight points (`qc`, `plan`, `issue`, `triage`, `wiki`, `map`, `tests`, `pr`). |
| `review.claude.points.<point>.effort` | `review.claude.effort` | Per-point effort override (`low`, `medium`, `high`, `xhigh`, `max`) for headless `claude -p` across the eight points. |
| `gate.mode` | `github` | Repository default merge mode: `github` (GitHub rulesets and required checks) or `local` (`codeo gate` on a Linux gatekeeper). Overridable per user. |
| `gate.macHost` | none | SSH host of a stateless Mac that runs `tests/mac-check.sh` on trial merges. Overridable per user or via `CODEO_GATE_MAC_HOST`. |
| `gate.macMode` | `required` if `macHost` is set, else `off` | `off`, `advisory` (note failure/outage and merge), or `required` (block merge on Mac failure). Overridable per user. |
| `gate.prReview` | `off` | `off`, `advisory`, or `required` for `codeo gate` running the `pr` review on the trial tree (uses `review.backend`, default `agy`). Setting `advisory` or `required` with `agy` is standing consent to send the trial tree to Google. Overridable per user. |
| `gate.queueLabel` | `ready-to-merge` | Pull request label that enters a PR into `codeo gate` (repository-wide, not per-user). |
| `ci.requiredChecks` | `["tests", "qc-verdict"]` | Status checks `/codeo:doctor` requires on the base branch's ruleset (`qc-verdict` must come from GitHub Actions integration id `15368`; every other check must be pinned to its app's integration id). |
| `clock.chat` | `summary` | What the clock prints in chat: `off` (nothing), `summary` (workflow total once at `/codeo:close`), or `step` (compact table at every step plus the close summary). |
| `clock.comment` | `summary` | `summary` posts the workflow total comment on the issue at `/codeo:close`; `off` posts nothing. |
| `clock.stepTokens` | `false` | Boolean. When `true` and `clock.chat` is `step`, prints a per-model token table beneath each step's clock table. |

### Example `.codeo/config.json`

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

## Per-user local gate settings

Each engineer can override `gate.mode`, `gate.macHost`, `gate.macMode`, and `gate.prReview` locally without editing `.codeo/config.json`. Settings are stored per repository (`owner/name` in lowercase) in `$XDG_CONFIG_HOME/codeo/gate.json` (default `~/.config/codeo/gate.json`, mode `0600`):

```bash
codeo gate config set mode local
codeo gate config set macHost mini
codeo gate config set macMode advisory
codeo gate config show
codeo gate settings --sources
codeo gate config unset mode
```

Resolution order: `CODEO_GATE_MAC_HOST` (`env`, for `macHost` only) → your user file (`user`) → `.codeo/config.json` (`repo`) → built-in default (`default`). Note that `/codeo:doctor`'s seven `ruleset*` checks follow the repository's committed `gate.mode`, not your personal override.

## Project overlays (`.codeo/overlays/<skill>.md`)

To tailor a skill to your project without editing the plugin, add an overlay file at `.codeo/overlays/<skill>.md` with `## <point>` sections. Overlays can add checks or narrow behavior, but never override a skill's hard rules. Run `/codeo:doctor` after editing to verify every section heading is registered and unique.

Common extension points:
- **`role-guard`** (every workflow skill plus `triage`, `cleanup`, `wiki`): run your project's checkout role check before the skill starts.
- **`host-workflow`** (`init`, `close`): describe how your container or machine workflow starts and cleans up issue checkouts.
- **`start-section`** (`issue`): customize the "How to start this issue" Markdown appended to new issues (use `<N>` for the issue number).
- **`plan-shape`**, **`proof-of-done`**, **`environment-lease-notes`**, **`wiki-rules`** (`plan`, `implement`, `qc`): tailor plan structure, task proof format, environment lease notes, and documentation rules.
- **`invariants-extra`** (`qc`), **`environment-evidence`** (`qc`): add project-specific review rules or environment checks.
- **`put-back`**, **`ci-publish-check`** (`close`): specify how to restore a shared environment on stash/abandon, or what CI publish artifacts to check after merge.
- **`todo-excludes`** (`triage`): glob patterns to exclude from `--todos` scans.
- **`removal-command`** (`cleanup`): `name:`, `pattern:`, `command:`, and optional `fallback:` lines used to print container removal commands.
- **`pages`** (`wiki`): list of `<Page>: <purpose>` lines for `/codeo:wiki` (at most 8 pages; `Home` and `_Sidebar` required).

## Changing a project's codename or plugin pin

- **Moving the plugin pin:** Update `plugin.ref` in `.codeo/config.json` (and `plugin.sha` if set, to the commit the new tag resolves to — not the tag itself) and `ref` under `extraKnownMarketplaces.codeo.source` in `.claude/settings.json`, then commit. See [[Getting-started]] for updating your local plugin copy.
- **Changing `codename`:** After editing `codename` in `.codeo/config.json`, run `bash <plugin>/scripts/containers.sh --force` to update managed scripts. Seed files are never overwritten, so update or delete-and-reseed `.devcontainer/devcontainer.json` and `.codeo/overlays/{init,cleanup,close}.md`, and rename your host home clone folder to `<newname>-home`.