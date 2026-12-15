# review-agents

Four read-only Claude Code subagents for reviewing code changes. They contain nothing project-specific: each one reads the project's own review rules at run time, and falls back to generic defaults when the project doesn't provide them.

| Agent | What it does | Returns |
|---|---|---|
| `bug-hunter` | Hunts correctness bugs in a diff through one assigned **lens**. Run several in parallel with different lenses. | Up to 8 `FINDING` blocks, or `NO FINDINGS` |
| `finding-verifier` | Checks each bug-hunter finding against the code and votes on it. Run several and keep findings that most of them confirm. | One `CONFIRMED` / `REJECTED` block per finding |
| `security-reviewer` | A separate security pass: CI, dependencies, permissions, secrets, input handling, data handling. | `SECURITY` blocks, or `NO SECURITY FINDINGS` |
| `risk-classifier` | Assigns the change a risk tier and the human approvals it needs, based only on the diff. | A fixed five-line summary |

All four use only `Read`, `Grep`, `Glob` and read-only `git` commands. They never build, edit or push.

## Background

These agents are based on [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/) by Addy Osmani, Morgan Westlee Lunt and Qing Wang (claude.dev blog, October 2026). The article describes review as a series of layers, not one final check. This repo covers the review layers that an agent can run on a change, wherever it is: uncommitted work, a branch, or a commit:

| Article | Here |
|---|---|
| Run tests, builds and linters, and review the diff in a fresh context | `/review-code` steps 1–2 |
| Several agents hunt for bugs in parallel, and a separate group of verifiers votes on each finding | `bug-hunter` and `finding-verifier`. Splitting the hunters by **lens** is this repo's addition |
| A separate security pass | `security-reviewer` |
| A classifier sets the risk tier from the change itself, not from who wrote it | `risk-classifier` |
| `REVIEW.md`, written by code owners: what failure looks like, a cap on nits, paths to skip | [`templates/REVIEW.md`](templates/REVIEW.md) |
| Important / Nit / Pre-existing severities | The default rules in `REVIEW.md` |
| Three review rounds, then step back; diff-only re-review; no repeated findings; flag the class of bug | `/review-code` rounds and step 5 |
| Every finding is answered: fixed, or dismissed with a reason | `/review-code` report |

The rest of the article's process isn't covered here: posting findings as PR comments, required CI, merge queues, feature flags, staged releases, nightly review of existing code and on-call. Projects need their own setup for those. The default risk tiers are also more lenient than the article's: High needs one code-owner approval, not two. To change that, set the tiers in `REVIEW.md`.

The `/review-code` skill (`skills/review-code/SKILL.md`) runs them as a pipeline. Claude also uses it when you ask it to review the code, your changes, a branch or a commit:

1. Works out what to review: what you named, or else the current branch against its base plus uncommitted changes. It tracks review rounds in `review-code-state` in the git directory.
2. Runs the project's build, lint and test commands, found in `CLAUDE.md` / `AGENTS.md` or standard entry points (`package.json`, `Makefile`, `gradlew`, …), and shows their real output.
3. In parallel: one `bug-hunter` per lens, one `security-reviewer` and one `risk-classifier`.
4. Removes duplicate findings, then has three `finding-verifier`s vote. A finding is kept when at least 2 of 3 confirm it. Security findings skip the vote. A quick or deep review changes these numbers (see [Review effort](#review-effort)).
5. Prints a report with a count line, build status, findings, security findings and the risk tier.

The skill never edits code unless asked.

### Starting a review

Type `/review-code`, or ask in plain words. Claude picks the skill from what you ask for:

| You say | It reviews |
|---|---|
| "Review the code" / "Review my changes" | The current branch against its base, plus uncommitted and new files |
| "Check my work for bugs" | Same as above |
| "Review my uncommitted changes" | Only what isn't committed yet |
| "Review the last commit" / "Review commit `a1b2c3d`" | That commit |
| "Review this branch against `develop`" | `develop...HEAD`, instead of the default base |
| "Review `src/auth/` and `src/session.ts`" | The changes to those paths |
| "Review it again" / "I fixed those, take another look" | Only what changed since the last review (the next round) |
| "Do a fresh review" | The whole change again, starting over at round 1 |
| "Do a quick review" / "Give my changes a quick look" | The current change, at Quick effort |
| "Do a deep review of this branch" / "Review this thoroughly" | The current branch, at Deep effort |

You can add the same details after the command, for example `/review-code the last commit` or `/review-code deep`. Claude Code also has its own `/code-review` command. If a plain request starts that instead, type `/review-code`.

### Review effort

The article's reviewer runs at Quick, Standard or Deep, where Deep is for code in which a missed bug costs more than the review time. Here you pick the level by how you ask. Words like quick, fast, light or skim give Quick. Deep, thorough, careful or full give Deep. Anything else gives Standard.

| | Quick | Standard | Deep |
|---|---|---|---|
| Build, lint and tests | Skipped, reported as NOT VERIFIED | Run | Run |
| Bug hunters | 1, with the lens that fits best | One per lens (3 generic lenses by default) | One per lens, plus every generic lens not already covered |
| Verifiers | 1, which must confirm | 3, 2 must confirm | 5, 3 must confirm |
| Security pass and risk tier | Run | Run | Run |

The report names the level it ran at. If the risk tier calls for more (the `risk-classifier` reports Deep for High-risk changes), the report says so and suggests running the review again at that level.

## Install

```sh
/path/to/review-agents/install.sh /path/to/project
```

This copies the agents into `<project>/.claude/agents/` and the skill into `<project>/.claude/skills/review-code/`. Commit them with the project so CI and other contributors get them too. Run the same command again to update the copies after changing this repo.

The skill used to be called `pre-pr`. If a project still has `.claude/skills/pre-pr/` (or `.github/skills/pre-pr/`), the installer points it out. Delete it by hand.

| Option | Effect |
|---|---|
| `--link` | Symlink to this repo instead of copying, so edits here take effect immediately. Local use only: the links point to absolute paths on your machine, so CI and other contributors see broken links. |
| `--copilot` | Install for GitHub Copilot instead. See [GitHub Copilot](#github-copilot) below. Can't be combined with `--link`. |
| `--force` | Replace installed files that differ from this repo's versions. Without it the script skips them, lists them, and exits 1, so local edits are never lost silently. |
| `--review-template` | Also copy `templates/REVIEW.md` into the project, unless it already has a `REVIEW.md`, `.github/REVIEW.md` or `docs/REVIEW.md`. |

Switching between copies and links needs no `--force` as long as the content matches.

To install for your user instead, so every project gets them, symlink them into `~/.claude/`:

```sh
mkdir -p ~/.claude/agents ~/.claude/skills
ln -s "$PWD"/agents/*.md ~/.claude/agents/
ln -s "$PWD"/skills/review-code ~/.claude/skills/review-code
```

Agents and skills in a project's `.claude/` take precedence over user-level ones with the same name.

### GitHub Copilot

```sh
/path/to/review-agents/install.sh --copilot /path/to/project
```

This writes the agents to `<project>/.github/agents/<name>.agent.md` and the skill to `<project>/.github/skills/review-code/`. Copilot's agent mode in VS Code, Copilot CLI and the Copilot cloud agent read agents and skills from there. The agent instructions are unchanged. Only the frontmatter is rewritten:

- `tools: Read, Grep, Glob, Bash` becomes `tools: read, search, execute`, Copilot's names for the same tools.
- `model: inherit` is removed. Copilot reads `model` as a model name, and an agent without one uses the session's default model.

Don't install both layouts in one project. VS Code also reads `.claude/agents/`, so you'd see every agent twice.

Limitations compared with Claude Code:

- **Parallel subagents.** `/review-code` starts the bug hunters, the security pass and the risk classifier at the same time, and then three verifiers. Copilot can run custom agents as subagents, but whether it runs them in parallel depends on the product. In VS Code, enable the subagent tool (`agent/runSubagent`) for the session. If the agents run one after another, the review is slower but the vote works the same way.
- **Read-only is enforced by the prompts only.** `execute` gives an agent the shell, and the prompts limit it to read-only `git` commands. Claude Code works the same way.
- **Copilot code review on GitHub.com** doesn't run custom agents. Run `/review-code` locally before you open the PR.

## Using the agents directly

Each agent expects its prompt to name a **git range** (for example `main...HEAD`) or include the diff. `bug-hunter` also needs a **lens**, and `finding-verifier` needs the numbered findings. To build your own pipeline, for example in a CI review workflow, follow the same steps as `/review-code` above.

## Supporting files the project provides

None of these files is required: without them the agents still run with generic defaults. The more of them a project provides, the more the review reflects that project instead of generic advice.

### `REVIEW.md` (the main one)

All four agents look for it at `REVIEW.md`, `.github/REVIEW.md` or `docs/REVIEW.md`, in that order. It is the rulebook for everyone who reviews the project, human or agent. A starting point is in [`templates/REVIEW.md`](templates/REVIEW.md). The agents look for these sections by name:

| Section | Used by | What to put in it | Default if missing |
|---|---|---|---|
| **What failure looks like** | bug-hunter, finding-verifier | The project's worst failure modes, numbered, each naming the invariant, the code it lives in, and what breaking it looks like. Findings that hit one of these are Important. | Generic correctness: wrong behavior, crashes, data loss |
| **Rules for findings** | bug-hunter, finding-verifier | Severity levels and what each means, caps (for example "at most 3 Nits"), and **styles that are deliberate** and must not be flagged. | Important / Nit / Pre-existing |
| **Review lenses** | bug-hunter | One bullet per lens: its name in backticks, then the files and concerns it covers. Add any project-wide hints for following a scenario (guards to check, where input is validated). | `logic-and-edge-cases`, `concurrency-and-lifecycle`, `state-and-data`, `contracts-and-parity` |
| **Security surface** | security-reviewer | What the project exposes and what it doesn't ("no backend, no network calls"), and which files hold CI, dependencies, permissions and data handling. | Checks every category against whatever the diff touches |
| **Paths to skip** | all | Generated, vendored and wrapper files. | Nothing skipped |
| **Review rounds** | `/review-code` | How many review rounds a change gets and what changes in later rounds. | After round 3, only Important and security findings, and a suggestion to reconsider the approach |
| **Risk tiers** | risk-classifier | A table of tiers, which paths or kinds of edit trigger each, and the approvals each requires. List rules that depend on the content of a hunk (for example "renaming a serialized field is High, adding one with a default is Medium"). | Low = docs only, 0 approvals; Medium = ordinary code, 1; High = CI, dependency manifests, auth, secrets, migrations, persisted formats, public APIs, 1 code-owner approval |

When the same review comment comes up twice, add it to `REVIEW.md` so the next review catches it.

### Project context: `CLAUDE.md`, `AGENTS.md` or `README.md`

All four agents read whichever of these exist, to learn what the project is and how it fits together. An architecture overview that names the key files, the invariants between them, and the patterns new code must follow (for example "every async callback must check the cancellation token") gives `bug-hunter` and `finding-verifier` far more to work with than the code alone.

### Used by `/review-code`

- **Build and test commands.** Put them in a section of `CLAUDE.md` or `AGENTS.md` that lists the checks to run before merging (for example "Before opening a PR"), including commands that apply only when certain paths change (for example "if anything under `ios/` changed, also run …") and setup notes for common environment failures. Without that section the skill falls back to a "Commands" section, then to standard entry points.

### Not read by anything here

- **`.github/CODEOWNERS`** and branch protection, which enforce the approvals that `risk-classifier` reports. The agent only reports them.

## License

[MIT](LICENSE)
