---
name: code-flow
description: Disciplined seven-phase workflow for any coding change - plan, gather information, verify information, build, test, commit, push - with a gate between each phase. Use this skill whenever the user asks to implement a feature, fix a bug, refactor, add a field, change behaviour, or otherwise modify code in a repository, even if they don't mention planning or testing, and whenever they say things like "do it properly", "full flow", "plan then build", or "/code-flow". Not for pure questions about code, one-line explanations, or reviews that change nothing.
---

# Code flow

A coding change goes through seven phases, in this order:

1. **Plan** – decide what "done" means and how to get there
2. **Gather** – collect the facts the plan depends on
3. **Verify** – prove those facts are true in *this* repo, right now
4. **Build** – make the change
5. **Test** – show that it works and that nothing else broke
6. **Commit** – record exactly the intended change
7. **Push** – publish the branch

The order matters because each phase protects the next. Most bad changes come from building on an assumption nobody checked (skipped Verify), or from committing something nobody looked at (skipped Test or diff review). Each phase ends with a short **gate**: a check that must pass before moving on. If a gate fails, go back to the phase that produced the problem instead of pushing forward.

Track the phases in the session's task list (one item per phase, or per sub-step for big changes) so the user can follow along.

## Before you start: project rules

Read the project's own instructions first: `AGENTS.md`, `CLAUDE.md`, `README.md`, `CONTRIBUTING.md`, and any handover/state notes the project mentions. They override the generic advice below – language to answer in, branch naming, line endings, syntax-check commands, files that must never be committed, deploy rules. Note them; you will need them in Build, Test, Commit and Push.

## Characters: English or Nordic only

Everything you write – replies, plans, code, comments, commit messages, file contents – uses only English letters (plain ASCII) and the Nordic letters æ ø å ä ö (and capitals Æ Ø Å Ä Ö). Never mix in characters from other scripts (for example Chinese, Japanese, Cyrillic) or stray symbols, even for a single word. If you notice one in your own output, rewrite it. Existing text in the repository that already uses other characters may stay as it is; don't add more.

## Progress log: don't rely on memory

Long sessions get compacted, and details of earlier work are lost. Keep a progress log in the repository root, `.agent-progress.md`, so the work survives that:

- At the start, read it if it exists, and check that the project ignores it (add `.agent-progress.md` to `.git/info/exclude` if it isn't ignored; never commit it).
- After each phase and each important finding, append a few lines: date, phase, what was done (files, commands, results), decisions and why, and what's next. Keep it short and factual.
- When you seem to have lost track (after a summary, or when unsure what was already done), read the log before doing anything else, and trust it over your own recollection.
- When the task is finished, write a final entry with the outcome and remove entries that no longer matter.

## 1. Plan

Restate the task in one or two sentences, then write down:

- **Goal and acceptance criteria** – what observable behaviour proves it's done.
- **Scope** – what's in, and explicitly what's out.
- **Likely touch points** – files, modules, schemas, docs, tests you expect to change. Mark these as *guesses* until Verify.
- **Open questions and assumptions** – everything the plan relies on that you haven't seen with your own eyes.
- **Risks** – migrations, data writes, public APIs, security, anything hard to undo.

Keep it proportional: a typo fix needs two lines, a new feature needs a real list.

**Gate:** the goal is unambiguous. If a decision is genuinely the user's to make (product behaviour, trade-offs, scope), ask now – one focused question – rather than guessing and building the wrong thing. If a sensible default exists, take it and say so.

## 2. Gather information

Collect what the plan needs. Look, don't assume:

- Read the code around each touch point: callers, callees, data models, config, existing tests.
- Find existing patterns and helpers to reuse; match the project's style rather than inventing a new one.
- Check the repo state: current branch, uncommitted changes, recent commits, what the default branch is.
- For external libraries/APIs, read the installed version's docs or source, not memory.
- Note how the project is tested and checked (test commands, linters, syntax checks from README).

Write findings as short facts with sources, e.g. `report.php:120 renders fields from $fieldList`.

**Gate:** every open question from the plan is either answered with a source, or listed as still unknown.

## 3. Verify information

Gathered information is often stale or second-hand (an old note, a doc comment, a memory, a guess from a filename). Before building on it, prove the facts that matter:

- **Run it, don't read it** where cheap: execute the existing tests, run the code path, query the schema, `grep` for every usage of the thing you'll change.
- **Cross-check sources**: does the README match the code? Does the schema file match the migration? Does the note match `git log`?
- **Confirm the baseline**: the tests/checks pass (or which already fail) *before* you change anything, so later failures can be attributed correctly.
- **Re-check the plan**: if a fact turned out false, update the plan and touch-point list now.

Distinguish clearly between *verified* (seen/run it), *inferred*, and *unknown*. Don't present inferences as facts.

**Gate:** every fact the build depends on is verified, and the baseline state is known. If something critical can't be verified, tell the user what and why before building.

## 4. Build

- Create a working branch first if the project wants one per change (most do; never build directly on the default branch unless told to). Use the project's naming convention.
- Make the smallest change that meets the acceptance criteria. Resist unrelated refactors – note them as follow-ups instead.
- Follow the project's rules gathered earlier (line endings, encoding, no dependency managers, where config lives, etc.).
- Update everything the change implies: schema + migrations, docs/README when workflow changes, every place a new field must appear, tests for new behaviour.
- Never put secrets, passwords, personal data or local config into tracked files, logs, or command-line arguments.

**Gate:** the change is complete per the plan's touch points, and you can explain each modified file in one line.

## 5. Test

Show it works; don't just believe it.

- Run the project's checks (syntax/lint/type checks, unit tests) – the same ones as the baseline in Verify.
- Exercise the actual behaviour against the acceptance criteria: run the CLI, hit the endpoint, load the page, or write a focused test.
- Check edge cases the plan named, and at least one "it still works" path for adjacent features.
- Be careful with tests that write to real data or shared environments; follow the project's rules (separate test accounts, test databases) and ask if unclear.

Report results honestly: what passed, what failed (with output), what couldn't be tested and why.

**Gate:** all checks pass, or every failure is explained and pre-existing per the baseline. If something new fails, return to Build. Don't commit red.

## 6. Commit

- Review the full diff (`git diff`, then `git diff --staged`) line by line. Look for debug leftovers, stray files, secrets, line-ending churn, accidental formatting of untouched code.
- Stage files explicitly by name rather than `git add -A`, so nothing unexpected sneaks in. Confirm ignored/never-commit files (config, storage, state notes, `.env`) are not staged.
- Write a message that says *what* and *why*: a concise subject line, then a body if the reasoning isn't obvious. Follow the project's message convention and any required attribution lines.
- Don't skip hooks or signing. If a hook fails, fix the cause and make a new commit.

**Gate:** `git status` shows only what you intended; the commit contains exactly the planned change.

## 7. Push

Pushing publishes work, so it's outward-facing:

- Push only when the user has asked for it or the project's agreed workflow says so for this change. Otherwise stop after Commit and ask, in one line, whether to push.
- Push the working branch (`git push -u origin <branch>`). Never force-push a shared branch unless explicitly told to.
- If the project merges to the default branch, opens a PR, or deploys after push, follow its documented process – and treat deploy and migrations as separate, explicitly agreed steps.
- After pushing, confirm the remote has the commit (`git log origin/<branch> -1`) and report the branch name / PR link.

**Gate:** remote is up to date and the user knows where the change lives.

## Final report

End with a short summary:

- What changed and why (a few bullets, linking key files).
- Test results – what was verified and how; anything not covered.
- Commit hash(es) and pushed branch/PR.
- Follow-ups or open risks, if any. Update the project's state/handover notes if it keeps them.

## Scaling the flow

The phases never disappear, but their size does. For a one-line fix, Plan/Gather/Verify may be three sentences and a single `grep`. For a cross-cutting feature, each phase may be substantial and the plan should be shown to the user before Build. When the user explicitly wants to stop at a phase (e.g. "just plan" or "don't push"), stop there and say what remains.
