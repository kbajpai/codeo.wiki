# The `codeo` host command

The `codeo` command runs in a terminal on your host machine. It manages dev containers, `sbx` sandboxes, git worktrees, multi-project registration, the chosen agent engine (`claude` or `agy`), the optional host service and pool of hosts, updates, and the optional local merge queue.

## How `codeo` splits work with `/codeo:*` skills

codeo separates **environment management on the host** from **workflow steps inside Claude Code or `agy`**:

- **The `codeo` command (on your host)** builds, starts, lists, attaches to, opens in VS Code, updates, and removes dev containers, sandboxes, and worktrees; registers projects (`codeo project`); saves the engine (`codeo engine`); runs the host service (`codeo serve`); and runs the local merge queue (`codeo gate`).
- **The `/codeo:*` skills (inside Claude Code or `agy`)** file and claim issues, write plans, build code, run QC, open and close pull requests, triage loose ends, check project health, and publish the wiki. See [[Skills]].

Two host commands bridge both sides:
- **`codeo go <N>`** starts a Ready issue end-to-end: it runs `/codeo:init #<N> --approved` headless inside the home container (or home checkout under Claude Code) and then launches the issue's workspace (container or worktree, on a matching pool host if configured, else locally). Under `agy`, `codeo go` runs `agy --print` unattended in the home container only (on a host home checkout it stops and tells you to run `agy` there yourself or use the home container).
- **`codeo done <N>`** proves the issue is completely finished (in the home container or home checkout, without running `claude` or `agy`) and removes its container (and any Compose sidecars) safely, never using `--force`.

### Home role vs issue role

In a project set up with containers (`/codeo:setup --containers` or `codeo-init.sh --env containers`), a role guard (`.devcontainer/scripts/role.sh`) separates checkouts by role:

| Checkout role | Where it lives | Skills allowed |
|---|---|---|
| **`home`** | Home container (`codeo-<owner>-home`) or host clone named `<codename>-home` on the base branch with no lock | `/codeo:issue`, `/codeo:init`, `/codeo:triage`, `/codeo:cleanup`, and `/codeo:wiki` (once its role-guard overlay is added) |
| **`issue:<N>`** | Issue container (`codeo-<owner>-<N>`), sandbox (`<codename>-<N>`), or host checkout holding `.codeo/active` | `/codeo:plan`, `/codeo:implement`, `/codeo:qc`, `/codeo:close` |
| **Standalone** | Anywhere | `/codeo:setup`, `/codeo:doctor`, `/codeo:meta` |

In a `home`, `stale:?`, or `stray` checkout, the plugin's edit guard (`hooks/home-guard.sh`, registered for both Claude Code and `agy`) also blocks direct edits to project files and non-`.codeo/` git writes so code changes go through an issue. Projects set up with plain `/codeo:setup` (no `--containers`) have no role guard and run all skills in one checkout.

### Managing multiple projects with one `codeo` command

Install `~/.local/bin/codeo` once, then register each project with `codeo project add` (stored in `${XDG_CONFIG_HOME:-~/.config}/codeo/projects.json`):

- **Inside a registered checkout**, `codeo` targets that project automatically from `.codeo/config.json`.
- **Outside a checkout**, pass `--project <codename>` (including `codeo gate --project <codename>`), save a default with `codeo project use <codename>`, or rely on the sole registered project. When several projects are registered and no default is set, `codeo` exits non-zero and asks for `--project <codename>` or `codeo project use`.
- Each registered project keeps its helper scripts and state in its own directory (`${XDG_DATA_HOME:-~/.local/share}/<codename>` or existing `~/<codename>`).
- Running `codeo update` against an adopted project refreshes only that project's helper scripts without overwriting `~/.local/bin/codeo`, `codeo.1`, or shell completions.
- Running `codeo serve sync` registers all projects across your existing controller and worker pool without re-enrolling workers per repository.
- Installing a standalone per-project binary at `~/.local/bin/<codename>` (leaving out the shell completion redirects) continues to work too. Note that `install.sh` refuses to overwrite another project's standalone rendered command at `~/.local/bin/codeo` unless you pass `--replace-command` (or `--plugin-only` to update only plugins).

## `$CODEO_HOME` vs home checkout vs home container

These three names refer to different things:

- **`$CODEO_HOME`** is the host directory where the `codeo` command stores its six helper scripts (`codeo-container.sh`, `codeo-sandbox.sh`, `codeo-host.sh`, `codeo-track.sh`, `codeo-serve.sh`, `codeo-pool.sh`), its saved engine choice (`engine`), sandbox clones, and (unless `CODEO_SERVE_HOME` is set) host-service files (`serve.conf`, `pool.conf`). It defaults to `${XDG_DATA_HOME:-~/.local/share}/<codename>` (for codeo itself, `~/.local/share/codeo`), or an existing non-git `~/<codename>` (`install.sh` uses `${CODEO_HOME:-$HOME/codeo}`). **Do not clone a project repository at `~/<codename>`** when `CODEO_HOME` is unset, or `codeo` stops with `"is a git checkout; set CODEO_HOME"`.
- **The home container (`codeo-<owner>-home`)** is the primary home environment. Created by `codeo home`, it clones the base branch inside Docker and runs `claude` or `agy` there, so your host needs neither a project clone nor a host CLI installation.
- **A home checkout (`<codename>-home`, e.g., `~/codeo-home`)** is a git clone on your host used as the fallback when you want to run `claude` or `agy` directly on the host. Its folder must be named `<codename>-home`, on the base branch, with no workflow lock.

### How `codeo go` and `codeo done` choose the home

1. `CODEO_HOME_CLONE`, if set (always wins over the home container; must be a valid home checkout).
2. The home container `codeo-<owner>-home` (or legacy `codeo-home`), started automatically if stopped.
3. The current directory, if it is a home checkout.
4. Otherwise, they stop and tell you to run `codeo home`.

### Automatic home sync

Entering the home (`codeo home`, `codeo shell home`, `codeo open home`, `codeo go`, `codeo done`, `codeo update`, and home skills' overlays) automatically fast-forwards the base branch to `origin/<baseBranch>` when the checkout is clean and strictly behind. It never stashes, rebases, or discards local changes, and never blocks the command if sync cannot run. Set `CODEO_HOME_SYNC=off` to skip it, or `CODEO_HOME_SYNC_TIMEOUT=<seconds>` (default `10`) to change the fetch limit.

## Subcommands

Run `codeo help` for a list of commands, `codeo help <command>` (or `codeo <command> --help`) for detailed usage, or `man codeo` for the manual page.

### Multi-project management (`codeo project`)

| Command | What it does |
|---|---|
| `codeo project add [--codename <name> --repo <owner>/<repo> [--base <branch>]]` | Register the current checkout (or an explicit project) in `${XDG_CONFIG_HOME:-~/.config}/codeo/projects.json` so one `~/.local/bin/codeo` can manage multiple projects. |
| `codeo project use <codename>` | Save the default project used when running `codeo` outside a registered checkout (overridden per command with `--project <codename>`). |

### Containers, sandboxes, worktrees, and engine

| Command | What it does |
|---|---|
| `codeo engine <claude\|agy>` | Save the default agent engine (`claude` or `agy`) in `$CODEO_HOME/engine`. Overridden per run with `--engine claude\|agy` on `home`, `issue`, and `go`. Pool and service hosts do not receive your saved engine; run `codeo engine` on each host you use. |
| `codeo home [--rebuild] [--engine claude\|agy] [--verbose]` | Build the image and start the home container `codeo-<owner>-home`. `--rebuild` forces an image rebuild (from your local clone if on the base branch and `origin` matches, otherwise from the remote base branch). `--verbose` streams raw Docker build and start output live. |
| `codeo issue <N> [<branch>] [--container \| --sandbox \| --worktree \| --runtime container\|worktree] [--caps <tags>] [--allow-privileged] [--rebuild] [--engine claude\|agy] [--verbose] [--yes] [--override "<words>"]` | Start an issue's container (`codeo-<owner>-<N>`, plus any `container.composeFile` sidecars), `sbx` sandbox (`<codename>-<N>`), or worktree. `--caps` overrides `workspace.capabilities` for pool routing. `--allow-privileged` opts in for one run to privileged `container.*` options (`dockerSocket`, `devices`, `mounts`) when not already allowed in `privileged.json`. `--yes` confirms creating a second environment when an active row already exists on the issue's tracking comment. `--override "<words>"` acts on another owner's container and logs the override on the issue. |
| `codeo shell home` / `codeo shell <N> [--container \| --sandbox] [--override "<words>"]` | Open an interactive shell in the home container or in issue `#<N>`'s container or sandbox (finds the holding pool host automatically). |
| `codeo open home` / `codeo open <N> [--container \| --sandbox] [--override "<words>"]` | Attach VS Code to the container at `/workspaces/<codename>-<N>` (or the home clone) in one window load, or open a sandbox in VS Code. Refuses containers held on another pool host (open them on that host). |
| `codeo list` (or `codeo ls`) `[--verbose]` | List your home container, issue containers, and sandboxes (plus legacy unowned ones). `--verbose` adds image, freshness, resources, workspace lock, labels, and mounts. |
| `codeo rm <N> [--container \| --sandbox] [--force] [--override "<words>"]` | Remove issue `#<N>`'s container (with its volume, image, and any Compose sidecars) or sandbox. Ownership checks still apply even with `--force`. |
| `codeo default sandbox` | Save `sbx` sandboxes as the default backend for `codeo issue` (so `codeo issue <N>` uses a sandbox unless `--container` is passed). |

### One-command issue shortcuts

| Command | What it does |
|---|---|
| `codeo go <N> [--runtime container\|worktree \| --container \| --worktree] [--caps <tags>] [--engine claude\|agy] [--verbose]` | Start a Ready issue: runs `/codeo:init #<N> --approved` in the home container (or home checkout under Claude Code) and launches the issue's workspace (on a matching pool host if configured, else locally). Prints `container:`, `branch:`, and `host:`. `--verbose` streams raw output from the local `codeo issue` fallback. |
| `codeo done <N>` | Prove issue `#<N>` is finished (closed issue, merged PR, deleted branch, no active dossier or leases) and remove its container (and any Compose sidecars) with the safe `codeo rm`. |

### Host service and pool of hosts (`codeo serve`)

The optional host service lets `/codeo:init` inside the home container start issue containers on your host — or distribute them across a pool of hosts (matching `workspace.capabilities` when set). One host is the **controller**; additional hosts join as **workers**.

| Command | What it does |
|---|---|
| `codeo serve install` | Set up the host service on the controller: creates the SSH key on the `<codename>-serve-<owner>` volume, writes `serve.conf`, and adds the forced-command entry to `~/.ssh/authorized_keys`. |
| `codeo serve check` | Verify platform, role (`controller`, `worker (<name>)`, `unconfigured`), `authorized_keys`, `serve.conf`, `gh` login match, key volume, home container mount, Docker access, and (on macOS) `buildx`, Docker config `auths`, and `gh` hosts file token. |
| `codeo serve uninstall` | Remove the host service's `authorized_keys` line, `serve.conf`, `docker-config`, and key volume. On a controller, remove all pool workers first. |
| `codeo serve add <name> <user>@<address>[:<port>]` | Enroll a worker host into the pool (run on the controller; port defaults to `22`). The worker needs `codeo` (updated with `codeo update`), `sshd`, a container engine, and `gh` signed in as the same login readable under `sshd`. |
| `codeo serve hosts [--plain]` | Show enrolled pool hosts with a live status table (or `--plain` for the unprobed plain list; run on the controller). |
| `codeo serve sync` | Register all projects from `projects.json` across your existing controller and worker pool without re-enrolling workers per repository. |
| `codeo serve remove <name>` | Remove a worker host from the pool (run on the controller). |

### Local merge queue (`codeo gate`)

Turns a Linux machine (the gatekeeper) into a serialized merge queue that trial-merges one pull request at a time against `origin/main`, runs matching suites across `host`, `container`, and optional `macos` runners (plus optional PR review), and squash-merges via `gh`. Pass `--project <codename>` to target any registered project from any directory. See [[Configuration]] for `gate.*` keys.

| Command | What it does |
|---|---|
| `codeo gate run <PR#> [--dry-run \| --no-merge]` | Validate one PR and squash-merge it. `--dry-run` makes no GitHub writes; `--no-merge` validates and posts a proof comment without merging. Shows live test progress on a terminal and plain heartbeats off-terminal. |
| `codeo gate next` | Take the oldest eligible PR carrying `gate.queueLabel` and run it (skips refused PRs such as drafts or forks). |
| `codeo gate watch [--interval <s>] [--once]` | Loop `next` every `<s>` seconds (default `60`). `--once` runs one cycle. Re-reads settings before each cycle and exits if effective mode leaves `local`. |
| `codeo gate queue [<PR#>]` / `codeo gate unqueue [<PR#>]` | Add or remove `gate.queueLabel` on a PR (defaults to the current branch's PR). Needs only `gh` and `jq`, so it works on macOS and inside dev containers. |
| `codeo gate status` | Show effective gate settings with their sources, current lock holder and active phase (`busy: PR #<N>, phase: <phase>, …`), and queue. |
| `codeo gate settings [--sources]` | Print effective gate settings (`key=value`), optionally with where each value came from. |
| `codeo gate config set\|unset\|get\|show` | Manage your per-user gate overrides in `$XDG_CONFIG_HOME/codeo/gate.json` (`~/.config/codeo/gate.json`). |

### Maintenance and help

| Command | What it does |
|---|---|
| `codeo update [--check \| --dry-run] [--version <tag>] [--cli-only] [-q \| --quiet] [--color=auto\|always\|never]` | Update `codeo`, its six helper scripts, `codeo.1`, bash/zsh completions, any installed host `codeo` plugin in Claude Code or `agy` (unless `--cli-only`), and a clean running home checkout (unless `CODEO_HOME_SYNC=off`). Prints drift hints if the home image needs a rebuild or pool workers are behind. `--check` exits `100` if anything would update, `0` otherwise. Adopted projects follow their base branch and refuse `--version`; when targeting another registered project through a single `~/.local/bin/codeo`, only that project's helper scripts are refreshed. |
| `codeo completion bash` / `codeo completion zsh` | Print the shell completion script for bash or zsh. |
| `codeo --version` | Print the `codeo` command's version. |
| `codeo help [<command>]` | Show help for `codeo` or a specific subcommand. |

## `CODEO_*` environment variables

### Host command, engine, paths, and home checkout

| Variable | Default | What it does |
|---|---|---|
| `CODEO_HOME` | `${XDG_DATA_HOME:-~/.local/share}/<codename>` (or existing non-git `~/<codename>`; `~/.local/share/codeo` or `~/codeo` for codeo itself) | Directory where `codeo` keeps its six helper scripts, saved `engine` file, and sandbox clones. |
| `CODEO_HOME_CLONE` | unset | Path to a host home checkout (`<codename>-home`). When set, `codeo go`, `codeo done`, and `codeo update` use it instead of the home container. |
| `CODEO_HOME_SYNC` | unset | Set to `off` to skip automatic fast-forwarding of the home checkout on entry and during `codeo update`. |
| `CODEO_HOME_SYNC_TIMEOUT` | `10` | Seconds to wait for the home-sync `git fetch` (positive integer). |
| `CODEO_HOME_EDITS` | unset | Set to `allow` when starting Claude Code (or in `.claude/settings.local.json` `env`) to turn off the home edit guard for that session. |
| `CODEO_HOST_MODE` | auto-detected | Override host-engine mode (`claude` or `agy`) for `install.sh`, container start/plugin scripts, `review.sh`, and subagent-model hooks. |
| `CODEO_VERBOSE` | unset | Set to `1` (any non-empty value other than `0`) to stream raw Docker build, clone, and start output live on `codeo home`, `codeo issue`, and `codeo go`'s local container fallback. |
| `CODEO_ROOT` | plugin registry lookup | Override the installed codeo plugin directory (must contain `scripts/lock.sh`). |
| `CODEO_CONTEXT` | local clone on matching branch, else remote | Override the local `.devcontainer` build context directory used for Docker image builds. |
| `CODEO_REPO_URL` | project's repository | Override the git repository URL cloned by containers/sandboxes and read for release tags (disables using a local clone as build context). |
| `CODEO_RAW_URL` | GitHub raw/API URL | Override the base URL `codeo update` downloads files from (skips release lookup, token auth, and `SHA256SUMS` verification; cannot combine with `--version`). |
| `CODEO_NO_GH_AUTH` | unset | Set to `1` to make `install.sh` and `codeo` commands ignore all GitHub token sources (`GH_TOKEN`, `GITHUB_TOKEN`, `gh auth token`) and use public URLs. |
| `CODEO_PLUGIN_REPO` | `kbajpai/codeo` | Override the plugin repository (`owner/name`) written as `plugin.repo` by `codeo-init.sh` and `/codeo:setup`. |
| `CODEO_PLUGIN_URL` | `https://github.com/<CODEO_PLUGIN_REPO>.git` | Override the git mirror URL used to look up release tags during setup and doctor checks. |
| `CODEO_SBX` | `sbx` (or `sbx.exe` in WSL) | Override the `sbx` executable used for sandboxes. |
| `CODEO_CODE` | `code` | Override the VS Code executable used by `codeo open --sandbox`. |
| `CODEO_TRACK` | `codeo-track.sh` beside the script | Override the tracking-comment helper script path. |
| `CODEO_OWNER` | *(ignored)* | Ignored for container identity; `codeo` always uses your GitHub login from `gh api user` and prints a note if this variable is set. |

### Host service and pool

| Variable | Default | What it does |
|---|---|---|
| `CODEO_SERVE_PORT` | `22` | `sshd` port the home container connects to. |
| `CODEO_SERVE_HOME` | `$CODEO_HOME`, else `~/<codename>` | Host directory storing `serve.conf` and `pool.conf`. |
| `CODEO_SERVE_DIR` | `~/.config/codeo-serve` | Directory inside the home container storing `client.conf`/`pool.conf`, `id_ed25519`, and `known_hosts`. |
| `CODEO_POOL_STATE` | `/workspaces/.codeo-pool` | Cursor file inside the home container recording the last pool host used. |
| `CODEO_POOL_TIMEOUT` | `20` | Seconds a pool host has to answer `status`, `info`, `ping`, or holder lookups (positive integer). |

### Reviews, gate, live signals, leases, and clock

| Variable | Default | What it does |
|---|---|---|
| `CODEO_CROSS_ENGINE` | unset (`review.crossEngine` in config, default `false`) | Per-session opt-in (`1`) or force-off (`0`) for cross-engine calls (`agy` from Claude Code, or headless `claude` from `agy`) across `review.sh`, `/codeo:wiki`, and `gate.prReview`. Overrides `review.crossEngine`. |
| `CODEO_REVIEW_DEFAULT` | unset | Personal default review engine (`agy`, `both`, or `claude`) for `/codeo:qc`, `/codeo:plan`, `/codeo:issue`, and `/codeo:triage`. Set in your own shell, never in committed container files; still shows the manifest and waits for confirmation. Under Claude Code without cross-engine opt-in, `agy` and `both` are ignored with the single-engine message. Ignored by `init`, `implement`, and `wiki`. |
| `CODEO_GATE_MAC_HOST` | unset | Override `gate.macHost` (both repo and user settings) for one `codeo gate` run. |
| `CODEO_GATE_CACHE_DIR` | `${XDG_CACHE_HOME:-$HOME/.cache}/codeo-gate/<repo>/<suite>/` | Exported by `codeo gate` on macOS workers for suites declaring `suites[].cacheDirs`. |
| `CODEO_PROGRESS` | unset | Set to `0` to suppress live terminal progress and non-terminal heartbeat output across `codeo gate`, `codeo-init.sh`, `doctor.sh`, `wiki.sh`, and `review.sh` (`1` forces terminal progress). |
| `CODEO_GATE_HEARTBEAT` | `30` | Seconds between plain heartbeat lines during long `codeo gate` phases when stderr is not a terminal (positive integer). |
| `CODEO_MACHINE` | volume, sandbox, web session, or hostname | Machine label distinguishing two containers or local checkouts that share a volume name or hostname for live signals and leases. |
| `CODEO_GITHUB_LOGIN` | unset | Login fallback used only in hosted web sessions (`CLAUDE_CODE_REMOTE=true`) where `GET /user` is unavailable (treated as unverified; ignored elsewhere). |
| `CODEO_LIVE_REFRESH_SECONDS` | `300` | Minimum seconds between live-session heartbeat pushes. |
| `CODEO_LIVE_TTL_SECONDS` | `900` | Seconds before an inactive live-session signal expires. |
| `CODEO_LIVE_PUSH_TIMEOUT` | `8` | Timeout in seconds for each live-signal git/REST operation. |
| `CODEO_LEASE_GRACE_SECONDS` | `3600` | Seconds a queued lease waiter keeps right of way after a lease frees. |
| `CODEO_LEASE_STALE_SECONDS` | `86400` | Seconds of inactivity before another engineer may steal a lease. |
| `CODEO_HOST_RECORD` | `$HOME/.codeo-host` | Path to the host record file read by `/codeo:meta` and the clock. |