Common problems when installing codeo, running a workflow, pruning old dossiers, using containers, `codeo gate`, or `agy`, publishing the wiki, or running `/codeo:doctor`, along with their fixes.

## Installation and plugin pin problems

- **`install: bash 4.3 or later is required (found 3.2)`**
  macOS ships bash 3.2. Run `brew install bash`, put Homebrew's `bin` directory first on `PATH` (`/opt/homebrew/bin` on Apple silicon or `/usr/local/bin` on Intel), and verify `bash --version` prints 4.3 or later.
- **`install: ~/.local/bin/codeo is not codeo's own command …`**
  `install.sh` refuses to replace another project's rendered `codeo` command (or any non-codeo file at that path) and exits 1 without fetching or writing anything. Run `install.sh --plugin-only` to install or update only the Claude Code plugins, or run `install.sh --replace-command` if you want to replace `~/.local/bin/codeo` with codeo's own command.
- **`install: ~/codeo is a git checkout; set CODEO_HOME …`**
  `install.sh` (without `--plugin-only`) keeps its six helper scripts in `${CODEO_HOME:-$HOME/codeo}` and refuses to write into a git checkout. Set `CODEO_HOME` to another directory (or move the checkout) and rerun.
- **`flock: command not found` or `codeo: command not found`**
  Install `flock` (`brew install flock` on macOS; `util-linux` on Linux). For `codeo: command not found`, add `export PATH="$HOME/.local/bin:$PATH"` to your shell profile and open a new terminal.
- **`its source doesn't match its extraKnownMarketplaces entry`**
  Adding the `codeo` marketplace manually at a second tag fails while the first tag is still registered. Run `install.sh` (with `--version <tag>` if you want a specific release) instead; it replaces the marketplace cleanly.
- **Hand-editing `ref` in `.claude/settings.json` does not take effect**
  `install.sh --scope project` reads the machine's marketplace pin, not the project file. Run `claude plugin marketplace remove codeo` from outside any project (`cd ~` first, so project settings files stay clean), then run `install.sh --scope project` inside the project (add `--version <tag>` to keep an older release), and restore any other project or local installs on the machine using the commands printed.
- **`plugins: refusing <repo>@<ref>: <reason>` (in a dev container)**
  The dev container only installs codeo from a repository allowed by `plugin.allow` on `origin`'s default branch, at a `vN.N.N` tag, matching `plugin.sha` when set. Add the repo to `plugin.allow` on the default branch, pin a `vN.N.N` release tag, fix or remove `plugin.sha`, and make sure `.codeo/config.json` exists on the default branch.
- **`error getting credentials` / `keychain cannot be accessed` on macOS over SSH**
  Unlock the login keychain before running `codeo home`, `codeo go`, or `codeo done`:
  ```bash
  security -v unlock-keychain ~/Library/Keychains/login.keychain-db
  ```
- **Container image build fails or builds the wrong files**
  Check `alias` and your environment for a leftover `CODEO_CONTEXT` pointing at an old or deleted clone, and run `unset CODEO_CONTEXT`. If the build stops with a `sha256sum`/`sha512sum` mismatch, a `gh keyring: fingerprints are …` error, or a base image pull error, a pinned download in `.devcontainer/Dockerfile` did not match its pin (for example after a vendor key rotation); check network/upstream status or refresh your project's Dockerfile pins from a newer release template.
- **`install.sh` or `codeo update` fails on `SHA256SUMS` (`could not fetch SHA256SUMS` or hash mismatch)**
  Both `install.sh` and `codeo update` check downloaded host command files against `SHA256SUMS` and leave everything unchanged if the sums cannot be fetched or if a file's hash does not match or is unlisted.
  - **With a token set (`GH_TOKEN`, `GITHUB_TOKEN`, or `gh auth token --hostname github.com`):** Downloads go through the GitHub API, where a token without repository access also returns HTTP 404 — so a 404 for `SHA256SUMS` in a release is refused rather than continuing unverified. Check `gh auth status` and `GH_TOKEN`/`GITHUB_TOKEN` (fine-grained tokens need Contents read access on the repo). To install or update to a release before v1.1.0 (which published no `SHA256SUMS`) while signed in to `gh`, set `CODEO_NO_GH_AUTH=1` for that run so public URLs are used (private repositories will fail when `CODEO_NO_GH_AUTH=1` is set). A token rejected with HTTP 401/403 falls back to the public URL once; on a private repo, fix or unset the token.
  - **Without a token:** HTTP 404 on an older release prints a note and continues unverified; any other error or hash mismatch stops with nothing changed. Check your network connection and retry.

---

## During a workflow

### Role-guard or edit-guard refusal

- **Symptom:** A skill stops with `/codeo:<skill> can't run here:` or names a different checkout, or Claude Code refuses an Edit/Write/git write in a checkout whose role is `home`, `stale:?`, or `stray`.
- **Cause:** Projects with containers install a role guard and the plugin's edit guard. Home skills (`/codeo:issue`, `/codeo:init`, `/codeo:triage`, `/codeo:cleanup`, and `/codeo:wiki` once the project has added its role-guard overlay) belong in a home checkout (`<codename>-home` on the base branch); issue skills (`/codeo:plan`, `/codeo:implement`, `/codeo:qc`, `/codeo:close`) belong in the issue's checkout.
- **Fix:**
  - Run the skill in the checkout named by the message (nothing you say in chat lifts a role-guard refusal).
  - If a `<codename>-home` clone reads as `stray`, make sure `jq` is installed.
  - For `role stale:<N>` in a dev container: if the issue finished, run `/codeo:cleanup` in home; if stashed, remove the old container on the host and run `/codeo:init #<N>` in home; if live but missing its lock, run `bash .devcontainer/scripts/devcontainer-start.sh`.
  - To bypass the edit guard for a single session, start Claude Code with `CODEO_HOME_EDITS=allow` in the environment (or in `.claude/settings.local.json`).

### `home: not synced:` line when entering the home checkout

Entering the home checkout (`codeo home`, `codeo shell home`, `codeo open home`, `codeo go`, `codeo done`, or a home skill) tries to fast-forward its base branch to `origin/<baseBranch>` without ever stopping the command or modifying a dirty/diverged checkout:

- **`uncommitted changes to tracked files`** — Commit or discard the tracked change in the home checkout (untracked files are ignored).
- **`ahead of origin/<base>`** — Push those commits or move them onto a feature branch and reset the base branch to `origin/<base>`.
- **`diverged from origin/<base>`** — Resolve manually (`git pull --rebase` or move local commits to a branch); codeo never merges or discards commits.
- **`not on <base>`** — Switch back with `git switch <base>`.
- **`origin did not answer within <n>s`** or **`could not fetch`** — Check your network/credentials, run `git fetch origin <base>` to see the error, or raise `CODEO_HOME_SYNC_TIMEOUT` (default `10`).
- **`neither timeout nor gtimeout is installed`** — On macOS, run `brew install coreutils` (the home container already has `timeout`).
- **`this clone has no .devcontainer/scripts/home-sync.sh`** — Run `git pull` on the base branch in that clone once; after that, codeo syncs it automatically.
- **`plugins.sh did not finish`** — Run `bash .devcontainer/scripts/plugins.sh` inside the home container and restart any open Claude session.
- To skip syncing for one command, prefix it with `CODEO_HOME_SYNC=off`.

### Workflow lock is missing, mismatched, stuck, or belongs to someone else

- **No lock:** Run `/codeo:init #<N>` (or switch to the issue's checkout if your project separates home and issue checkouts).
- **Branch mismatch:** Switch back to the branch the lock names (`git switch <branch>`), or finish/stash that workflow with `/codeo:close` or `/codeo:close --stash`. Do not edit `.codeo/active` by hand (the one exception is filling in `volume:` when a `lock: TODO` line explicitly asks you to).
- **`lock: TODO …`:** Follow the specific fix printed on the line (for example, reconciling diverged local commits shown by the printed `git log` command, or running `/codeo:init #<N>` when no dossier exists).
- **Ownership refusal (`belongs to <owner>`, `is assigned to <assignees>`, or `locked by <user>`):**
  - If you are the recorded owner but not an assignee, run the printed `github.sh issue assignee-add <N> <login>` command.
  - To take over a workflow permanently, use `/codeo:init #<N>` (its resume path records you as the new owner).
  - To proceed for one step without changing ownership, tell the skill in explicit words that you are taking over; it runs `lock.sh verify --override "<your words>"` and records it in `init.md`. (Network/unreadable-origin errors cannot be overridden; fix the connection first.)
- **Hosted web session (`is not verified`):** Tell the skill in explicit words to proceed so it records an override for that session.
- **Bot account or unknown login:** Sign in with your own personal GitHub account (`gh auth login`).

### Another session is live on the issue

- **Symptom:** A step exits 3 with `codeo: #<N> is live in another session — <user> on <machine> (<host>), <age> ago`.
- **Cause:** Another login, or your own login on another machine, sent a heartbeat on this issue within the last 15 minutes.
- **Fix:** Stop the other session first, or tell the skill in explicit words that you want to continue alongside it so it runs `lock.sh verify --confirm-live "<your words>"`.

### Step interrupted or waiting on an answer

- **Fix:** Run the same command again. If the dossier (`.codeo/<N>/<step>.md`) contains a `### Q<n>` heading with an empty `**Answer:**`, write your answer under it and rerun the step. If a `git push` failed, push your local commits before continuing elsewhere. If `/codeo:init` stopped halfway and reports a leftover local branch, run the `git worktree remove --force` and `git branch -D` commands it prints, then rerun `/codeo:init #<N>`.

### Second `/codeo:init` refused by claim (`codeo-claim/<N>`)

- **After a race (`is already claimed by <claimant> on <branch>`):** Continue working in the winning branch/checkout, and delete the local draft `.codeo/<N>/` left in the losing checkout.
- **Orphaned or unreadable claim (no branch on origin carries `.codeo/<N>/`):** Delete the named branch (if it exists) and `codeo-claim/<N>` on `origin`, then rerun `/codeo:init #<N>`.

### Version skew (`was last written by codeo <X>, this is codeo <Y>`)

- **Cause:** A teammate used a newer version of codeo on this issue, and your older version refuses to risk misreading its dossier or lock. `--override` does not bypass this check.
- **Fix:** Update codeo with `install.sh` to `<X>` or newer, restart every open Claude Code session, and rerun the step. If `<X>` is newer than your project's `plugin.ref`, move `plugin.ref` in `.codeo/config.json` and `ref` in `.claude/settings.json` forward too. (If the error says a stamp cannot be read because it is not `X.Y.Z`, fix the malformed stamp in `.codeo/active` or the dossier's `## Log` line.)

### Board card is not Ready

- **Symptom:** `/codeo:init` stops reporting `none`, `unset`, or an earlier column; or `codeo go` reports the card is not Ready.
- **Fix:** Run `/codeo:triage` and choose *mark Ready*, or move the card to **Ready** on the board manually, then retry. If the token lacks board access, run `gh auth refresh -s project`. If your board uses different column names, set `board.statuses.*` in `.codeo/config.json` (see [[Configuration]]). In a hosted web session (`unavailable`), confirm in explicit words that the card is Ready and move it to **In progress** by hand.

### Lease refused, queued, unreadable, or stale

- **Held by another issue or another issue's turn in the queue:** Record a wait with `intake.sh lease wait <resource> <N>`, or ask the holder to release it. A waiter keeps right of way for `CODEO_LEASE_GRACE_SECONDS` (default 3600s) once the lease frees.
- **Taking over a quiet/stale lease:** Tell the step in explicit words to run `intake.sh lease steal <resource> <N> "<reason>"`. Stealing is refused while the holder's live signal is fresh and (unless you are the lease issue's recorded owner) until the holder has been inactive for `CODEO_LEASE_STALE_SECONDS` (default 86400s).
- **Legacy lease whose `by:` is an email (from codeo 1.0.14 or earlier):** Run `intake.sh lease steal` once both its `since:` timestamp and its branch tip on origin are older than `CODEO_LEASE_STALE_SECONDS`.
- **Unreadable lease record or lease refused as not yours:** Inspect with `intake.sh lease list`; repair or remove an unreadable record on `codeo/intake`, or run lease commands from the locked checkout of the issue's owner.

### An `archive:` refusal from `/codeo:close`

- **Cause:** `.codeo/<N>` is missing or untracked, or `.codeo/done/<N>` already exists. Nothing was moved.
- **Fix:** Inspect and resolve the path named in the `archive:` line yourself, then run `/codeo:close` again.

### Record with no owner or refused `ref` write

- **No recorded owner and no assignee:** Run `/codeo:init #<N>` to record the owner.
- **Draft folder names no owner (`new-<slug>` without `.<login>`):** Rename it with `git mv new-<slug> new-<slug>.<your login>` and retry.
- **Refused live-signal write or legacy 1-/2-segment signal:** Run as the GitHub login that owns the signal (`gh auth status`), or delete leftover legacy signals manually with `git push origin --delete <ref or branch>`.

### `clock: unavailable — clock.sh: clock.<key> must be …`

- **Cause:** A `clock.*` setting in `.codeo/config.json` has an invalid value (or the file is invalid JSON). The error prints in chat even when `clock.chat` is `off`.
- **Fix:** Set `clock.chat` to `"off"`, `"summary"`, or `"step"`, `clock.comment` to `"off"` or `"summary"`, and `clock.stepTokens` to `true` or `false` (JSON boolean), or remove the invalid key (see [[Configuration]]).

### `qc-verdict` check ends in `startup_failure`

- **Symptom:** On a public repository whose `qc-verdict` workflow runs on `pull_request_target`, the run ends with `startup_failure` (with no job and no log, so the check never appears on the pull request). Running `gh api repos/<owner>/<name>/actions/policies` lists no policy.
- **Cause:** GitHub restricts `pull_request_target` on public repositories by default until an Actions policy allows it.
- **Fix:** Create the Actions policy allowing `pull_request_target` for `.github/workflows/qc-verdict.yml`, either in **Settings → Actions → Policies** or with:
  ```bash
  gh api --method POST repos/<owner>/<name>/actions/policies --input .github/actions-policies/qc-verdict.json
  ```
  A pull request cannot pass `qc-verdict` until a run starts.

### Pruning refusals or held-back dossiers (`scripts/prune.sh`)

- **Refusal (`prune:` on stderr, nothing removed):**
  - `prune: on main; switch to a chore branch first` — Switch to a `chore/prune-<date>` branch cut off `origin/main` and rerun `--apply`.
  - `prune: prune.keep must be a whole number` — Set `prune.keep` in `.codeo/config.json` to a non-negative integer such as `25` (see [[Configuration]]).
  - `prune: <path> is not tracked here; nothing removed` — Your checkout is behind `origin/main` or the path was already removed; update the branch from `origin/main` and rerun.
  - `prune: fetch failed; nothing listed`, `prune: origin's fetch refspec does not cover every branch; nothing listed`, or `prune: git grep failed` — Fix the network connection or ensure `remote.origin.fetch` is `+refs/heads/*:refs/remotes/origin/*`, then rerun.
- **Issue held back (`keep` in the list, nothing removed for that issue):**
  - `undecided triage item (run /codeo:triage)` — An item from that dossier is still open in the triage ledger; run `/codeo:triage` and decide it.
  - `no removal record (run /codeo:cleanup, or cleanup.sh record <N> then intake.sh commit cleanup)` — No removal record exists on `origin/codeo/intake`; run `/codeo:cleanup` (which proves the container is gone first), or for a manual removal run `bash scripts/cleanup.sh record <N>` followed by `bash scripts/intake.sh commit cleanup`. Records or ledger rows that are committed locally but not pushed are not read.

---

## Containers, sandboxes, and the host service

- **`cannot tell who you are: gh could not answer`**
  Run `gh auth login` on the host (not inside the container). On a macOS host reached over SSH, run `gh auth login --insecure-storage` so `gh` does not depend on the locked login keychain.
- **`track: could not update tracking comment <id> on #<N>`**
  The `gh` token is a fine-grained token without permission to write issue comments. Grant it **Issues: Read and write** on the repository, or sign in with a classic token (`gh auth login`, using `--insecure-storage` over SSH), then add the rows printed by the message by hand.
- **Container or volume belongs to another owner, another repo, or has no owner label**
  Let the owner run the command, or pass `--override "<words>"` on `codeo rm`, `codeo shell`, or `codeo issue` (the words are logged in the issue's tracking comment; `--override` is not available for `codeo home`, `--sandbox`, or unowned containers). For unowned containers or volumes (created by VS Code or before owner labels existed), inspect with `docker inspect` / `docker volume inspect` and remove manually with `docker rm` / `docker volume rm`.
- **Volume not reused (`belongs to <owner>` or `has no owner record`)**
  Verify nothing in the volume is needed, run the printed `docker volume rm <name>` command, and retry.
- **`codeo go` or `codeo done` stops**
  - **`no home container and no home checkout`:** Run `codeo home`, then `codeo shell home` and `claude` to sign in once, and rerun the command (or set `CODEO_HOME_CLONE` / run inside a `<codename>-home` clone to use a host clone instead).
  - **Headless init or verify failed (`go: init:` / `go: verify:` / `go: home:`):** Ensure `jq` is installed. Read the printed output: if `claude` is signed out inside the home container, run `codeo shell home` then `claude` to sign in (or `codeo home --rebuild` if `claude` is missing); otherwise run `/codeo:init #<N>` interactively in the home container and answer any open questions.
  - **Pool host did not answer (`go: container: … a pool host did not answer`):** `codeo issue` refuses to create a duplicate container locally while a pool host is unreachable. Wait for the host and run `codeo issue <N> <branch>`, or drop it with `codeo serve remove <name>` first.
  - **`done: #<N> is not finished`:** Resolve the failed proof (`issue`, `pull-request`, `branch`, `dossier`, or `lease`) first, then rerun `codeo done <N>`.
- **`/codeo:init` prints manual commands instead of starting the container (host service / pool)**
  1. Run `codeo serve check` on the host, and run `codeo serve install` if anything is missing or `serve.conf`'s login disagrees with `gh` (on a worker, run `codeo serve uninstall` on the worker, then `codeo serve remove <name>` and `codeo serve add` on the controller).
  2. If `codeo serve check` fails on `docker`, `docker buildx`, `docker config` (missing `"auths"` on macOS), or `gh token` (not in `gh`'s hosts file on macOS): start Docker Desktop / the engine, run `codeo serve install` (or `uninstall` + `remove` + `add` on a worker) to refresh `serve.conf` and `docker-config/config.json`, and run `gh auth login --insecure-storage` on macOS.
  3. Make sure `sshd` is running (Remote Login on macOS) and reachable from containers.
  4. Ensure `openssh-client` is in `.devcontainer/Dockerfile` and run `codeo home --rebuild` so the home container has `ssh` and mounts the serve volume.
  5. If starts fail with `serve: failed: track: …`, run `gh auth login --insecure-storage` on the host so `gh` works under `sshd`.
  6. For a pool of hosts: run `codeo update` on each host before `codeo serve add`, ensure `~/.local/bin` is on `PATH` in `~/.profile` or `~/.bash_profile`, and make sure Docker is running on each host (raise `CODEO_POOL_TIMEOUT`, default 20s, if a host is slow).
  7. For `serve: failed: could not reach origin`, run `git ls-remote --heads <repository> <branch>` on the host and fix network or non-interactive git credentials.
  8. If you use a non-default `CODEO_HOME` or `CODEO_SERVE_HOME` and see a missing volume or `cannot read the key on the volume; run codeo serve install first`, re-run `codeo serve install` and `codeo home --rebuild` (non-default homes use `<codename>-serve-<owner>-<8 hex>`), then remove the old `<codename>-serve-<owner>` volume with `docker volume rm` once unused.
- **`this host is a worker …` or `this host is the controller …`**
  A pool has one controller (which runs `codeo serve install`, `codeo home`, `codeo go`, `codeo done`, and `codeo serve add`/`remove`/`hosts`) and separate workers (`codeo issue`, `shell`, `rm`, `list`, and `open` work on workers). Run controller commands on the controller. To change a host's role, remove it first (`codeo serve remove <name>` on the controller or `codeo serve uninstall` on the worker; `codeo serve uninstall` on the controller before enrolling it as a worker).
- **`codeo-sandbox.sh issue` refuses the sandbox**
  Follow the printed message: check the lock if unreadable, run `/codeo:init #<N>` if unlocked, end the sandbox and start the issue named if locked for another issue, or run `codeo-sandbox.sh end <N>` if the clone holds a different repository.

---

## Local merge queue (`codeo gate`) problems

`codeo gate` uses specific exit codes so you can tell a PR failure from a setup or infrastructure issue:

- **Exit 1 (PR failed a check or conflicted):** The queue label is removed and a failure comment is posted on the PR. Fix the failure and re-apply the label (`ready-to-merge` by default).
- **Exit 2 (configuration, prerequisite, or refused PR):** The label is kept and no comment is posted.
  - Merging runs (`run`, `next`, `watch`) require effective mode `local`: run `codeo gate config set mode local` (or set `gate.mode: "local"` in `.codeo/config.json`).
  - `codeo gate` runs on Linux only and needs `flock`, `setsid --wait` (util-linux 2.24+), `git`, `gh`, `jq`, `shellcheck`, and `tar` when `gate.macMode` is not `off`.
  - If `${XDG_CONFIG_HOME:-$HOME/.config}/codeo/gate.json` has invalid JSON or the wrong shape, edit or delete it; if one key has a bad type, run `codeo gate config unset <key>`.
  - Closed PRs, drafts, PRs targeting another base branch, PRs from forks, and PRs by authors without write/maintain/admin permission are refused.
- **Exit 3 (PR head or `origin/main` moved during validation):** Nothing is merged, the label is kept, and a comment notes that the PR will be re-validated on the next cycle.
- **Exit 4 (infrastructure error — blocks PRs behind it in the queue):** The label is kept and the PR is retried every interval. Common causes:
  - `shellcheck` is missing or its version does not match `tools/shellcheck.sh --pin` (install the exact pinned version on the gatekeeper host).
  - A `required` Mac host is unreachable over SSH (check Remote Login, key auth with `ssh -o BatchMode=yes <host> true`, and Homebrew bash 4.3+ / `git` / `jq` on the Mac).
  - A `required` `agy` review did not run, or `review.agy.command` is a relative path with a slash.
  - `gh` or network failed. To unblock PRs queued behind a stuck PR, remove its queue label on GitHub by hand.
- **Exit 75 (lock busy):** Another `codeo gate` run is already running in this clone (treated as success by systemd timers). Linux gates have no local timeout; if a test run hung, stop it by hand and the next run cleans up leftover worktrees.

---

## `agy` (reviews, context map, spec tests) and wiki issues

### When `agy` does not run

| Cause | Exit | What to do |
|---|---|---|
| `not installed` | 10 | Install `agy` (included in the dev container image) or set `review.agy.command` in `.codeo/config.json`, then retry. |
| `not signed in` | 11 | Run `agy` once in a terminal (the container shell in a container), complete sign-in, and answer *retry*. Note that a dev container rebuild signs `agy` out because `~/.gemini` is not on a volume. |
| `timed out` | 12 | Retry, raise `review.agy.timeout` (default 600s), ask for a smaller review, or set `review.agy.repoContext` to `false`. |
| `agy error` | 13 | Read `agy`'s message. For an unknown model, set `review.agy.model` to a model from `agy models`. |
| `unusable output` | 14 | Retry, or try a different `review.agy.model`. (Also returned if a context map is empty or over 30,000 characters, spec tests have no files or exceed 20 files / 100,000 bytes, wiki pages are malformed, or `agy` tried a denied shell command.) Open the redacted diagnostic log printed after `; log: <path>` (in `${TMPDIR:-/tmp}`, mode 600) to inspect stderr and `denied_actions`, and delete the log file when done. |
| `refused input` | 15 | A file is under `.codeo/`, named like a dossier, has a dossier header line, or (for `agy tests`) lies inside a git work tree. Fix the input (retrying will not fix it). |

In `/codeo:qc` with `agy` alone, a round never passes without an independent review (choose *switch to Claude* or *stop*). With `agy & claude`, or in `plan`, `issue`, `triage`, `init` (`agy map`), and `implement` (`agy tests`), you can continue without `agy` (a failure or decline never fails `init` or `implement`).

### Spec tests refused (`codeo: spec tests refused — <path>: <why>`)

- **Cause:** After `agy tests`, `spec-tests.sh` refused to stage or land `agy`'s files because a path is invalid (absolute, starts with `-`, contains `..`, `.git`, `.codeo`, `.gitignore`, `.gitattributes`, or `.gitmodules`, already exists, goes through a symlink, has empty content, or matches no suite's `paths` glob in `.codeo/config.json`), or because the answer had no files, more than 20 files, or more than 100,000 bytes of content. Nothing is changed in the repository.
- **Fix:** For `outside every suite path` or `(none)`, add or update `suites[].paths` in `.codeo/config.json` (see [[Configuration]]). For `file already exists`, move or remove the file or ask for another path. Otherwise retry, write the tests by hand, or choose *go on without the tests*.

### Wiki publishing issues

- **Wiki has no repository / credentials error:** Enable Wikis in the repository's GitHub Settings and save a first page in the Wiki tab, then rerun `/codeo:wiki`. If the wiki already has pages, run `gh auth setup-git` so `git` has HTTPS credentials.
- **`agy changed <what> outside its scratch copy` (exit 22):** Do not edit files in the checkout, commit, stash, fetch new tags, or change git config (including in linked worktrees) while `agy` is generating. If you made no changes yourself, inspect the path named in the error before rerunning `/codeo:wiki`.
- **Refused wiki clone push URL:** A global `url.*.pushInsteadOf` or push URL rewrites the wiki push destination to a different host or repository. Check `git config --global --get-regexp '^url\.'`, remove the conflicting rule, and rerun `/codeo:wiki`.

---

## Checks from `/codeo:doctor`

`/codeo:doctor` runs 21 core checks and up to 8 conditional checks, marking each row ✅ (passed or informational), ⚠️ (could not be verified — nothing is known to be wrong and the exit status stays 0), or ❌ (failed). When the effective gate mode is `local`, all seven `ruleset*` rows report `not checked, gate.mode is local` and are skipped. Every failure includes a detail line; here is what each check verifies and how to fix it:

| Check | What it checks | How to fix a failure |
|---|---|---|
| `config` | `.codeo/config.json` exists, is valid JSON, has required keys, and has no `TODO-set-me` markers | Run `/codeo:setup`, validate JSON with `jq . .codeo/config.json`, or fill in missing / `TODO-set-me` values. |
| `schema` | `schema` version is supported by your installed plugin | Fix an unreadable config, or update the plugin with `install.sh` if the project uses a newer schema. |
| `plugin-pin` | Running plugin version matches `plugin.ref` in `.codeo/config.json` | If your plugin is older, run the printed `install.sh --version` command; if newer, move `plugin.ref` (and `plugin.sha` / `.claude/settings.json` `ref`) forward and commit. |
| `plugin-allow` | `plugin.repo` is in `plugin.allow` on `origin`'s default branch, `plugin.ref` is `vN.N.N`, and `plugin.sha` matches if set | Commit and push `.codeo/config.json` to the default branch, run `git fetch origin`, add the repo to `plugin.allow`, pin a `vN.N.N` tag, or update/remove `plugin.sha`. |
| `codename` | Optional `codename` matches the naming rule | Set a 2–30 character lowercase name (letters, digits, single hyphens, starting with a letter) or remove it. |
| `config-keys` | Every key in `.codeo/config.json` is known and properly nested (no flat dotted keys) | Fix typos (doctor suggests close matches), nest dotted keys, or update codeo if a newer version added the key. |
| `gh-auth` | `gh` is installed and signed in | Install `gh` or run `gh auth login`. |
| `gh-scopes` | Token has the `project` scope when `board` is configured | Run `gh auth refresh -s project`. |
| `board` | Configured project boards are readable and the gate project's Status field has the five required columns | Check `board.owner` / project numbers, token `project` scope, and column names (or customize `board.statuses.*`). |
| `ruleset` | Base branch requires the status checks in `ci.requiredChecks` (`tests` and `qc-verdict` by default), pinned to the right apps (`qc-verdict` must use GitHub Actions integration id `15368`) | Add the required checks and pin their integration IDs in the base branch's ruleset. |
| `ruleset-base` | Base branch enforces `pull_request`, no force-push (`non_fast_forward`), and no `deletion` | Add these rules to an active ruleset targeting your base branch. |
| `ruleset-review` | Base branch requires at least 1 approving review, code-owner review, and a `CODEOWNERS` file owning `/.github/` and `/.codeo/config.json` | Enable approving + code-owner reviews and add `/.github/ @<owner>` and `/.codeo/config.json @<owner>` to `CODEOWNERS` on the base branch. |
| `ruleset-bypass` | No actor bypasses the base branch ruleset with `always` or `exempt` | Change actor bypass mode to `pull_request` or remove the bypass. (Requires admin access to verify.) |
| `ruleset-branches` | Active ruleset blocks deletion and force-push on `chore/**` and each `labelTypes` prefix (`feat/**`, `fix/**`, `docs/**` by default) | Add an active branch ruleset covering those prefixes with deletion and force-push blocked. |
| `ruleset-tags` | Only checked when `plugin.repo` names this repository: an active tag ruleset protects `v*` tags from creation, update, and deletion | Add an active tag ruleset on `v*` restricting creation, update, and deletion. |
| `ruleset-claims` | No active branch ruleset blocks `codeo-claim/**` or `codeo-live/**` with creation, update, deletion, force-push, or required signatures | Narrow your ruleset's `include` patterns or add `codeo-claim/**` and `codeo-live/**` to its `exclude` list. |
| `suites` | Each suite has non-empty `build` and `test` commands whose executable is found on `PATH` | Install the missing tool or fix the command in `.codeo/config.json`. |
| `deps` | `jq`, `git`, and `bash` 4.3+ are installed | Install or upgrade the missing tool with your package manager. |
| `git-identity` | Git `user.name` and `user.email` are configured where commits are made | Run the printed `git config --global user.name "Your Name"` or `git config --global user.email "you@example.com"` command (omit `--global` for this repository only). |
| `overlays` | Every `.codeo/overlays/<skill>.md` uses valid, unique `## <point>` headings for a skill that has extension points | Rename or remove invalid/duplicate headings or overlay files for skills with no extension points (`setup`, `doctor`, `meta`). |
| `superpowers` | The `superpowers` plugin is installed | Run `claude plugin install superpowers@superpowers-marketplace` (or `install.sh`). |

### Conditional checks (shown only where applicable)

- **`priority-labels`** *(when `issue.priority` is `true`)* — Checks that all four `priority:` labels exist; run the creation commands printed if any are missing.
- **`containers`** *(when container/sandbox scripts exist)* — Checks that managed scripts match the plugin's templates and that `plugin.repo` and `plugin.ref` are set. Refresh `older`, `missing`, or `edited` files with `bash <plugin>/scripts/containers.sh --force` (review diffs of edited files first). If a script is `newer`, update `plugin.ref` and your plugin instead of running `--force`.
- **`agy`** *(when `review.agy.command` is found or any `review.agy.*` key is set)* — Fails (❌) only on an invalid `review.agy.*` setting in `.codeo/config.json`. Otherwise reports whether `review.agy.command` is installed, whether `agy` is signed in (✅ for `sign-in yes` or `sign-in no`, ⚠️ for `sign-in not verified`), and warns if `review.agy.model` is a Claude model.
- **`wiki`** *(informational, always `ok`, when `wiki.publish` is `true`)* — Reports whether `<repo>.wiki.git` is reachable, needs a first page saved in GitHub's wiki editor, needs `gh auth setup-git`, or was not verified (⚠️).
- **`tools`** *(inside a dev container when `tools` is set)* — Verifies every listed command name resolves on `PATH`; install missing tools in the Project toolchain section of `.devcontainer/Dockerfile` and rebuild, or remove them from `tools`.
- **`image`** *(inside a non-sandbox dev container)* — Compares the image's Dockerfile hash with the clone's `.devcontainer/Dockerfile`; push Dockerfile changes and run `codeo home --rebuild` or `codeo issue <N> --container --rebuild` on the host if they differ (⚠️ if the image has no record or was built by VS Code).
- **`host-service`** *(inside a non-sandbox dev container when `.devcontainer/scripts/home-launch.sh` and the serve directory exist)* — Pings every configured host service. ✅ when a host answers; ⚠️ (non-failing) when no host answers, none is configured, `ssh` is missing, or ping times out (40s) / cannot be bounded (falling back to manual start); ❌ when a ping is refused or `pool.conf`/`client.conf` is malformed (run `codeo serve check` on the host and repair the config).
- **`gate`** *(when the effective gate mode is `local`, or on an invalid mode / unusable user gate file)* — Verifies Linux prerequisites (`flock`, `setsid --wait` from util-linux 2.24+, `git`, `gh`, `jq`, `shellcheck` matching `tools/shellcheck.sh --pin`, and `tar` when `gate.macMode` is not `off`), warns if `timeout`/`gtimeout` is absent, and probes `gate.macHost` over SSH when `gate.macMode` is not `off` (❌ under `required` if unreachable or unset; ⚠️ under `advisory` if unreachable).