<!-- Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com> -->

# Agentic pipeline

The team develops with AI coding agents (mainly Claude Code, also Codex and GitHub Copilot). This
page explains how we use them so that the output stays reviewable and every line has a human owner.

## Principles

- **The human owns every line.** The agent plans, writes and runs checks; the author reads the whole
  diff, tries the change in the app and answers for it in review. "The agent wrote it" is not a
  defence.
- **Agents follow the repository's rules.** Every agent reads
  [AGENTS.md](https://github.com/ShareMate-Swent/sharemate/blob/main/AGENTS.md) first: architecture
  boundaries, conventions, commands, definition of done.
- **Separate roles, separate runs.** The agent that writes the code does not test or review it.
- **Agents never act outside the repository on their own.** They do not commit, push, post on
  GitHub or merge unless the human asks explicitly, and they never report a check as passing if
  they did not run it.
- **Disclosure.** Every PR says which agent was used, what it wrote, what the author decided and
  what the author checked by hand. AI-written files and commits carry a `Co-authored-by` line.

## The four roles

The roles are defined as Claude Code subagents in `.claude/agents/` (`analyst.md`, `developer.md`,
`tester.md`, `reviewer.md`). Each file states the role's tools, steps and output format.

```
issue / user story
      │
      ▼
 ┌──────────┐  spec   ┌───────────┐  diff   ┌──────────┐ tests + ┌──────────┐
 │ analyst  │───────▶ │ developer │───────▶ │  tester  │───────▶ │ reviewer │
 │ read-only│         │  edits    │         │ tests,   │ results │ read-only│
 └──────────┘         └───────────┘         │ security │         └──────────┘
                                            └──────────┘              │
      human: reads every step, hand-checks in the app, commits, opens the PR ◀┘
```

| Role | Input | Does | Output | Never |
|---|---|---|---|---|
| **Analyst** | Issue or user story | Explores the code that owns the behaviour | Spec: goal, numbered acceptance criteria, files to change in `model/` and `ui/`, what must not change, repository interfaces, risks | Writes code |
| **Developer** | The spec | Smallest change that meets it, following AGENTS.md; runs `ktfmtFormat` and `assembleDebug` | What changed, design decisions, commands run and their results, what the tester should focus on | Writes the tests, weakens a test, commits |
| **Tester** | Spec + diff | Unit tests from the acceptance criteria (fakes, edge and failure cases, a failing test for each bug fix), instrumented tests when a Firestore repository changed, a security check of the diff; runs `ktfmtFormat`, `check`, `ktfmtCheck` | Tests added, security findings, each command's real result, gaps | Deletes or weakens a valid test to get green |
| **Reviewer** | Diff, PR description, linked issue | Reviews against AGENTS.md: correctness, edge cases, security, MVVM, tests, conventions, PR hygiene, conflicts with recent `main` | Findings by severity (`blocking` … `nit`, with file:line), a verdict; a draft in `.claude/reviews/pr-<n>-review.md` | Posts to GitHub without being asked |

## How to run it

In Claude Code, from the repository root:

1. `Use the analyst agent on issue #<n>` and read the spec. Fix it with the agent until the
   acceptance criteria are right: everything after depends on them.
2. `Use the developer agent to implement this spec`. Read the diff.
3. `Use the tester agent on this change`. Read the tests: do they test behaviour, including the
   failure paths?
4. Try the change in the app yourself, on the final code.
5. Commit, push and open the PR with the template (see
   [Conventions and processes](Conventions-and-processes#pull-requests)).
6. To review someone else's PR: `Use the reviewer agent on PR #<n>`. Read the draft, keep only what
   you can defend, and post the findings as inline comments yourself.

Small changes (a one-line fix, a doc edit) can skip the analyst and go straight to the developer
or be done by hand; the tester and the human checks still apply.

## Gates after the agents

The agents' own checks are not trusted alone. Every PR still goes through:

- **CI** (GitHub Actions): `check`, `ktfmtCheck`, Cloud Functions and rules tests, instrumented
  tests on an emulator against the Firebase emulators, coverage, SonarCloud, and the signed APK on
  `main`.
- **SonarCloud** quality gate (coverage of new code, no new issue).
- **Human review** by a teammate, inline, on the final commit.

## Extending the pipeline

- Change a role by editing its file in `.claude/agents/` in a PR, like any other code; the reviewer
  of that PR checks it stays consistent with AGENTS.md.
- A rule that every agent must follow belongs in AGENTS.md, not in one agent file.
- When an agent repeatedly gets something wrong, add the rule to AGENTS.md (or to the role's
  file) instead of correcting it by hand each time.
