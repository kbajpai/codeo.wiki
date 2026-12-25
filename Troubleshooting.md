# Troubleshooting

Common problems and fixes, grouped by where they happen: installing and updating, containers and the host service, active workflows, second reviewer (`agy` / headless `claude`) and wiki, and `/codeo:doctor` checks.

## Installing, updating, and shell setup

| Symptom | Cause | Fix |
|---|---|---|
| `install: bash 4.3 or later is required (found 3.2)` or bash syntax errors from `codeo` | macOS ships bash 3.2 | Run `brew install bash`, put `/opt/homebrew/bin` (Apple silicon) or `/usr/local/bin` (Intel) first on `PATH`, and check `bash --version`. |
| `flock: command not found` | `flock` is not installed | Run `brew install flock` on macOS, or install `util-linux` on Linux. |
| `codeo: command not found` | `~/.local/bin` is not on `PATH` | Add `export PATH="$HOME/.local/bin:$PATH"` to your shell profile and open a new terminal. |
| `install: .../.local/bin/codeo is not codeo's own command` | Another adopted project installed its standalone `codeo` command at `~/.local/bin/codeo` | Run `install.sh --plugin-only` to update only the plugins, or `install.sh --replace-command` if you want codeo's own command there. |
| `install: --scope project is for claude, and this run installs into agy only` | `agy` has no project scope | Omit `--scope project` for `agy`, or pass `--engine claude` to install at project scope for Claude Code. |
| `install: ~/codeo is a git checkout; set CODEO_HOME` (or `codeo` stops with `"is a git checkout"`) | `CODEO_HOME` is unset and the project is cloned at `~/codeo` (or `~/<codename>`) | Move the clone elsewhere, or export `CODEO_HOME` pointing to a non-git directory. |
| `could not fetch SHA256SUMS: HTTP 404` while signed in to `gh` | With a GitHub token, files come from the API where a missing repo permission or a release without `SHA256SUMS` returns 404 | Check token access with `gh auth status` (and check `GH_TOKEN`/`GITHUB_TOKEN`). For a public release older than `v1.1.0` that has no `SHA256SUMS`, run with `CODEO_NO_GH_AUTH=1`. |
| `Cannot add marketplace "codeo": its source doesn't match its extraKnownMarketplaces entry` | Marketplace already exists at another tag | Use `install.sh` (with `--version <tag>` if needed) instead of running `claude plugin marketplace add` by hand. |
| Hand-editing `ref` in `.claude/settings.json` has no effect with `install.sh --scope project` | Installer reads the machine's marketplace pin, not the project file | Run `claude plugin marketplace remove codeo` from `~`, then run `install.sh --scope project` (with `--version <tag>` to keep a specific release) in the project, and restore other projects if needed. |
| `plugins: refusing <repo>@<ref>: <reason>` in a dev container | Container only installs codeo from a repository allowed by `plugin.allow` on `origin`'s default branch, at a `vN.N.N` tag matching `plugin.sha` | Add the repository to `plugin.allow` on the default branch, pin a `vN.N.N` tag, or fix `plugin.sha` in `.codeo/config.json`. |
| `codeo: #<N> was last written by codeo <X>, this is codeo <Y>` | A teammate worked the issue with a newer codeo (`--override` does not lift this) | Update codeo to `<X>` or newer, restart all open Claude Code and `agy` sessions, and move `plugin.ref` forward if needed. (If the error says a stamp is unreadable and not `X.Y.Z`, fix the malformed stamp in `.codeo/active` or the `## Log` line.) |

## Containers, home checkout, and the host service

- **`cannot tell who you are: gh could not answer`:** Run `gh auth login` on the host (not only inside the container). On a macOS host reached over SSH, run `gh auth login --insecure-storage` so `gh` does not depend on the locked login keychain.
- **`error getting credentials` / `keychain cannot be accessed` during `codeo home` or `codeo go` over SSH on macOS:** Unlock the login keychain with `security -v unlock-keychain ~/Library/Keychains/login.keychain-db`, then re-run the command (if `codeo go` already pushed the branch before falling back to local Docker, retry with `codeo issue <N> <branch>`).
- **`codeo go`, `codeo issue`, or `codeo home` printed no build output:** Output is captured by default (showing only progress lines, `TODO`, `warning`, and `plugins:` failure lines). Re-run with `--verbose` or `CODEO_VERBOSE=1` to stream raw output live. On a failed run, codeo prints the captured output (or the last 40 lines plus the temporary log path when over 60 lines).
- **Image build fails or builds the wrong files:** Check `alias` and your environment for a leftover `CODEO_CONTEXT`, then run `unset CODEO_CONTEXT`.
- **`codeo: go: home: no home container and no home checkout` (or `codeo: done:`):** Run `codeo home`, then `codeo shell home` and sign in to `claude` (or `agy`), and try again. If you use a host home clone instead, export `CODEO_HOME_CLONE` pointing at `<codename>-home`. (Note: under `agy`, `codeo go` runs unattended only in the home container, not in a host home checkout.)
- **`home: not synced:` when entering the home checkout:** The automatic fast-forward never blocks your command and never discards changes. Common messages:
  - *uncommitted changes to tracked files* → commit or discard them in the home checkout.
  - *ahead of* or *diverged from `origin/<base>`* → push, move your commits to a branch, or `git pull --rebase`.
  - *local files would be overwritten* → move or remove the conflicting untracked files.
  - *not on `<base>`* → run `git switch <base>`.
  - *origin did not answer within Ns* → check the network or increase `CODEO_HOME_SYNC_TIMEOUT`.
  - *neither `timeout` nor `gtimeout` is installed* → on macOS, run `brew install coreutils`.
  - *this clone has no `.devcontainer/scripts/home-sync.sh`* → run `git pull` once on the base branch in that clone.
  - *`plugins.sh` did not finish* → run `bash .devcontainer/scripts/plugins.sh` (or `CODEO_HOST_MODE=agy bash .devcontainer/scripts/plugins.sh` under `agy`) inside the container and restart your session.
  - To skip home sync for one command, run with `CODEO_HOME_SYNC=off`.
- **Container or volume belongs to someone else, or has no owner label:** `codeo` checks the `codeo.owner` and `codeo.repo` labels (matching your `gh api user` login; `CODEO_OWNER` is ignored). Let the owner run the command, or pass `--override "<words>"` on `codeo rm`, `codeo shell`, or `codeo issue` (which logs the override on the issue; `--force` does not lift ownership checks). A container or volume with **no owner label** (e.g., opened via VS Code or older than owner labels) is refused even with `--force` or `--override`: inspect it and remove it with `docker rm <name>` or `docker volume rm <name>`.
- **`codeo done <N>` prints `is not finished: <proof> failed`:** Finish the named item (`issue` closed, `pull-request` merged and `.codeo/done/<N>` on base, `branch` deleted from `origin`, `dossier` gone from other branches, `lease` released) and run `codeo done <N>` again.
- **`track: could not update tracking comment` (HTTP 403):** Your fine-grained token needs **Issues: Read and write** on the repository (or use a classic token via `gh auth login`). Add the printed table row to the tracking comment by hand.
- **`/codeo:init` printed manual commands instead of starting the container, or `codeo serve check` fails:**
  - Run `codeo serve check` on the host. Fix any missing piece with `codeo serve install` on a controller (or `codeo serve remove <name>` + `codeo serve add` from the controller for a worker).
  - Ensure `sshd` is running (turn on Remote Login on macOS; on WSL2 run `sshd` and Docker Engine inside the Linux distribution — Docker Desktop WSL integration and WSL1 are not supported).
  - Ensure `openssh-client` is in `.devcontainer/Dockerfile` and run `codeo home --rebuild` so the home container has `ssh` and mounts the `<codename>-serve-<owner>` volume. (With a non-default `CODEO_HOME`, `CODEO_SERVE_HOME`, or `XDG_DATA_HOME`, the volume name ends with `-<8 hex>`; re-run `codeo serve install` and `codeo home --rebuild`.)
  - If starts fail with `serve: failed: track: …` or `gh token: not in gh's hosts file`, run `gh auth login --insecure-storage` on the host so `sshd` sessions can read the token.
  - If a host refuses because it is already a **worker** or **controller**, run `codeo serve uninstall` there (and `codeo serve remove <name>` on its controller) before changing its role. Remember that `codeo home`, `codeo go`, `codeo done`, and `codeo serve add|remove|hosts` run only on the controller.
  - If a pool host does not answer (`skipped <name>: did not answer` or `docker did not answer`), start Docker/`sshd` on that host, raise `CODEO_POOL_TIMEOUT`, or remove it with `codeo serve remove <name>`.

## During a workflow

- **Role-guard refusal (`/codeo:<skill> can't run here`):** Home skills (`issue`, `init`, `triage`, `cleanup`, `wiki`) run in a home checkout; workflow skills (`plan`, `implement`, `qc`, `close`) run in the issue's checkout. Nothing you say in the session lifts this refusal.
  - If a host clone named `<codename>-home` reads as `stray`, make sure `jq` is installed.
  - If a dev container shows `role stale:<N>`, the workflow finished (`/codeo:cleanup`), was stashed (`/codeo:init #<N>` in home after removing the old container), abandoned, or lost its lock (re-run `bash .devcontainer/scripts/devcontainer-start.sh`, or `CODEO_HOST_MODE=agy bash .devcontainer/scripts/devcontainer-start.sh` under `agy`).
- **Edit guard refuses file edits or git writes in home (`hooks/home-guard.sh`):** Start an issue instead (`/codeo:issue`, then `codeo issue <N>`). Only edits under `.codeo/` are allowed in home. To turn the guard off intentionally for one session, start Claude Code with `CODEO_HOME_EDITS=allow` in the environment.
- **Missing, mismatched, or foreign workflow lock (`.codeo/active`):**
  - *No lock:* Run `/codeo:init #<N>` first (or switch to the issue's container/checkout).
  - *Branch disagrees with lock:* Run `git switch <branch>` to return to the locked branch (do not hand-edit `.codeo/active`).
  - *Owned by another user or assigned to someone else:* Ask the owner, take over permanently via `/codeo:init #<N>`, or tell the skill in explicit words to pass `--override "<your words>"` for one step. If you are the recorded owner but not an assignee, add yourself as the message suggests.
  - *Unverified login in a hosted web session:* Answer the skill with your explicit words so it runs `--override "<your words>"` (records the override in `init.md` and lets lease verbs pass too).
  - *`lock: TODO` lines:* Follow the recovery instruction printed on the line.
- **Another session is live (`lock.sh verify` exits 3):** Another login, or you on another machine, sent a heartbeat within the last 15 minutes. Stop the other session first, or confirm in explicit words to carry on alongside it (`--confirm-live`).
- **Second `/codeo:init` refused by claim (`codeo-claim/<N>`):** Another `/codeo:init` already claimed the issue. Continue in the winner's branch/checkout, or — if starting over — delete that branch and `codeo-claim/<N>` on `origin` and run `/codeo:init #<N>` again.
- **Card is not Ready (on a board):** Run `/codeo:triage` and mark the issue Ready (or move the card on the board), then re-run `/codeo:init #<N>` or `codeo go <N>`. If the token lacks board access, run `gh auth refresh -s project`.
- **Step was interrupted or waiting on answers:** Check `.codeo/<N>/<step>.md` for any `### Q<n>` with an empty `**Answer:**`, fill in your answer, and run the same `/codeo:<step>` command again. If a push failed, push the local commit before continuing elsewhere.
- **`codeo go` failed at `init` or `verify`:** Read the result text printed below the error. If `claude` (or `agy`) is signed out in the home container, run `codeo shell home`, start it, and sign in. If a question is open or a script stopped, run `/codeo:init #<N>` interactively in `codeo shell home`.
- **Lease refused (`intake.sh lease`):** Another issue holds the exclusive resource or has queued ahead of you (a waiter keeps right of way for `CODEO_LEASE_GRACE_SECONDS`, default 1 hour). Record your wait with `intake.sh lease wait <resource> <N>`, or ask the holder to release. Only on your explicit words (and once the holder's live signal is gone and past `CODEO_LEASE_STALE_SECONDS`, default 24 hours — or immediately for your own issue from another checkout) can `intake.sh lease steal` take over.
- **`archive:` refusal from `/codeo:close`:** The source `.codeo/<N>` is missing or untracked, or `.codeo/done/<N>` already exists. Inspect and settle the named path yourself, then run `/codeo:close` again.
- **Pull request blocked on GitHub by `codeo/gate`:** When the `codeo-gate` ruleset is active, GitHub requires a `success` status on the head commit. If the check reads *Expected*, queue the PR with `codeo gate queue <PR#>` and confirm the gatekeeper is running (fork PRs must be pushed to a branch of the repository). If `pending`, wait for the run or run `codeo gate run <PR#>`. If `failure`, fix what the failure comment reports, push, and queue again. If `error`, inspect the gatekeeper's output and let the PR retry.
- **`prune:` lines from `scripts/prune.sh`:** Switch to a `chore/prune-<date>` branch cut off `origin/main` before running `--apply`. Issues held back with `no scan row` or `undecided triage item` need `/codeo:triage`; issues held back with `no removal record` need `/codeo:cleanup` (or `cleanup.sh record <N>` followed by `intake.sh commit cleanup`).

## Second reviewer (`agy` / headless `claude`) and wiki problems

### `review.sh` failure causes (`agy not run`)

These exit codes apply to `agy` and also to the headless `claude -p` review backend (whose exit-14 diagnostic log is named `codeo-claude-unusable.XXXXXX`):

| Exit | Cause | Fix |
|---|---|---|
| 10 | `not installed` | Install `agy` (included in the dev container image) or `claude`, or set `review.agy.command` / `review.claude.command` in `.codeo/config.json`. |
| 11 | `not signed in` | Run `agy` once in a terminal (the container shell in a container), complete sign-in, and answer *retry*. |
| 12 | `timed out` | Retry, increase `review.agy.timeout` / `review.claude.timeout` (default `600`), or set `repoContext` to `false`. |
| 13 | `agy error` | Read the message; if it is a model error, set `review.agy.model` to a model listed by `agy models`. |
| 14 | `unusable output` | Retry or try another model. Inspect the redacted diagnostic log at the printed `codeo-agy-unusable.XXXXXX` (or `codeo-claude-unusable.XXXXXX`) path in `${TMPDIR:-/tmp}` and delete it when done. |
| 15 | `refused input` | A file was under `.codeo/`, named like a dossier, carried a dossier header, or (for `agy tests`) sat inside a git work tree. Fix the input rather than retrying. |
| 16 | `single-engine mode` | Single-engine isolation is active by default. To permit cross-engine calls (`agy` from Claude Code, or headless `claude` from `agy`), set `"review": {"crossEngine": true}` in `.codeo/config.json` or export `CODEO_CROSS_ENGINE=1` for your session. |

At `/codeo:qc` with `agy` alone, a failed `agy` never skips the review — choose *retry*, *switch to Claude*, or *stop*.

### Boundary, spec tests, and wiki

- **`codeo: agy boundary not set up: <check> — <detail>; running copy-only`:** An opt-in Linux `--boundary a|b` check failed (such as non-Linux host, no passwordless `sudo`, missing tools, a world-writable file in the checkout, or a `TMPDIR` the throwaway user cannot reach). Nothing is left behind and the run continues copy-only. After a `kill -9`, run `scripts/agy-boundary.sh reap` to clean up any leftover throwaway user and state file.
- **`spec tests refused`:** Check the printed reason — usually no suite `paths` glob matches the generated path, the file already exists, or the path is disallowed (`.git`, `.codeo`, `.gitignore`, etc.). Update `suites[].paths` in `.codeo/config.json`, retry, or proceed without spec tests.
- **Wiki has no repository yet:** Enable Wikis in the GitHub repository settings and save a first page in GitHub's Wiki editor, then run `/codeo:wiki`. If the wiki already exists and git asks for credentials, run `gh auth setup-git`.
- **`agy changed <what> outside its scratch copy` (exit 22):** Something in your checkout, `.codeo/`, git config, or linked worktree changed while `agy` ran. Avoid editing or running `git fetch`/commits during `/codeo:wiki`, inspect what changed, and re-run `/codeo:wiki`.
- **Wiki clone push URL refused:** Remove any global `url.*.pushInsteadOf` or push URL rule that redirects `<repo>.wiki` to a different host or repository (`git config --global --get-regexp '^url\.'`), then re-run `/codeo:wiki`.

## Checks from `/codeo:doctor` and CI

In `/codeo:doctor`, `✅` means passed (or informational), `⚠️` means could not be verified (does not fail exit status), and `❌` means failed:

| Check | Common failure | Fix |
|---|---|---|
| `config`, `schema` | Missing file, invalid JSON, `TODO-set-me`, or newer schema | Run `/codeo:setup`, validate with `jq . .codeo/config.json`, replace `TODO-set-me`, or update codeo. |
| `plugin-pin`, `plugin-allow` | Installed plugin differs from `plugin.ref`, repo not in default branch's `plugin.allow`, or `plugin.sha` mismatch | Install the pinned version or move the pin forward (see [[Configuration]]); commit and push `.codeo/config.json` to the default branch and `git fetch origin`. In an `agy` container where another project's pin was installed last, run `CODEO_HOST_MODE=agy bash .devcontainer/scripts/plugins.sh`. |
| `codename`, `config-keys` | Invalid codename, unknown key, or flat dotted key | Use 2–30 lower-case letters/digits/single hyphens starting with a letter; fix spelling or convert dotted keys to nested objects. |
| `gh-auth`, `gh-scopes`, `board` | Not logged in, missing `project` scope, or missing board Status column | Run `gh auth login`, `gh auth refresh -s project`, and verify `board.owner`, `board.gateProject`, and the five Status column names. |
| `priority-labels` | Missing `priority:*` labels when `issue.priority` is `true` | Run the `github.sh label create` commands printed in the detail. |
| `ruleset`, `ruleset-base`, `ruleset-review`, `ruleset-bypass`, `ruleset-branches`, `ruleset-tags` | Base branch missing required checks (`tests`, `qc-verdict` with integration id `15368`), PR/review/CODEOWNERS rules (`/.github/` and `/.codeo/config.json`), `always`/`exempt` bypass, or unprotected issue/tag prefixes | Configure the repository's GitHub rulesets and `.github/CODEOWNERS` (or set committed `gate.mode` to `local` if using the local merge queue). |
| `ruleset-claims` | An active branch ruleset covers `codeo-claim/**` or `codeo-live/**` | Exclude `codeo-claim/**` and `codeo-live/**` from that ruleset (applies under both `github` and `local` gate modes). |
| `actions-policy` / `qc-verdict` `startup_failure` | Public repo lacks a GitHub Actions policy allowing `pull_request_target` for `.github/workflows/qc-verdict.yml` | Run `gh api --method POST repos/<owner>/<name>/actions/policies --input .github/actions-policies/qc-verdict.json` (or enable it in Settings → Actions → Policies). |
| `gate` | Invalid gate setting, missing required Linux tools (`flock`, `setsid --wait`, `git`, `gh`, `jq`; `docker` for `"container"` suites; `tar` for `"macos"` suites), failing host `suites[].preflight` check (such as a pinned `shellcheck` version), or unreachable required Mac (inside a container, host-only probes are skipped with ⚠️) | Fix settings with `codeo gate config`, install the missing tool or preflight requirement, or check SSH access (`ssh -o BatchMode=yes <host> true`). Run `/codeo:doctor` on the host for full checks. |
| `suites`, `tools`, `deps`, `git-identity` | Missing `"host"` suite build/test command, invalid `suites[].runner` or `cacheDirs`, missing container tool, old bash / missing `jq`/`git`, or unset git author | Install missing tools (add container tools to `.devcontainer/Dockerfile` and rebuild); fix suite runner/cacheDirs in `.codeo/config.json`; set `git config --global user.name` and `user.email`. |
| `overlays`, `superpowers` | Unknown or duplicate `## <point>` heading in `.codeo/overlays/`, or superpowers plugin missing | Fix the overlay heading (see [[Configuration]]); install superpowers with `claude plugin install superpowers@superpowers-marketplace` (or `agy plugin install https://github.com/obra/superpowers`). |
| `containers`, `image`, `host-service` | Managed scripts out of date/edited, container image older than `.devcontainer/Dockerfile`, or host service refused/misconfigured | Run `bash <plugin>/scripts/containers.sh --force` (review diffs for edited files first), rebuild with `codeo home --rebuild` or `codeo issue <N> --container --rebuild`, or run `codeo serve check` on the host. |
| `container-config` | Invalid `container.*` setting, missing `container.composeFile`, or privileged option (`dockerSocket`, `devices`, `mounts`) without host opt-in | Fix `container.*` fields in `.codeo/config.json`, commit the Compose file, and opt in on the host via `${XDG_CONFIG_HOME:-~/.config}/codeo/privileged.json` or `--allow-privileged`. |
| `cloud-gcp` | Active GCP credentials without `cloud.gcp.allowedProjects`, or active GCP project unset or outside the allowlist | Set `cloud.gcp.allowedProjects` in `.codeo/config.json` to your allowed dev/sandbox project IDs and switch `gcloud` / `CLOUDSDK_CORE_PROJECT` / `GOOGLE_CLOUD_PROJECT` to an allowed project. |
| `workspace` | Invalid `workspace.runtime` (must be `"container"` or `"worktree"`) or malformed `workspace.capabilities` tags | Fix `workspace.runtime` and ensure `workspace.capabilities` is a list of unique lowercase tags (`a-z`, `0-9`, `_`, `-`, starting with a letter, up to 24 characters). |
| `agy`, `wiki` | Invalid `review.agy.*` setting, Claude model configured for `agy`, or wiki repo not initialized | Fix `review.agy.*` types in `.codeo/config.json` (absent/signed-out `agy` and uninitialized wiki never fail `/codeo:doctor`). |