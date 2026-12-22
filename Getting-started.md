# Getting started

This page walks through installing codeo, setting up a project, and taking your first GitHub issue from filing to a merged pull request.

## 1. Prerequisites

| Tool | Needed for | macOS | Linux and WSL2 |
|---|---|---|---|
| bash 4.3 or later | `codeo` and `install.sh` | `brew install bash` | distribution package |
| `flock` | `codeo` host command | `brew install flock` | `util-linux` |
| `git` (2.31+ recommended for private repos), `grep`, `curl`, `cmp`, `sha256sum` or `shasum` | `codeo`, `install.sh`, and plugin | `brew install git` (others built in) | distribution packages |
| `jq` | Claude Code plugin and scripts | `brew install jq` | distribution package |
| `gh` (GitHub CLI) | GitHub access and boards | `brew install gh` | distribution package or `cli.github.com` |
| `claude` (Claude Code) | host plugin (not needed on host if using the home container) | Claude Code installer | Claude Code installer |
| Docker with BuildKit (Docker 23 or later) | dev containers (`codeo home`, `codeo issue`) | Docker Desktop | Docker Engine |

- **macOS bash:** macOS ships bash 3.2, which `codeo` and `install.sh` cannot use. After `brew install bash`, put `/opt/homebrew/bin` (Apple silicon) or `/usr/local/bin` (Intel) ahead of `/bin` on `PATH` and verify `bash --version` reports 4.3 or later.
- **Windows:** Run everything inside WSL2, as Linux.
- **Sign in to GitHub:** Run `gh auth login` before installing or creating containers. If your project uses a GitHub Projects board, ensure your token has the `project` scope (`gh auth refresh -s project`).

## 2. Install codeo

Run the single install command:

```bash
curl -fsSL https://raw.githubusercontent.com/kbajpai/codeo/main/install.sh | bash
```

This installs the latest release:
- The `codeo` host command (`~/.local/bin/codeo`), its six helper scripts in `${CODEO_HOME:-$HOME/codeo}`, the man page (`~/.local/share/man/man1/codeo.1`), and bash/zsh completions.
- When `claude` is on `PATH`, the `codeo` and `superpowers` Claude Code plugins at user scope. If `claude` is not installed on the host, the installer skips the host plugins and installs the `codeo` command alone.

Every downloaded host-command file is verified against the release's `SHA256SUMS` before anything is moved into place.

### Useful install options

| Option | What it does |
|---|---|
| `--cli-only` | Installs only the `codeo` host command, helpers, man page, and completions (needs no `claude`, `jq`, or `gh`). Ideal for a bare host that runs `claude` inside the home container. |
| `--plugin-only` | Installs or updates only the Claude Code plugins without touching `~/.local/bin/codeo` or `$CODEO_HOME`. Always use this in an adopted project that has its own `codeo` command. |
| `--scope project` | Installs both plugins into the current project's `.claude/settings.json` (run inside the project's git repository and commit the file). |
| `--version vX.Y.Z` | Installs a specific release tag (also used to downgrade; releases before `v1.0.12` require `--plugin-only --version <tag>`). |
| `--replace-command` | Replaces an existing `~/.local/bin/codeo` that belongs to another project or is a broken symlink. Without it, `install.sh` refuses to overwrite another project's command. |

**Private repositories:** If installing from a private repository, fetch the installer through `gh api` while signed in to `gh`:

```bash
gh api 'repos/kbajpai/codeo/contents/install.sh?ref=<tag>' -H 'Accept: application/vnd.github.raw' | bash -s -- --cli-only
```

The installer authenticates using the first valid token in `GH_TOKEN`, `GITHUB_TOKEN`, or `gh auth token --hostname github.com`. Set `CODEO_NO_GH_AUTH=1` to ignore token sources and use public URLs (for example, to install a release older than `v1.1.0` that publishes no `SHA256SUMS`).

### Shell setup (one time)

`install.sh` never edits your shell profile. Add `~/.local/bin` to `PATH` in `~/.zshrc`, `~/.bashrc`, or `~/.bash_profile` (macOS):

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Open a new terminal and check:

```bash
codeo --version
man codeo
```

- If `man codeo` is not found, add `export MANPATH="$HOME/.local/share/man:$(manpath 2>/dev/null)"` to the same profile.
- For tab completion: bash-completion 2.8+ loads `~/.local/share/bash-completion/completions/codeo` automatically under default settings (otherwise add `source ~/.local/share/bash-completion/completions/codeo` to `~/.bashrc`). For zsh, add `fpath=(~/.local/share/zsh/site-functions $fpath)` before `compinit` in `~/.zshrc` (plus `autoload -U compinit && compinit` if not already there).
- **Restart any open Claude Code sessions** so they load the newly installed plugins. Run `claude plugin list` to confirm both `codeo@codeo` and `superpowers@superpowers-marketplace` are enabled.

## 3. Set up a project

Choose either a plain setup (working directly in your host git checkout) or a container setup (using dev containers and optional `sbx` sandboxes). Both require an existing GitHub repository with an `origin` remote and a signed-in `gh`.

### Option A: Plain project setup (no containers)

1. Open your project's git repository in Claude Code and run:
   ```text
   /codeo:setup
   ```
   This creates `.codeo/config.json`, `.codeo/.gitignore`, and `docs/plans/`. Any value it cannot read from `origin` or `origin/HEAD` is written as `TODO-set-me`.
2. Edit `.codeo/config.json` to replace any `TODO-set-me` markers and add your build and test `suites` (plus optional `board`, `models`, `resources`, etc. — see [[Configuration]]):
   ```json
   {
     "suites": [
       { "name": "app", "build": "npm run build", "test": "npm test" }
     ]
   }
   ```
3. Run `/codeo:doctor` and fix any reported failures until it passes (see [[Troubleshooting]]). Note that a new repository has no branch rulesets yet, so the `ruleset*` checks fail until you configure them (or set `gate.mode` to `local`).
4. Commit `.codeo/` and `docs/plans/` so everyone on the project shares the configuration.

### Option B: Adopt codeo with dev containers and sandboxes

From inside your project clone, run the one-command wizard:

```bash
curl -fsSL https://raw.githubusercontent.com/kbajpai/codeo/main/scripts/codeo-init.sh | bash -s -- --env containers
```

(If the codeo plugin is already installed in Claude Code, you can run `/codeo:setup --containers` instead, adding `--codename <name>` if you want a custom short name.)

This writes:
- `.codeo/config.json` with `codename` and a `plugin` pin (`plugin.repo`, `plugin.ref`, `plugin.sha`).
- **Managed scripts** (`.devcontainer/codeo`, `.devcontainer/codeo-*.sh`, `.devcontainer/codeo.1`, `.sbx/codeo-sandbox.sh`, `.devcontainer/scripts/*`), which `/codeo:doctor` checks against the plugin's templates.
- **Seed files** (`.devcontainer/Dockerfile`, `.devcontainer/devcontainer.json`, `.sbx/claude-image`, and `.codeo/overlays/*.md`), which are yours to edit and never overwritten.

Add your project's compilers, SDKs, or CLIs inside the `# ---- Project toolchain (yours) -----` block in `.devcontainer/Dockerfile`, and list required command names in `tools` in `.codeo/config.json`. Then commit and push `.devcontainer/`, `.sbx/`, and `.codeo/` to the base branch, and install the project's own `codeo` command from that branch.

Keep two layout rules in mind:
- A host clone used as a **home checkout** must sit in a folder named `<codename>-home` on the base branch.
- Do not clone the project at `~/<codename>` unless you set `CODEO_HOME` to a different directory (see [[Codeo-command]]).

### Option C: Bare host straight to the home container

If you installed with `--cli-only` and do not want `claude` or a project clone on your host:

```bash
codeo home
codeo shell home
```

`codeo home` builds the image and starts `codeo-<owner>-home` (the first build takes a few minutes). Inside `codeo shell home`, run `claude` and sign in once; the sign-in lives on the home container's volume.

To let `/codeo:init` inside the home container start issue containers automatically on the host, set up the optional host service once: run `codeo update`, ensure `openssh-client` is in `.devcontainer/Dockerfile`, run `codeo home --rebuild`, make sure `sshd` is running (Remote Login on macOS), ensure `gh` works under `sshd` (`gh auth login --insecure-storage` if your token lives in a keyring), and run `codeo serve install` followed by `codeo serve check`.

## 4. Run your first workflow

Once `/codeo:doctor` is clean, take your first issue all the way to a merged pull request:

1. **File the issue** — in Claude Code (inside the home container or home checkout if using containers), run:
   ```text
   /codeo:issue <describe your idea, bug, or task>
   ```
   Answer the numbered questions, review the draft, and approve it. codeo creates the GitHub issue and places its card in Backlog (when a board is configured). If you have a board, run `/codeo:triage` (or move the card manually) to mark it **Ready**.

2. **Start the issue (`init`)** — either:
   - Run `codeo go <N>` on your host (starts a Ready issue headless in the home container and launches its issue container), then enter it with `codeo shell <N>` or `codeo open <N>` (VS Code); or
   - Run `/codeo:init #<N>` inside Claude Code. If you are using containers without the host service, run `codeo issue <N>` (or `codeo issue <N> --sandbox`) on the host and then `codeo shell <N>`.

3. **Plan the work** — in the issue checkout (or same session without containers), run:
   ```text
   /codeo:plan
   ```
   If codeo writes numbered questions in `.codeo/<N>/plan.md`, write your answers under `**Answer:**` and run `/codeo:plan` again. Review and approve the plan written under `docs/plans/`, then commit it.

4. **Implement the plan** — run:
   ```text
   /codeo:implement
   ```
   codeo executes the plan task by task, updates the docs named in the plan, builds each configured suite, and writes `implement.md`.

5. **Quality check (`qc`)** — run:
   ```text
   /codeo:qc
   ```
   (Add `agy` or `agy & claude` to include agy as a reviewer.) codeo runs the build, test suites, acceptance criteria check, documentation check, invariants check, and independent code review. If blocking findings are found, it routes you back to `/codeo:implement` or `/codeo:plan`.

6. **Open the PR, merge, and close** — when QC is clear, run:
   ```text
   /codeo:close
   ```
   codeo archives `.codeo/<N>/` to `.codeo/done/<N>/`, pushes it, and opens the pull request. Review and merge the pull request on GitHub (or queue it with `codeo gate queue <PR#>` if using `gate.mode: "local"`). Then run `/codeo:close` again (or accept its background watch) to prove the merge, clean up the branch and leases, and release the lock.

7. **Clean up and triage** — if you used a container, run `codeo done <N>` on the host to prove the issue finished and remove its container. Run `/codeo:triage` in the home checkout to review any loose ends.

If anything stops along the way, look up the message in [[Troubleshooting]].

## 5. Updating and uninstalling

### Updating

- **Host command + host plugin + home checkout:** Run `codeo update` (use `codeo update --check` to preview changes without writing, or `--cli-only` to skip updating the host Claude plugin).
- **Plugins only (or in an adopted project):** Re-run `install.sh --plugin-only` (add `--version vX.Y.Z` for a specific tag).
- **Important:** One machine holds one codeo plugin version. Replacing the version removes codeo from other project-scope and local-scope installs on the machine (without modifying `.claude/settings.json`) and prints the `claude plugin install codeo@codeo --scope project` (or `--scope local`) command to restore each one. Restart open Claude Code sessions afterwards.
- **Updating superpowers:** `install.sh` leaves an existing superpowers install alone. Update it with `claude plugin update superpowers@superpowers-marketplace` and restart Claude Code.
- **Moving a project's pin:** Update `plugin.ref` (and `plugin.sha` if set, to the commit the tag points at) in `.codeo/config.json`, plus `ref` under `extraKnownMarketplaces.codeo.source` in `.claude/settings.json`, and commit.

### Uninstalling

- **Remove for yourself:** `claude plugin uninstall codeo@codeo`
- **Remove for a project:** Run `claude plugin uninstall codeo@codeo --scope project` inside the project.
- **Remove codeo and its marketplace across all scopes:** Run `claude plugin marketplace remove codeo` from `~` (running it from `~` leaves projects' `.claude/settings.json` files untouched).
- **Remove superpowers (separate):** `claude plugin uninstall superpowers@superpowers-marketplace`
- **Remove host command and service:** If you set up the host service or pool workers, first run `codeo serve remove <name>` for each worker and then `codeo serve uninstall` so the authorized SSH key is cleaned up. Afterwards, delete `~/.local/bin/codeo`, `$CODEO_HOME`, `~/.local/share/man/man1/codeo.1`, and the bash/zsh completion files.
- **Remove from a project repository:** Delete `.codeo/` and `docs/plans/` (if desired), remove the `codeo` entries from `.claude/settings.json`, and commit.
