# Planning rules for AI agents

These rules apply to issues labelled `ai-plan`. A planning issue is **never implemented**: the agent produces
planning documents only, and humans review them.

## 1. Precedence

1. If the repository already has rules for planning, follow those and ignore the rest of this file (except
   section 5, which protects the default branch). Look in: `AGENTS.md`, `CLAUDE.md`, `.clinerules` (file or
   directory), `.cursor/rules`, `.github/copilot-instructions.md`, `CONTRIBUTING.md`, `docs/adr`, `docs/rfcs`,
   `docs/design` and any existing `docs/plans/` content. A search for "plan" in the docs is also worthwhile.
2. Otherwise use this file. Copy it to `docs/plans/plan.md` in the repository (if it is not there yet), so that
   later runs and other agents find the rules in the repository itself.

## 2. Layout

- One folder per ongoing planning issue: `docs/plans/<iid>-<slug>/`
  - `<iid>` is the issue number, `<slug>` is a short lowercase ASCII description with hyphens (max 40
    characters), for example `docs/plans/12-oauth-login/`. Choose the slug once and never rename the folder.
  - `README.md` is the plan. Its **first line must be** `<!-- ai-plan-issue: <iid> -->`. Tooling uses this
    marker to recognise plan folders, so never remove it.
  - Optional extra files (diagrams, spike notes, `questions.md`) go in the same folder.
- `docs/plans/plan.md` (this file) is the only other file directly under `docs/plans/`.

## 3. Content of `README.md`

Keep it short and concrete. Sections: **Goal**, **Context** (what the code does today, with file paths),
**Approach** (numbered steps), **Affected files/modules**, **Edge cases**, **Test strategy**, **Risks**,
**Open questions** (for humans), **Decisions** (answered questions, one line each).

- Comments by humans (including answers to open questions) take precedence over the existing plan.
- Re-planning updates the folder **in place**; do not append a history. Git history keeps the old versions.
- Mark every assumption as an assumption. Do not invent facts about the code: read it.

## 4. Lifecycle

- The folder exists **as long as the issue is open**.
- When the issue is implemented, the implementing change deletes the folder (`git rm -r`) in the same merge
  request. If the issue is closed without being implemented, an automatic clean-up merge request deletes it.
- Anything that should outlive the issue (an architectural decision, a design rationale) belongs in permanent
  documentation such as `docs/adr/`, not in a plan folder. Move it there before the issue is closed.

## 5. Delivery

- Never commit to or push to the default branch. Work on branch `ai/plan-<iid>` and keep it for the whole
  life of the planning issue: re-planning adds commits to the same branch and the same **draft** merge request.
- Plan commits and the merge request only **reference** the issue (`Refs #<iid>`). Never write `Closes`,
  `Fixes`, `Resolves` or similar before the issue number: merging a plan must not close the issue.
- Change only files under `docs/plans/`. The one exception: if `AGENTS.md` exists, add a single line to it that
  points to `docs/plans/plan.md`. Do not touch source code.
- Also write a short plan summary and a link to the plan folder into the issue description, and finish with an
  issue comment that lists the open questions. Humans answer by commenting; that triggers the next planning run.
