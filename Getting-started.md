This guide walks through installing codeo, setting up a project, running your first workflow from issue to merged pull request, and optionally using dev containers or sandboxes.

## 1. Prerequisites

Install these tools before running the codeo installer (`install.sh` checks `bash`, `jq`, `git`, `gh`, and `claude` and reports anything missing or too old, but does not install them for you):

| Tool | Needed for | macOS | Linux and WSL2 |
|---|---|---|---|
| `bash` 4.3 or later | `install.sh` and `codeo` | `brew install bash` | Your distribution's `bash` |
| `jq`, `git`, `curl` | Plugin and host command | `brew install jq git` | Your distribution's packages |
| `gh` | GitHub access | `brew install gh` | Your distribution's package or `cli.github.com` |
| `claude` | Running codeo skills | Install Claude Code | Install Claude Code |

*(Windows runs everything inside WSL2, as Linux.)*

On **macOS**, the system `bash` is 3.2, which is too old. After running `brew install bash`, put Homebrew's `bin` directory first on `PATH` (`/opt/homebrew/bin` on Apple silicon, `/usr/local/bin` on Intel) and verify `bash --version` prints 4.3 or later.

Sign in to GitHub and Claude Code once:

```bash
gh auth login
claude
```

*(If your project uses a GitHub Projects board, make sure your `gh` token has the `project` scope: `gh auth refresh -s project`.)*

If you plan to use **dev containers** and the `codeo` host command, also install:
- **Docker with BuildKit** (Docker 23 or later) — Docker Desktop on macOS, Docker Engine on Linux/WSL2
- **`flock`** — `brew install flock` on macOS, `util-linux` on Linux

If you plan to use **`sbx` sandboxes** for issues instead of Docker containers, install `sbx` (note that `codeo home` still uses a Docker container).

---

## 2. Install the codeo plugin

Run one command to install the latest release of codeo and the `superpowers` plugin it builds on for your user across all projects:

```bash
curl -fsSL https://raw.githubusercontent.com/kbajpai/codeo/main/install.sh | bash
```

Restart any open Claude Code sessions so the plugins and `/codeo:` commands load. You can verify the install with `claude plugin list`.

### Installer options

- **Install a specific release (or downgrade):**
  ```bash
  curl -fsSL https://raw.githubusercontent.com/kbajpai/codeo/main/install.sh | bash -s -- --version v1.0.13
  ```
- **Install for a single project (`--scope project`):** Run inside the project's git repository to write `.claude/settings.json` with a pinned release `ref`. Commit `.claude/settings.json` so teammates who open and trust the folder are offered both plugins:
  ```bash
  curl -fsSL https://raw.githubusercontent.com/kbajpai/codeo/main/install.sh | bash -s -- --scope project
  ```

### Updating and uninstalling

- **Update codeo:** Read `CHANGELOG.md` first, then run `install.sh` again. Because one machine holds one codeo version, replacing it uninstalls project-scope and local-scope copies on the machine and prints a `claude plugin install codeo@codeo --scope project` (or `--scope local`) command to restore each without modifying `.claude/settings.json`.
- **Update superpowers:** `install.sh` leaves an already-installed `superpowers` alone. Update it with `claude plugin update superpowers@superpowers-marketplace` and restart Claude Code.
- **Uninstall codeo:** Run `claude plugin uninstall codeo@codeo` for your user copy (or add `--scope project` inside a project). To remove codeo and its marketplace across all scopes on the machine without touching project settings files, run `claude plugin marketplace remove codeo` from outside any project (`cd ~` first). If you set up the host `codeo` command and host service, remove any enrolled pool hosts (`codeo serve remove <name>` on the controller, or `codeo serve uninstall` directly on a worker if the controller cannot be reached) and run `codeo serve uninstall` on the controller before deleting `~/.local/bin/codeo`, `~/<codename>`, the man page, and the shell completions. To remove codeo from a project repository, delete `.codeo/` and `docs/plans/` (or keep the plans), remove the `codeo` entries from `.claude/settings.json`, and commit.

---

## 3. Set up a project

Your project must already be a GitHub repository with an `origin` remote. Open the project in Claude Code and run these steps once:

### Step 1: Run `/codeo:setup`

```text
/codeo:setup
```

This creates:
- `.codeo/config.json` — starter configuration with `schema`, `repo.owner`, `repo.name` (from `origin`), `baseBranch` (from `origin/HEAD`), and empty `suites` and `resources`
- `.codeo/.gitignore` — ignores per-checkout files such as the workflow lock
- `docs/plans/` — where `/codeo:plan` saves implementation plans

If setup cannot read a value from `origin`, it writes `TODO-set-me` and warns you; replace any `TODO-set-me` markers before running `/codeo:doctor`.

Optional flags:
- `--codename <name>` — sets a short project name (2–30 lowercase letters, digits, and single hyphens, starting with a letter) used for container and clone names.
- `--containers` — also writes dev container, `sbx` sandbox, and role-guard overlay files, plus `codename` and the `plugin.repo`/`plugin.ref`/`plugin.sha` pin. (Unlike plain `/codeo:setup`, `--containers` alone or with `--codename` can also be run over an existing `config.json`.)
- `--stack <name>` — records a stack name under `stacks` in `config.json`.

### Step 2: Edit `.codeo/config.json`

Most projects configure `suites` first so `/codeo:implement` and `/codeo:qc` know how to build and test:

```json
{
  "suites": [
    { "name": "app", "build": "npm run build", "test": "npm test" }
  ]
}
```

See [[Configuration]] for all available keys, including GitHub Projects boards, priority labels, shared environments, models, dossier pruning, and CI checks.

### Step 3: Run `/codeo:doctor`

```text
/codeo:doctor
```

`/codeo:doctor` runs all checks in one pass and reports every failure. On a brand-new repository, the `ruleset*` checks (and `plugin-allow` in a project that pins the plugin) are expected to fail until your base branch has branch protection / rulesets requiring pull requests, reviews, `CODEOWNERS`, required status checks (`tests` and `qc-verdict`, or your own `ci.requiredChecks`), and protected issue-branch prefixes, and `.codeo/config.json` is on the default branch. On a public repository that runs `qc-verdict` on `pull_request_target`, you also need a GitHub Actions policy allowing that event for `.github/workflows/qc-verdict.yml`, or the workflow ends in `startup_failure`. Fix what it reports (see [[Troubleshooting]]) and rerun until clean.

### Step 4: Commit the setup

Commit `.codeo/` and `docs/plans/` to your base branch so everyone on the project shares the configuration.

---

## 4. Run your first workflow

Each step owns one dossier file under `.codeo/<N>/` and ends with a three-part closing block (above it, the five work steps — `init`, `plan`, `implement`, `qc`, and `close` — print a wall-time performance table and a token table for that run):

```text
---
**Done:** <what this run did, in plain words>
**Next goal:** <the one outcome to reach next, and the skill that gets there>
**Steps:**
1. <the exact command to run first>
2. <the action after it>
```

Run the command in step 1 to move forward. If a step is interrupted, run it again and it resumes from its dossier and GitHub.

### Step 1: File an issue (`/codeo:issue`)

```text
/codeo:issue <describe the idea, bug, or problem>
```

codeo asks clarifying questions, shows you the finished draft in the conversation, and files the GitHub issue only after you approve. It saves its dossier on the `codeo/intake` branch and leaves your working branch untouched. If your project uses a board, the card is placed in **Backlog**.

### Step 2: Start work (`/codeo:init`)

If your project uses a board, mark the issue **Ready** first (run `/codeo:triage` and choose *mark Ready*, or move the card on the board). Then start it:

```text
/codeo:init #<N>
```

codeo verifies your GitHub identity, atomically claims the issue (`codeo-claim/<N>`) and pushes the new branch (`<type>/<N>-<slug>`) with `.codeo/<N>/init.md` and `issue.md`, assigns you, moves the board card to **In progress**, and takes the workflow lock (`.codeo/active`). Add `agy map` if you want `agy` to write an editable `## Context map` section into `init.md` after you confirm the files and bytes to send (see [[Skills]]). In a plain project without a role guard, it switches to the new branch and hands off to `/codeo:plan` in the same session.

### Step 3: Design and plan (`/codeo:plan`)

```text
/codeo:plan
```

codeo explores the codebase and writes any design questions into `.codeo/<N>/plan.md`, stopping until you fill in your answers there and run `/codeo:plan` again. It checks the planned footprint against other in-flight workflows, asks about any overlaps, and saves the approved plan under `docs/plans/` (or a reference doc under `docs/`). Review and commit the plan file before moving on.

### Step 4: Implement (`/codeo:implement`)

```text
/codeo:implement
```

codeo merges the latest base branch into your issue branch, executes the committed plan task by task (committing each task), updates any documentation pages the plan names, takes the shared environment lease and deploys if configured and needed, builds your configured suites, and hands off to `/codeo:qc`. Add `agy tests` if you want `agy` to stage blind spec tests from the acceptance criteria and plan for your approval before task execution begins (see [[Skills]]).

### Step 5: Quality check (`/codeo:qc`)

```text
/codeo:qc
```

codeo merges the latest base branch, builds and runs the configured test suites, verifies each acceptance criterion, checks invariants and documentation, and runs an independent code review (Claude by default; add `agy` or `agy & claude` to request a review from `agy` — see [[Skills]]). It never fixes issues itself: it either gives a clear verdict pointing to `/codeo:close`, or sends findings back to `/codeo:implement` or `/codeo:plan`.

### Step 6: Open the PR, merge, and finish (`/codeo:close`)

```text
/codeo:close
```

On the first run, `/codeo:close` archives `.codeo/<N>/` to `.codeo/done/<N>/`, pushes it, opens the pull request, and moves the board card to **In review**.

Review and merge the pull request on GitHub (codeo never merges for you), then run `/codeo:close` again (or accept its background watch where offered; background watch is not offered in a hosted web session). If review feedback, a merge conflict, or base-branch changes to graded files come up, `/codeo:close` sends the work back through `/codeo:implement` and `/codeo:qc`. Once the merge is verified, it asks whether to delete the remote branch, cleans up your leftover live-signal branches and `codeo-claim/<N>`, releases leases, moves the card to **Done**, posts the workflow total comment on the issue, and removes `.codeo/active`.

To park an unfinished workflow instead of closing it, run `/codeo:close --stash`. After a merge, run `/codeo:triage` to review any loose ends.

---

## 5. Optional: Dev containers, sandboxes, and the `codeo` host command

If you want each issue to run in its own isolated container (or `sbx` sandbox) with a dedicated home container for `/codeo:issue`, `/codeo:init`, `/codeo:triage`, `/codeo:cleanup`, and `/codeo:wiki`, you can adopt codeo's container templates.

### Adopt containers in a project

Either run `/codeo:setup --containers` in Claude Code, or run the one-command wizard from inside your project's clone:

```bash
curl -fsSL https://raw.githubusercontent.com/kbajpai/codeo/main/scripts/codeo-init.sh | bash -s -- --env containers
```

Commit `.devcontainer/`, `.sbx/`, and `.codeo/` and push them to your base branch.

**Four conditions to keep in mind:**
1. **The repository must be public.** Container image builds from Git URLs, container clones, and `raw.githubusercontent.com` downloads use no credentials (the `sbx` sandbox route clones using the host's own `git`).
2. **Name your host home clone `<codename>-home`** and keep it on the base branch, or the shipped role guard treats it as `stray` and refuses home skills there.
3. **Do not clone the project at `~/<codename>`**, because the `codeo` host command uses `~/<codename>` (`CODEO_HOME`) for its scripts and sandbox clones. Keep your clone elsewhere or set `CODEO_HOME`.
4. **One `~/.local/bin/codeo` serves one project per machine.** To work on multiple adopted projects on one host, save each project's command under its own filename (for example `~/.local/bin/<codename>`) and omit the shell completion redirects that write the shared `codeo` completion files.

### Install the `codeo` host command

Once the files are on your project's base branch, install the host command (replace `<owner>/<repo>/<base>` with your repository and base branch, or use `kbajpai/codeo/main` for codeo itself):

```bash
mkdir -p ~/.local/bin ~/.local/share/man/man1 ~/.local/share/bash-completion/completions ~/.local/share/zsh/site-functions && \
  curl -fsSL -o ~/.local/bin/codeo https://raw.githubusercontent.com/<owner>/<repo>/<base>/.devcontainer/codeo && \
  chmod +x ~/.local/bin/codeo && \
  curl -fsSL -o ~/.local/share/man/man1/codeo.1 https://raw.githubusercontent.com/<owner>/<repo>/<base>/.devcontainer/codeo.1; \
  ~/.local/bin/codeo completion bash > ~/.local/share/bash-completion/completions/codeo && \
  ~/.local/bin/codeo completion zsh > ~/.local/share/zsh/site-functions/_codeo
```

Add `~/.local/bin` to your `PATH` (in `~/.zshrc`, `~/.bashrc`, or `~/.bash_profile`), open a new terminal, and verify with `codeo --version` and `man codeo`. If `man` cannot find the page, add `export MANPATH="$HOME/.local/share/man:$(manpath 2>/dev/null)"` to your shell profile. Later, run `codeo update` to refresh the command, scripts, man page, and completions (or `codeo update --check` to preview changes); downloads are verified against `SHA256SUMS` when published.

### Common host commands

```bash
codeo home              # Build and start the home container (<codename>-<owner>-home)
codeo shell home        # Open a shell in the home container
codeo go <N>            # From a <codename>-home host clone: run init and open issue #N's container
codeo issue <N>         # Start issue #N's container after /codeo:init
codeo shell <N>         # Open a shell in issue #N's container
codeo list              # List your active containers and sandboxes
codeo done <N>          # From a <codename>-home host clone: prove issue #N finished and remove container
codeo rm <N>            # Remove issue #N's container
```

To use an `sbx` sandbox instead of a Docker container for issues, pass `--sandbox` (e.g., `codeo issue <N> --sandbox`, `codeo shell <N> --sandbox`) or make it your default with `codeo default sandbox`.

### Optional: Start issue containers automatically from the home container

With the optional host service, `/codeo:init` run inside the home container starts each issue's container on the host (or across a pool of hosts) automatically instead of printing manual commands:

1. Run `codeo update` on the host so you have the latest scripts (in an adopted project, first refresh managed files with `bash <plugin>/scripts/containers.sh --force` and push to the base branch).
2. Ensure `openssh-client` is in `.devcontainer/Dockerfile`, pull the base branch, and run `codeo home --rebuild`.
3. Ensure `sshd` is running and reachable from containers (turn on **Remote Login** on macOS; on WSL2 run `sshd` and the container engine inside the distribution — WSL1 is not supported, and starting containers from the home container is verified on Linux and, through a pool, on macOS, not on WSL2).
4. Run `codeo serve install` and `codeo serve check` on the host.
5. Verify `gh auth status` works in an `ssh` login shell to the host. If `gh` stores its token in a keyring that `sshd` cannot read, run `gh auth login --insecure-storage` on the host (note that this stores the token in plain text in `gh`'s hosts file).
6. Pull the base branch inside the home container's clone (and if upgrading an existing `.codeo/overlays/init.md` seed file, update it with the host-service section).

To add extra hosts to a pool, install `codeo` and run `codeo update` on each host, then run `codeo serve add <name> <user>@<address>[:<port>]` from the home machine (`codeo serve hosts` lists them; `codeo serve remove <name>` removes one).