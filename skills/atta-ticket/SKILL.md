---
name: atta-ticket
description: "Trigger: crear ticket para atta, issue para la fábrica, planear tarea para atta, planear proyecto para atta, atta ticket. Turn a planning conversation into GitHub issues the Atta colony can build, one issue or an ordered plan."
license: MIT
metadata:
  author: esneyder
  version: "2.1"
---

## Activation Contract

Use when the person wants a task, feature or fix written as issues for Atta's factory. The
Exploradora accepts an issue only when "done" is unambiguous; this skill makes it so before the
issue exists. Pick the mode:

- **One ticket**: the work fits one small pull request.
- **Plan**: it needs two or more pull requests, the project is empty, or the person asks for a
  plan. The plan fixes the order the factory builds them in.

## Hard Rules

- Write issues in Spanish (neutral, tú) with `assets/ticket.md`; never skip a section.
- Describe the problem and the expected behaviour, never the implementation (no files, functions
  or steps to follow unless the person demands them as a constraint).
- 2 to 4 acceptance criteria. Each one is a standalone, checkable sentence with a concrete input
  and its expected result; exact texts go in «…». The Guía copies them verbatim.
- One small pull request per issue: at most 5-6 files, shippable on its own (tests pass after it
  merges alone).
- Dependencies go in `## Dependencias` as `- Depende de #n` (several: `- Depende de #3, #5`), or
  `- Ninguna`. Atta reads that line: `atta queue` and `atta start` never start an issue before its
  blockers merge. Write a dependency only when the issue really needs the other merged first.
- There is no priority field: the order is the dependencies, then the issue number. So create
  issues in plan order, blockers first; a `Depende de #n` must point to an issue that exists.
- Never create, label or edit an issue without showing the final draft (or the whole plan) and
  getting an explicit yes. Never add the queue label (`atta`) or move a board card to «Ready»
  unless the person says so in this conversation: that gesture authorizes the factory to spend.
- Resolve product decisions before the issue exists and write them in `## Decisiones tomadas`:
  new dependencies (package and minimum version, or none), what happens to existing data (a file,
  record or field that already exists is overwritten, kept, or fails with «…»), and external tools
  with their version and how they are installed or invoked. An open one is a question for the
  person, never something the factory should decide: each one left open escalates the job to a
  human.
- Notes and context name concrete paths of this repository (`src/app.py`, `docs/formato.md`).
  Never point to another repository or to "the module" without its path: the Exploradora reads only
  this repo and rejects or asks when a reference does not resolve.
- No secrets, credentials or personal data in issues.

## Decision Gates

| Situation | Action |
|---|---|
| Outcome or "done" unclear | Ask at most 3 short questions, then wait |
| A product choice is open | Ask; never pick for the person |
| `gh` fails with 403/404 | Report the active account (`gh auth status`) and stop |
| A similar open issue exists | Show it and ask: update it, or create a new one |
| A plan step has no clear "done" | Leave it out of the plan and name it as an open question |
| The dependency graph has a cycle | Re-slice until it has none; never create a cycle |
| A decision in `## Decisiones tomadas` is still open | Ask the person; do not create the issue until it is decided or explicitly out of scope |

## Execution Steps

### One ticket

1. Confirm the target repo: `gh repo view --json nameWithOwner`.
2. Clarify the outcome, the criteria and what stays out. Read only the code needed to make the
   criteria concrete and true to the current behaviour.
3. Look for duplicates: `gh issue list --state open --search "<keywords>"`.
4. Fill `assets/ticket.md`; propose a short imperative title. If an open issue must merge first,
   write `Depende de #n`.
5. Show title and body; wait for an explicit yes or edits.
6. Create it: `gh issue create --title "<title>" --body-file <tmp file>`, the file in the OS temp dir.
7. Ask whether to queue it now. Only on yes: `gh issue edit <n> --add-label atta` (or the
   project's `labels.queue` from `atta/config.json`).

### Plan

1. Confirm the target repo and read its state: `git ls-files | head -50`, the README, and
   `gh issue list --state open`. The project is **empty** when it has no source code yet (only
   README, license, config or Atta's own files).
2. Clarify the goal, what is out, and the product choices (at most 3 questions per round).
3. Write the plan with `assets/plan.md`:
   - An empty project starts with a **base** PR: project skeleton, one passing test and the
     command that runs the tests (Atta's `atta/checks.json` needs it). Every other PR depends on
     it.
   - Then the PRs in build order, foundations first (data format, core module, CLI), features
     after, polish and docs last. Each PR: title, one line of outcome, the PRs it depends on.
   - Group them in waves: wave 1 is what can start at once; a PR goes in the first wave after all
     its blockers. Prefer short chains: two PRs that do not need each other go in the same wave.
   - Mark a PR that changes a database schema or a published contract: it should not run beside
     another PR that touches the same thing.
4. Show the plan (waves and dependencies, not full issues yet); wait for an explicit yes or edits.
5. Write every issue with `assets/ticket.md` and show the drafts together, in plan order, with
   placeholders `Depende de <PR k>` for dependencies; wait for an explicit yes.
6. Create them one by one in plan order, blockers first. After each `gh issue create`, note its
   number and replace the placeholders of the following drafts with `Depende de #<n>` before
   creating them. Check duplicates first as in "One ticket".
7. Ask whether to queue them. On yes, label all of them at once with the queue label: Atta holds
   each one until its blockers merge (`atta queue` shows «espera a #n»). Suggest
   `atta queue --plan` to see the waves before running `atta work`.

## Output Contract

One ticket: the issue URL, whether it was queued, and any follow-up issues proposed. Plan: the
waves with each issue number and title, the dependencies, which were queued, and the open
questions left out of the plan.
