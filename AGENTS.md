# AGENTS.md

Project rules for contributors and agents.

## Stack

Vite + TypeScript (strict), Vitest for headless unit tests, ESLint (flat config) + Prettier.
Deploys as a static site to Vercel via `vercel.json` (`npm run build`, output in `dist/`).

## Commands

```bash
npm run dev         # start the Vite dev server
npm run build       # production build to dist/
npm test            # run the Vitest suite once
npm run lint        # ESLint
npm run typecheck   # tsc --noEmit
```

## Shared contract (binding on all Batch 1 packages)

```
Internal resolution : 320 x 180 px, integer-scaled to viewport (letterboxed)
Tile size           : 16 px  ->  20 x 11.25 tiles per screen
Simulation          : fixed 60 Hz, DT = 1/60, accumulator, max 5 substeps/frame,
                      render interpolates by alpha
Determinism         : no Math.random / Date.now inside the step; seeded PRNG only
Movement tunables   : maxRun 120 px/s, accel 800, friction 1200, gravity 900
                      jumpVel -260 (approx 2.3 tiles), terminalVel 400
                      coyote 100 ms, jumpBuffer 120 ms, releaseCut x0.5
Collision           : discrete AABB, X and Y resolved separately
                      (terminalVel x DT = 6.7 px < 16 px tile, so no tunneling)
Palette             : max 6 colors, one hot accent reserved for lethal things
Commits             : Conventional Commits, no em dashes, no AI-cliche phrasing
```

Claude Code and Codex use the local flow below by default. Keep the project
rules, safety gates and checks above. Use the legacy issue workflow only
when Thomas explicitly requests it. Keep GitHub settings and CI unchanged.

## Local flow

- Flow: local
- Integration branch: next

Read the milestone and trial notes before proposing work. Brainstorm with
Thomas and agree where the idea belongs. Keep each plan to 1 to 3 human
hours. Split larger work before starting. Use Superpowers brainstorming
and writing-plans. Cut the plan branch from next before committing the
design in docs/superpowers/specs/. Record the starting SHA as `Review base:`
in the plan under docs/superpowers/plans/. On project-sized designs, one
fresh builder check lists open questions. Ask Thomas to approve the design,
then write and commit the plan and ask him to approve the plan before building.

For an obvious low-risk change that fits in one message, show the exact edit
and wait for approval. Make it on its own branch from next, verify, commit,
push the branch and report. Skip the formal design, plan and review. Use a
normal plan for uncertain changes or ones affecting safety or data.

Execute normal plans with superpowers:executing-plans, Native, never
subagent-driven-development. Thomas tries the build and decides whether to keep it.

- Models: the session's model is the higher tier. Dispatch the builder check and the reviewer on it. Dispatch the developer one tier lower (Fable to Opus, Opus to Sonnet). Never dispatch anything on a model above the session's.
- Effort: medium for the session and every sub-agent.
- Developer, reviewer and builder check are general-purpose sub-agents. Never use the agent types named developer or reviewer: they belong to the old flow.
- The developer sub-agent executes the whole plan with superpowers:executing-plans. One developer run per plan, never one per task. More than one developer only for "Parallel groups" that Thomas confirmed in the plan: at most three, disjoint files, one worktree each, merged by the reviewer.
- The developer stops after the last task's ledger line and reports. It does not run the final review, the fix pass, the ledger cleanup or superpowers:finishing-a-development-branch.
- The reviewer may edit. It fixes findings that pass the gate below itself, each with a failing-then-passing test, commits them, and runs the check suite once at the end. It does not refactor, rename, or restyle.
- Wrong direction: if the build does not do what "Done means" asks, or a fix would mean rewriting a task, the reviewer fixes nothing, reports, and stops. Thomas decides.
- The reviewer's report lists every fix with its test, and everything it left alone.
- The final review covers Review base..HEAD only.
- Push the plan branch to origin after each completed task. It is not a shared branch.
- At finish: keep the plan branch and push it. No PR. Do not show the finish menu.
- Before deleting the ledger: append "## Outcome" to the plan file (rulings, deferred minors, not verified) and commit it.
- Never push or merge to main or to the integration branch. Thomas merges kept plans into the integration branch. main changes only by the milestone PR.
- The milestone PR is merged with a merge commit, never squash or rebase.
- Read GitHub issues only when Thomas requests inbox triage. Preview, hold uncertain items, and get approval for exact backlog lines before saving. After integration into remote next, preview eligible numbers and confirm before closing that exact list on a separate request.
- Notes from trying the build live in docs/feedback.md; read it before proposing work.
- docs/milestone.md names the current milestone, its "Done means", and its plans. Read it before proposing work; say whether a new idea belongs to it, to docs/later.md, or to the next milestone.

Scope rules:

- Every design states "Done means" (a short checklist) and "Not now" (what is left out on purpose).
- Build to "Done means" and stop. Do not improve beyond it.
- Anything noticed on the way that "Done means" does not need goes to docs/later.md as one line and is not worked on in this plan.
- Tests: write the tests "Done means" needs. No tests for cases outside it.
- Docs: write the docs "Done means" needs. Do not correct or extend other docs in this plan; note them in docs/later.md.
- Review Focus in a plan: at most two lines, only for crashes or lost data.
- In the final review, only findings that break "Done means", crash, or lose data enter the fix pass. Everything else goes to docs/later.md. Do not re-grade other findings upward.
- A ruling may narrow the work or keep it the same size. A ruling that would widen it is a stop: report and ask.
- If the same check fails after two fix attempts, stop and report instead of digging.

Use `plan/<slug>` branches. Commit the design, plan, implementation and
outcome on the plan branch. Run the project's applicable checks. Write
failing tests first for changes to logic. Keep the task ledger local.
If feedback notes do not exist yet, start them with the first trial.
