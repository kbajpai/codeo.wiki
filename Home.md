# Welcome to codeo

**Take a GitHub issue to a merged pull request in six steps, with a written record of each one.**

codeo is an agent-workflow plugin for Claude Code and `agy` (the Antigravity CLI), built for engineers who work from GitHub issues. It guides a piece of work from a raw idea to a merged pull request through six structured steps — `issue`, `init`, `plan`, `implement`, `qc`, and `close` — and stores a written record (called a **dossier**) for each step under `.codeo/<N>/` in the repository. Each step reads what came before it, records what was decided, and tells you the exact command to run next.

> codeo is unrelated to SYSGO's CODEO IDE and to GoCodeo.

## Who codeo is for

codeo is designed for individual engineers and teams working out of GitHub repositories with Claude Code or `agy`:

- **One issue at a time per checkout, many in parallel across a team.** Each issue has one owner (verified at every step), and an atomic claim branch (`codeo-claim/<N>`) on `origin` stops two people from starting the same issue twice.
- **Resumable by design.** Because every step saves its questions, decisions, and outcomes in `.codeo/<N>/` and pushes to GitHub, an interrupted session can be resumed by running the same command again.
- **Built-in coordination.** Workflows check their planned footprint against other issues in flight, use leases to protect exclusive resources and shared environments, and optionally keep GitHub Projects board cards in sync.

## How the six steps work

```mermaid
flowchart LR
  I["/codeo:issue<br/>issue.md"] --> N["/codeo:init<br/>init.md"]
  N --> P["/codeo:plan<br/>plan.md"]
  P --> M["/codeo:implement<br/>implement.md"]
  M --> Q["/codeo:qc<br/>qc.md"]
  Q -->|clear| C["/codeo:close<br/>close.md"]
  Q -->|findings| M
  Q -->|plan is wrong| P
  C -->|review feedback or conflict| M
  C -->|merged| D(["archived in .codeo/done/N"])
```

1. **`/codeo:issue`** turns a rough idea or bug report into a structured GitHub issue through a question-and-answer pass.
2. **`/codeo:init`** claims a Ready issue on `origin`, cuts and pushes the branch, writes `init.md`, and locks the checkout to that issue.
3. **`/codeo:plan`** explores the codebase, asks clarifying questions, checks for overlap with other work in flight, and writes an approved plan under `docs/plans/`.
4. **`/codeo:implement`** executes the approved plan task by task through the superpowers execution skills, deploys to a shared environment when needed, and verifies the build.
5. **`/codeo:qc`** checks the build, test suites, acceptance criteria, documentation, project invariants, and an independent code review — reporting findings without fixing them itself.
6. **`/codeo:close`** archives the dossier to `.codeo/done/<N>/`, opens the pull request, waits for you to merge it (sending back review feedback, conflicts, or a moved base), verifies the merge, cleans up, and releases the lock.

Every step ends with a three-part closing block (**Done**, **Next goal**, **Steps**) naming the exact command to run next.

## Optional features

- **Dev containers, sandboxes, and worktrees:** Use a single `~/.local/bin/codeo` host command across one or more registered projects (`codeo project add`) to run a long-lived home container for project-wide steps and one isolated dev container (with optional resource caps, caches, Compose sidecars, and host-opted-in privileged mounts), `sbx` sandbox, or git worktree (`workspace.runtime`) per issue, running on either Claude Code or `agy` (`codeo engine`). With the optional host service (or a capability-tagged pool of hosts), `/codeo:init` inside the home container can start issue workspaces automatically. See [[Codeo-command]] and [[Configuration]].
- **Second reviewer and extra roles with `agy` (or headless `claude`):** Every skill runs natively on either Claude Code or `agy`. By default, single-engine isolation is active; when you opt in (`review.crossEngine: true` in `.codeo/config.json` or `CODEO_CROSS_ENGINE=1`), you can ask for `agy` alongside or instead of Claude at `/codeo:qc`, or for advisory reviews at `/codeo:plan`, `/codeo:issue`, and `/codeo:triage` (and headless `claude -p` is also available as a read-only review backend). You can also ask for a context map (`agy map` at `/codeo:init`), blind spec tests (`agy tests` at `/codeo:implement`), or generated wiki pages (`/codeo:wiki`). See [[Skills]] and [[Configuration]].
- **Local merge queue (`codeo gate`):** Validate and squash-merge queued pull requests one at a time on your own Linux machine — running `host`, `container`, and optional `macos` suites — instead of relying on GitHub Actions minutes. See [[Codeo-command]] and [[Configuration]].
- **Workflow clock:** Tracks time across five buckets (Model, Tools, Network, Engineer, Idle) and token counts per step, printing and posting a workflow summary when `/codeo:close` finishes.

## What you need

- **bash 4.3 or later**, `git`, `jq`, `gh` (GitHub CLI), and `claude` (Claude Code) or `agy` (the Antigravity CLI) — one of the two is enough — plus a GitHub repository.
- For the `codeo` host command and containers: `flock`, `curl`, `cmp`, `sha256sum` or `shasum`, and Docker with BuildKit (Docker 23 or later) — or `sbx` for per-issue sandboxes.
- On Windows, run everything inside WSL2 as Linux.

## Where to start

- **[[Getting-started]]** — install codeo, set up a project (plain or with containers), and walk through your first workflow.
- **[[Skills]]** — what every `/codeo:*` slash command does and when to use it.
- **[[Codeo-command]]** — the `codeo` host CLI, multi-project registration, environment variables, `$CODEO_HOME` vs home checkout, and how it splits work with the skills.
- **[[Configuration]]** — every setting in `.codeo/config.json`, per-user gate and privileged overrides, and project overlays.
- **[[Troubleshooting]]** — fixes for common workflow errors, `/codeo:doctor` checks, and install issues.