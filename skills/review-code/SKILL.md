---
name: review-code
description: Review code changes with the layered process from "How the Claude Code team does code review". It runs the project's build and test checks, runs parallel bug hunters, has verifiers vote on their findings, runs a separate security pass, and classifies risk. Use when the user asks to review the code, review their changes, a branch, a commit or a diff, or to check their work for bugs, including a quick or deep review.
---

# Code review

Run these steps in order. Steps 2, 3 and 4 run in parallel: start all of their subagents at once. In Claude Code, send every Agent call in a single message.

## 0. Scope

- **Project rules.** Read `REVIEW.md` (also check `.github/REVIEW.md` and `docs/REVIEW.md`) and whichever of `CLAUDE.md`, `AGENTS.md` and `README.md` exist. The steps below refer to them.
- **Effort.** Pick the level from the user's words:
  - **Quick** if they ask for a quick, fast, light or brief review, or a skim.
  - **Deep** if they ask for a deep, thorough, careful, full or exhaustive review.
  - **Standard** otherwise.

  | | Quick | Standard | Deep |
  |---|---|---|---|
  | Step 1: build and tests | Skipped. Build is NOT VERIFIED | Run | Run |
  | Step 2: bug hunters | 1, with the lens that fits the diff best | One per lens (3 generic lenses by default) | One per lens, plus every generic lens not already covered |
  | Step 5: verifiers | 1, which must confirm | 3, at least 2 must confirm | 5, at least 3 must confirm |

  The security pass and the risk classification run at every level.
- **What to review.** If the user named something (a commit, a range, a branch, some files), review that. Otherwise review the current change:
  1. Find the base branch: the branch `git symbolic-ref --short refs/remotes/origin/HEAD` points to (without `origin/`), falling back to `main`, then `master`.
  2. The change is `<base>...HEAD` plus any uncommitted changes (`git diff HEAD`). List untracked files with `git status --porcelain` and include the new ones that aren't ignored. On the base branch itself, that leaves only the uncommitted changes.
  3. If all of that is empty, stop and tell the user there is nothing to review.
- **Rounds.** Keep the state in `<git-dir>/review-code-state`, where `<git-dir>` is the output of `git rev-parse --git-dir`. Write it with Bash. It holds the branch, the round number, a snapshot of what was reviewed, and the one-line claim of every finding already reported.
  - Start at round 1 if the file is missing, names another branch, or its snapshot no longer exists (`git cat-file -e <snapshot>` fails), or if the user names a different target or asks for a fresh review.
  - Round 1 reviews the whole change.
  - From round 2 on, review only what changed since the snapshot: `git diff <snapshot>`, plus new untracked files. Pass the earlier claims to the bug hunters and don't report any of them again.
  - Follow the "Review rounds" section of `REVIEW.md`. If it has none, after round 3 keep only Important and security findings, and start the report by telling the user to step back and reconsider the approach instead of patching it again.

## 1. Verify

Skip this step at Quick effort.

Find the project's build, lint and test commands, in this order:
1. A section in `CLAUDE.md` or `AGENTS.md` that lists the checks to run before a change is merged (for example "Before opening a PR" or "Checks"), including any command that applies only when certain paths changed.
2. Their "Commands" sections.
3. Standard entry points: `package.json` scripts, `Makefile`, `justfile`, `gradlew`, `Cargo.toml`, `pyproject.toml`, `go.mod`.

Run the commands yourself and show their real output. Never say a check passed without showing its output. If a command fails because the environment is missing something (a toolchain, an SDK, a wrong version), tell the user what's missing, using any setup notes in `CLAUDE.md`. Continue the review anyway, and mark the build as **NOT VERIFIED** in the final report. If you find no commands at all, say so and mark the build NOT VERIFIED.

## 2. Bug hunters (in parallel)

Spawn one `bug-hunter` agent per lens, and give each one the range or diff to review, its lens, and from round 2 on the claims already reported.

- Use the lenses listed in the "Review lenses" section of `REVIEW.md`.
- If there is no such section, pick the 3 generic lenses that fit the diff best from `logic-and-edge-cases`, `concurrency-and-lifecycle`, `state-and-data` and `contracts-and-parity`.
- At Quick effort, spawn only one agent, with the single lens from those that fits the diff best.
- At Deep effort, also spawn one for each of the 4 generic lenses that the lenses above don't already cover.

## 3. Security pass (in parallel with step 2)

Spawn one `security-reviewer` agent with the same range or diff.

## 4. Risk classification (in parallel with step 2)

Spawn one `risk-classifier` agent with the same range or diff.

## 5. Verify the findings

1. Remove duplicate bug-hunter findings, where the same file, line and defect were reported more than once, and any finding already reported in an earlier round. Renumber what's left.
2. If any findings remain, spawn `finding-verifier` agents in parallel: three at Standard effort, one at Quick, five at Deep. Give each of them the range or diff and every finding.
3. Keep a finding only if a majority of the verifiers voted CONFIRMED: 2 of 3, 1 of 1, or 3 of 5. Use the severity most of them gave.
4. Security findings skip this vote. They are always reported.
5. When several kept findings are the same kind of bug, say so in the report, so the user fixes every instance and not only the ones listed.

## 6. Simplify (optional)

Run this step only if the risk tier is Medium or High and the build passed. Suggest that the user run `/simplify`. Don't run it yourself, because it edits files.

## 7. Report

Print the report in this order:

1. The effort level used, then a count line, for example `2 Important, 1 Nit, 0 Pre-existing, 0 Security`. If there is nothing to fix, say exactly `Nothing to fix.`
2. Build status: passed, failed, or NOT VERIFIED, with the commands run.
3. The verified findings ordered Important, then Nit, then Pre-existing. List no more Nits than `REVIEW.md` allows (3 if it sets no limit). Give each finding's `file:line`, the defect, and its scenario.
4. The security findings.
5. The risk tier, what triggered it, the human approvals it needs before merge, whether a person should look at it anyway, and the review effort. If the risk-classifier's `review-effort` is higher than the level you ran, say so and suggest running the review again at that level.

Then update the state file with the new round number, the branch, a new snapshot and the claims you just reported. For the snapshot, use the commit `git stash create` prints, which records the working tree without touching the stash list. If it prints nothing, there are no uncommitted changes, so use `HEAD`.

Every finding needs an answer: fix it, or dismiss it with a short reason, which is how a false positive is cleared. Every Important finding and every security finding must be answered before the change merges. Don't edit code yourself unless the user asks you to.
