# Tu Tien Idle 2.0 — Collaboration Workflow

## 1. Authority and source of truth
- The Commander is the project owner and final decision-maker.
- `GAME_RULES.md` is authoritative for confirmed gameplay rules.
- `GAME_DESIGN.md` records the approved game vision and design.
- `ARCHITECTURE.md` records approved technical structure and conventions.
- GitHub Issues are the task queue; Pull Requests (PRs) are the only normal route into `main`.
- If documents conflict, do not guess. Report the conflict and ask the Commander.

## 2. Roles (advisory, not exclusive)
- **ChatGPT:** technical architecture, integration planning, test design, independent review.
- **Gemini:** gameplay design, economy/balance analysis, design alternatives.
- **Claude:** implementation assistance, code review, edge-case and regression review.
- **Commander:** prioritization, approvals, scope control, PR merge decisions.

Any AI may identify critical defects outside its usual role. Role names do not imply that an AI has repository access or can execute code; verify its actual tools and permissions.

## 3. Important collaboration limitation
The three AI chat products do not automatically share their private conversations. GitHub is the shared project record, not a shared live group chat. Each contributor must read the relevant repository files and post durable findings to the assigned Issue or PR. The Commander may relay context when an AI cannot access the private repository.

Never paste secrets, access tokens, passwords, private keys, or personal data into Issues, PRs, prompts, or committed files.

## 4. Task workflow
1. Commander creates or approves an Issue with goal, scope, acceptance criteria, and files allowed to change.
2. Contributor reads the current `main` branch and relevant docs before starting.
3. Create one task branch from current `main`: `task/<issue-number>-<short-name>`.
4. Keep each PR focused. Do not work directly on `main`.
5. Do not have multiple contributors edit the same file concurrently. Assign file ownership in the Issue.
6. Submit a PR to `main`, link the Issue, list changed files, tests run, results, assumptions, and unresolved risks.
7. Another AI reviews the PR independently where practical. Reviewers must inspect the diff, not merely approve the summary.
8. Commander approves and merges. No AI merges to `main` or changes confirmed rules without explicit approval.

## 5. Branch and commit conventions
- Stable branch: `main`.
- Task branches: `task/<issue-number>-<short-name>`.
- Optional urgent fix branches: `fix/<issue-number>-<short-name>`.
- Commit prefixes: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `build:`.
- One Issue should normally map to one focused PR.

## 6. Definition of Done
A task is complete only when:
- Acceptance criteria are met.
- The project opens in the target Godot version (4.8) when applicable.
- Relevant tests or manual test steps are recorded with actual results.
- No confirmed rule was silently changed.
- No unrelated files or generated editor cache are included.
- PR review comments are resolved or explicitly accepted by the Commander.
- The PR is merged by the Commander.

## 7. Required report format
Every contributor reports:
- **Status:** DONE / BLOCKED / NEEDS INPUT / UNTESTED.
- **Summary:** what changed or was investigated.
- **Files:** exact paths.
- **Tests:** commands and observed results; never claim tests not run.
- **Assumptions:** anything not confirmed by project documents.
- **Risks/questions:** unresolved items requiring Commander decision.

## 8. Design and rule changes
Proposals must be labelled **PROPOSAL — NOT APPROVED** until the Commander approves them. Do not edit `GAME_RULES.md` to record a proposal. Once approved, create a dedicated documentation PR that states the exact decision and rationale.

## 9. Godot 4.8 conventions
- Target Godot 4.8. Do not silently downgrade the engine version.
- Keep source assets and project files in Git; exclude editor cache and local export credentials.
- Do not commit `.godot/`, local secrets, or personal machine paths.
- Keep HTML5 and Windows export considerations in mind.
- If Godot 4.8 is not available in a CI runner/container, report that limitation rather than claiming a successful engine test.
