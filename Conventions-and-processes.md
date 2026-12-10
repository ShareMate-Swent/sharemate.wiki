<!-- Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com> -->

# Conventions and processes

How the team plans, writes, reviews and merges work. The code rules themselves (architecture,
conventions, tests, definition of done) are in
[AGENTS.md](https://github.com/ShareMate-Swent/sharemate/blob/main/AGENTS.md); this page covers
the process around them.

## Scrum

- **Sprints last one week and end on Friday at 08:45.** The Friday meeting with the coaches holds
  the Sprint Review (a prepared demo of the Increment, run from the APK built on `main`), the
  retrospective and the planning of the next Sprint.
- **Roles:** a Product Owner and a Scrum Master each Sprint; every member takes these roles in
  turn. The SM prepares a short structured rundown of the week for the meeting.
- **Backlog:** epics are described in the wiki ([M3 Epics](M3-Epics)), user stories are GitHub
  issues titled `[US-n] ...` (index: [US Index](US-Index)), and tasks are **sub-issues** of a user
  story.
- **Every task** has an assignee, an estimate, a priority, the current milestone and, once done,
  the time actually spent. Each member takes at least two meaningful tasks per Sprint.
- **Main must stay green:** the demo and the release APK are built from it. If `main` is red, fixing
  it comes before new features.

## Branches and commits

- Branch from an up-to-date `main`:
  `feature/<issue>-<short-name>`, `bugfix/<issue>-<short-name>`,
  `documentation/<issue>-<short-name>`.
- Commit subjects: imperative, capitalized, at most 50 characters (`Add receipt history`); a body
  wrapped at 72 characters when needed. Each subject says what that commit changes.
- Stage files by name; never `git add .` or `git add -A`.
- Credit AI contributors with a `Co-authored-by` line in the commit and at the top of the files they
  wrote.

## Pull requests

- **One bounded change per PR**, at most about 1000 added lines. Build and dependency changes go in
  their own PR. Stack PRs only when truly needed: say why, merge the base first, then retarget to
  `main`.
- **Title:** `feat(scope): ...`, `fix(scope): ...`, `docs(scope): ...`, `refactor(scope): ...`.
- **Metadata:** linked issue (`Closes #<task>`), assignee (the author), a label, the current
  milestone, and a requested reviewer.
- **Description:** fill in every section of the template:
  - what changes for the user, the design choices a reviewer should question, what the tests
    cover;
  - a screenshot or recording for every UI change;
  - the commands you actually ran;
  - the **AI disclosure**: tool and model, what the AI wrote, what you decided, what you checked,
    and what you checked **by hand** in the app on the final commit.
- Keep the description true: update it (and the hand check) after every review fix that changes the
  design or the behaviour.
- **Timing:** a PR must be ready for review at least 24 hours before the Sprint ends, so it can be
  reviewed and merged in the Sprint. Avoid landing everything on Thursday.

Good examples of PR descriptions: #723, #726.

## Reviews

- Each member reviews at least two meaningful PRs per Sprint, within 24 hours of the PR being ready.
- **Question the PR, do not summarise it.** Look for bugs, edge cases (offline, empty, errors,
  races, lifecycle), missing tests, MVVM violations, security and needless complexity. Check how
  the change fits with what recently merged in `main`.
- **Every finding is an inline comment** on its line, labelled `blocking`, `important`,
  `suggestion`, `nit` or `question`, saying the problem, why it matters and a fix or a precise
  question. The review body is only a short verdict.
- Check the PR itself too: size, linked issue, metadata, screenshots, and whether the hand check is
  real and on the final commit.
- **Never approve** while the hand check says "pending" or refers to an older commit. Any push after
  an approval needs a new approval.
- Reviews are respectful and never block the team: if you cannot review in time, say so.

## Merging

A PR is merged by its author when all of these hold:

1. CI is green on the final commit (tests, lint, formatting, instrumented tests).
2. SonarCloud reports no new issue and the quality gate passes.
3. At least one approval on the final version.
4. Every review thread has an answer: "done", "will do in #N" (with a follow-up issue) or "here is
   why not".
5. The description and the hand check describe the final commit.

If the PR changes `firestore.rules`, `storage.rules`, indexes or `functions/`, coordinate the
Firebase deployment with the team: merging does not deploy them.

## Documentation

- The README explains the app and how to build it; AGENTS.md the rules; this wiki the processes and
  the hard parts; `docs/` the detailed design notes of a feature.
- New screens are designed in the [Figma M3 page](https://www.figma.com/design/uMFTyLKhCPxhzw0zugspWH/ShareMate-%E2%80%93-Mockups?node-id=545-4353)
  first. Update the [architecture diagram](Excalidraw-Architecture-Diagram) when a change adds or
  moves a component.
- A change to a hard part updates its section in [Hard parts](Hard-parts) or its doc in `docs/`.
