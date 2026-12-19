Welcome to the codeo wiki!

**codeo** is an agent-workflow plugin for Claude Code, built for engineers who work from GitHub issues. It carries a piece of work from a GitHub issue to a merged pull request through six structured steps, keeping a written record (a *dossier*) of every step in the repository so both the next step and you can read what was decided.

*(Note: codeo is unrelated to SYSGO's CODEO IDE and to GoCodeo.)*

## Who codeo is for

codeo is designed for engineers and teams using Claude Code who track their work in GitHub issues and want a clear, repeatable workflow:

- **Written decisions at every step.** Each step owns one dossier file under `.codeo/<N>/` (where `<N>` is the issue number). When the work is ready to merge, `/codeo:close` archives the folder to `.codeo/done/<N>/` so the record lands on your base branch with the pull request.
- **Resumable by design.** Every step ends with the same three-part closing block showing what was done, the next goal, and the exact command to run next. The five work steps (`init`, `plan`, `implement`, `qc`, and `close`) record their wall time and tokens on their `## Log` line; by default, `/codeo:close` prints the workflow summary once in chat and posts the workflow total on the issue (configurable with `clock.*` in `.codeo/config.json`, including optional per-step tables and `agy` token rows). If a session stops midway, run the same step again and it picks up from its dossier and GitHub.
- **Safe for parallel work.** Several engineers can work in the same repository at the same time. Each issue has one owner (checked at every step), an atomic claim ref (`codeo-claim/<N>`) prevents two people from starting the same issue, plans check for overlapping file footprints against other workflows in flight, and exclusive resources use a lease queue.
- **Optional isolation, local merge queue, and `agy` support.** Projects can run plain local checkouts or adopt codeo's dev containers and `sbx` sandboxes with the host `codeo` command (on both public and private repositories). On Linux, `codeo gate` provides an optional local merge queue that validates and squash-merges labeled pull requests on your own hardware. On request, `agy` (the Antigravity CLI) can act as an optional second reviewer alongside or instead of Claude, write a context map at `/codeo:init`, stage blind spec tests at `/codeo:implement`, run a cross-cutting pull request review (`pr`), or generate the project's GitHub Wiki.

## How the workflow works

A piece of work moves through six slash commands in order:

```mermaid
flowchart LR
  I["/codeo:issue<br/>issue.md"] --> N["/codeo:init<br/>init.md"]
  N --> P["/codeo:plan<br/>plan.md"]
  P --> M["/codeo:implement<br/>implement.md"]
  M --> Q["/codeo:qc<br/>qc.md"]
  Q -->|clear| C["/codeo:close<br/>close.md"]
  Q -->|findings| M
  Q -->|plan is wrong| P
  C -->|review feedback, conflict, or moved base| M
  C -->|merged| D(["archived in .codeo/done/N"])
```

1. **`/codeo:issue`** turns an idea, bug report, or finding into a well-formed GitHub issue through a short Q&A.
2. **`/codeo:init`** claims the issue on GitHub, cuts and pushes the branch with its dossier, optionally adds a context map from `agy`, and locks the checkout to that issue.
3. **`/codeo:plan`** explores the codebase, asks clarifying questions, checks for overlaps with other work in flight, and writes a reviewed plan or reference doc.
4. **`/codeo:implement`** builds the approved plan task by task, optionally stages blind spec tests from `agy`, commits each task, and confirms the configured suites build.
5. **`/codeo:qc`** runs builds and test suites, checks acceptance criteria, invariants, and docs, runs an independent code review, and routes the work forward or back without editing code itself.
6. **`/codeo:close`** archives the dossier, opens the pull request, routes review feedback, conflicts, or moved-base changes back if needed, verifies your merge on GitHub, prints and posts the workflow total (as configured), cleans up, and releases the lock.

## Requirements at a glance

To install and use codeo on your machine, you need:

- **bash 4.3 or later** (macOS ships bash 3.2, so install a newer bash with Homebrew)
- **`git`**
- **`curl`**, **`cmp`**, and **`sha256sum`** or **`shasum`** (for installing the `codeo` host command)
- **`jq`**, **`gh`** (the GitHub CLI; using a GitHub Projects board also requires the `project` scope), and **`claude`** (Claude Code) — needed on the host for the Claude Code plugins (dev containers install their own)
- A **GitHub repository** to work in

If you also want to run dev containers or sandboxes with the host `codeo` command, you will need Docker with BuildKit (Docker 23 or later) and `flock`, or `sbx` for per-issue sandboxes (`codeo home` still uses a Docker container). To run the optional `codeo gate` local merge queue, you need a Linux machine with `flock`, `setsid` supporting `--wait` (util-linux 2.24+), `git`, `gh`, `jq`, and `shellcheck` (plus `tar` and `ssh` if you also run checks on a Mac).

## Where to start

- **[[Getting-started]]** — Install codeo, set up your project with `/codeo:setup` and `/codeo:doctor`, run your first six-step workflow, and optionally adopt dev containers, sandboxes, or the local merge queue.
- **[[Skills]]** — See what every `/codeo:` skill does, when to use it, and how to use `agy` for reviews, context maps, and blind spec tests.
- **[[Configuration]]** — Learn what settings you can change in `.codeo/config.json`, how per-user gate settings and project overlays work, and which environment variables exist.
- **[[Troubleshooting]]** — Find plain-language fixes for workflow stops, `/codeo:doctor` checks, container issues, `codeo gate` stops, `agy` errors, pruning refusals, and install problems.