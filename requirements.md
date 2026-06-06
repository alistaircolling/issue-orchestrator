# Requirements — issue-orchestrator

System that autonomously completes GitHub issues in `raksis-alpha` and opens PRs reviewed to a quality bar.

> **Architecture status: PROPOSED.** The system shape described below was decided in a grilling session and reflects the user's current best guess. The research step (next) should treat it as a strong default but is explicitly empowered to recommend alternatives — end-to-end platforms, off-the-shelf tools, or different architectural shapes — if they meet the same goals with materially less setup or token cost.

---

## Context for a fresh session

If you're reading this without prior conversation history, here's everything you need to start the research step.

### Who and where

- **User:** Alistair Colling solo developer.
- **Machine:** macOS, two user accounts (`alistair` and `alistair-personal`) sharing config via the `/Users/Shared/dotfiles/` repo (contains `.claude/`, `.codex/`, `pidev/`, shell config, `setup.sh`).
- **Target repo:** `/Users/alistair-personal/Development/raksis-alpha`.
- **This repo:** `/Users/alistair-personal/Development/issue-orchestrator` — where the planning docs (`prompt.md`, `requirements.md`, eventually `research.md` and `implementation.md`) live. The orchestrator code's eventual home is one of the open research questions.

### Subscriptions and cost posture

- Claude Pro (the Claude side of the system runs against this).
- Codex Plus (the Codex side runs against this).
- No new paid services without strong justification. The system has to live inside these two subscriptions' monthly limits, with rate-limit-aware pause/resume.

### Target repo tech stack (raksis-alpha)

- Next.js 15 (Turbopack) + React, TypeScript.
- Prisma 7 + Postgres, tRPC 11, TanStack Query/Table, Radix UI, FullCalendar, NextAuth.
- pnpm 10, ESLint, **Vitest** (unit), **Playwright** (E2E — already installed).
- Scripts: `pnpm dev` (port 3333), `pnpm lint`, `pnpm test:unit` (vitest), `pnpm test` (playwright), `pnpm build`, `pnpm db:seed`.

### Tools and references available to the research step

- **Twitter CLI** — `twitter search "<query>"` (see `twitter --help`). Filter for tweets last ~6 months. Score each candidate source 1–100 for plausibility/reliability; ignore <70.
- **Web search** — for articles, docs, comparisons.
- **GitHub search/trending** — last 6 months, top-starred repos in the space.
- **Pi packages** — https://pi.dev/packages/pi-subagents is one starting point; see also `/Users/Shared/dotfiles/pidev/` for what's installed locally.
- **Claude Code docs** — https://code.claude.com/docs/en/overview (look at `/loop`, `/goal`, MCP, subagents, Claude Code GitHub Action).
- **hermes-agent** — https://github.com/nousresearch/hermes-agent (user mentioned, evaluate).
- **Playwright** — https://playwright.dev/docs/intro (already installed in raksis-alpha; relevant for Phase 3).
- The original brief lives in `prompt.md` in this same directory.

### Existing Claude Code skills worth knowing about

The user has a `pr-review` skill ("Please review all of the changes on the currently checked out branch") that's the basis for the AI review gate. Other relevant skills they use: `commit`, `create-pr`, `pull-request-description`, `review`, `security-review`. These can be reused or composed by the orchestrator rather than reimplemented.

---

## Goals

1. **Code quality** — feature/bug works as defined, matches existing patterns, DRY.
2. **Cost** — stay inside Claude Pro + Codex Plus monthly limits. Use deterministic scripts (tsc, lint, tests) to *detect* problems; reserve AI tokens for *fixing* them.
3. **Simplicity** — minimum infra and setup. Easy to pause, resume, observe.

## Non-goals (Phase 1)

- Auto-merging PRs (human merges every PR).
- Splitting large issues automatically.
- Writing new E2E tests as part of each PR.
- Multi-issue parallelism.
- Cross-repo support (raksis-alpha only).

---

## Phase 1 — Build the loop (PROPOSED ARCHITECTURE)

### Lifecycle

1. **User** writes a GitHub issue and applies the `agent-ready` label when ready.
2. **User** runs a single command to start the system (terminal command, slash command, or button — TBD in research).
3. **System** walks open `agent-ready` issues serially:
   1. Pick the next labeled issue.
   2. Codex writes a branch + commits + opens a PR linked to the issue.
   3. Pre-PR gate runs deterministically: `tsc --noEmit`, `pnpm lint`, `pnpm test:unit`. On failure, Codex fixes; loop until green.
   4. Claude runs a pr-review-style skill on the diff. Findings (semantic, pattern-consistency, DRY) get posted as PR comments.
   5. If findings exist → Codex addresses them, re-runs the deterministic gate, requests re-review.
   6. Repeat 4–5 until Claude review is clean **OR** an N-round cap (default 3) is hit.
4. **System** transitions to handoff:
   - Clean review → PR marked ready-for-review for human merge.
   - Cap hit → PR stays draft, gets `needs-human` label, agent posts a summary comment listing what was tried and what's still failing.
5. **User** reviews the PR and clicks merge (Phase 1 — always human merge).

### Selection vs trigger

These are separate concerns and intentionally one-way coupled:

- **Selection** is always the `agent-ready` label. The system never picks an unlabeled issue.
- **Trigger** is what causes the system to start walking the labeled queue. Phase 1: a manual command. Phase 2: a cron or webhook. Same selection logic in both phases.

### Pre-PR gate (deterministic)

| Check | Command | On failure |
|---|---|---|
| Types | `tsc --noEmit` | Codex fixes, re-run |
| Lint | `pnpm lint` | Codex fixes, re-run |
| Unit tests | `pnpm test:unit` | Codex fixes, re-run |

Scripts gate. AI never re-checks what scripts can check.

### Claude review gate (AI)

Runs only after the deterministic gate passes. Checks:
- Diff actually addresses the issue's acceptance criteria.
- Consistency with surrounding patterns in the codebase.
- No duplicated logic / DRY violations.
- No obvious correctness bugs visible in the diff.

Output: findings posted as inline PR review comments. No findings = pass.

### Failure modes

| Mode | Behavior |
|---|---|
| Deterministic gate can't pass after K attempts | Draft PR + `needs-human` + summary comment. Move on. |
| Review loop hits round cap | Draft PR + `needs-human` + summary comment. Move on. |
| Rate limit hit (Claude or Codex) | Save state, sleep until window resets, resume. |
| Codex/Claude process crash | State persisted enough to resume from last completed step. |

### Concurrency

Serial. One issue at a time. Open agent PRs must merge or be closed before the next issue is picked up.

### Observability

- Token usage visible while the system is running (mechanism TBD in research — looking for simple existing solutions).
- A way to see "current issue, current step, time spent, tokens spent" without logging into multiple dashboards.

### Execution environment

- **Preferred:** cloud — user closes laptop, watches PRs land in GitHub.
- **Acceptable:** local — runs on the Mac while user is working. Pick this if cloud setup is materially harder; revisit later.
- Decided in research step.

---

## Phase 2 — Autonomy (after Phase 1 is stable)

- Replace manual trigger with cron (or GitHub webhook on label-add).
- Optional: complexity score per issue. Below threshold + CI green + clean review → auto-merge. Above threshold → human review path.
- Better observability if needed (dashboard, Slack notifications).

## Phase 3 — Test depth (after Phase 2 is stable)

- Codex writes Playwright E2E tests as part of the PR for user-facing changes.
- Tests run in CI on the PR before review handoff.
- Playwright is already installed in raksis-alpha — this is adoption, not migration.

---

## Open questions for research

The proposed architecture above is the *default* answer. For each question, the research step should answer it on the merits — if a materially simpler off-the-shelf alternative meets the same goal, surface it. If the default is the right call, briefly confirm and move on.

1. **Whole-system alternatives.** Are there existing platforms or tools that solve "label a GitHub issue → an autonomous agent ships a PR with a review pass" end-to-end, well enough that we don't build this ourselves? Examples to evaluate (non-exhaustive): Codex Cloud's GitHub integration, Devin, Sweep, Cursor BugBot, Charlie Labs, AutoCodeRover, GitHub Copilot agent mode, Claude Code GitHub Action + Codex Cloud composition. Score on: fits inside Claude Pro + Codex Plus subs (no new paid services without strong justification; consider options that are resonably priced and easy to set up / integrate), setup time, code quality, observability, ability to pause/resume.
2. **Coding harness.** If we're building it ourselves: Codex CLI + Pi (local) vs Codex Cloud (managed) vs hermes-agent vs other. Cost, reliability, ease of setup.
3. **Reviewer harness.** Claude Code headless vs Claude Code GitHub Action vs custom Claude API loop. Which composes best with the chosen coding harness?
4. **Triggering for cloud execution.** GitHub Actions on PR/label events vs webhook into a small service vs polling cron. Pick what gives "close laptop, work happens" with least infra. (If we pick a managed end-to-end platform, this question dissolves.)
5. **Review loop optimization.** Can Codex and Claude share context, or is the PR genuinely the only handoff? What patterns minimize tokens per round? What N-round cap have others converged on?
6. **Token monitoring.** Existing tools (ccusage, codex stats, custom JSONL+CLI)? What's the minimum viable thing for "is the system burning tokens fast right now"?
7. **Code location.** Once tools are picked — orchestrator lives in `raksis-alpha/.claude`, in this repo, in `/Users/Shared/dotfiles`, or hosted by a third party? Falls out of the tool choice.
8. **Rate-limit detection.** How to reliably detect a 429/quota-exhausted from each harness so the sleep-and-resume logic works.
9. **State persistence.** Where does "current issue, current step" live so a crash or rate-limit pause can resume? GitHub PR state + labels alone? Local file? Both?

## Research methodology

- Twitter CLI: `twitter search "<query>"` — last ~6 months. Score sources 1–100 for plausibility (legit author, no clickbait, has substance); ignore <70. Review articles linked from credible tweets.
- Web search for vendor docs, comparisons, post-mortems.
- GitHub trending — top-starred repos in this space last 6 months. Read top READMEs and recent issues to gauge maturity.
- Output: a concise `research.md` next to this file. Brief overview per section, then bullets <8 words each with links to articles/tools/repos referenced. Don't over-write — this doc feeds the implementation plan; it isn't the plan.

## Constraints / non-negotiables

- Must work with the user's existing Claude Pro and Codex Plus subscriptions; no new paid services without strong justification.
- raksis-alpha tooling (pnpm, tsc, eslint, vitest, playwright) is the source of truth for what "passes" means. The agent uses these, doesn't replace them.
- The system must be pause-able and resumable without losing in-progress work.
- Every PR has at least one AI review pass before a human looks at it. (Updated 2026-06-06: was "Claude review pass"; research resolved this to Codex self-review via AGENTS.md `## Review guidelines` for Phase 1. See `research.md` Q3.)

## Success criteria for Phase 1

- User labels 5 well-formed issues `agent-ready`, starts the system, and walks away.
- ≥4 of 5 land as PRs that pass deterministic gates and a clean AI review without human intervention until merge time.
- Human merge takes <5 min per PR on average (review quality is high enough).
- Total token spend stays inside one billing window for the 5-issue batch.
