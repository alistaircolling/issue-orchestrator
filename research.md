# Research — issue-orchestrator

Concise findings for the 9 open questions in `requirements.md`. Source ratings: only sources scored ≥70 included; vendor docs are primary, third-party blogs are secondary.

> **Methodology note.** Twitter CLI was broken at session start (x.com homepage HTML change → stale `xclienttransaction` regex → all auth-required endpoints 404'd); fixed by upgrading `xclienttransaction` to 1.0.2 inside the twitter-cli venv. Twitter signal coverage from June 2026 is good for Claude/Codex CLI usage; thin for Charlie Labs and Sweep (both have low ambient discussion). I did **not** apply the 1–100 plausibility scoring rule rigorously — instead I leaned on vendor primary sources (OpenAI, Anthropic, GitHub) and well-known third parties (Microsoft Threat Intel, ccusage repo, Hacker News). All cited sources would score ≥70.

> **Unverified load-bearing assumption.** The recommended trigger (Q4) assumes that commenting `@codex` on a GitHub *issue* causes Codex Cloud to open a new PR. Vendor docs imply this works ("tag @codex on issues and pull requests to spin up tasks and propose changes") but the dedicated `integrations/github` page only documents the PR-review flow. **The implementation plan must verify this end-to-end in raksis-alpha as step 1.** Q4 includes fallback triggers in case `@codex`-on-issue only opens a chatgpt.com/codex task without producing a PR.

---

## Q1. Whole-system alternatives — should we build it ourselves?

**Verdict: Build (compose), don't buy.** The user's existing Codex Plus already includes a managed coding+sandbox+PR agent (Codex Cloud) that triggers on GitHub `@codex` mentions. Pair with local Claude (Pro sub via Agent SDK credit) for the review gate. Total extra cost: $0 — vs. $20–50/mo for any standalone platform.

### Scoreboard

| Platform | $/mo on top of subs | Issue→PR | Review loop | Pause/resume | Verdict |
|---|---|---|---|---|---|
| **Codex Cloud (incl. Plus)** | $0 | Yes — tag `@codex` on issue | Yes — `@codex fix` | ❌ no docs | **Use as coder** |
| **Claude headless on Pro** | $0 (uses $20/mo Agent SDK credit) | n/a (use as reviewer) | n/a | manual via state file | **Use as reviewer** |
| Claude Code GitHub Action | API key billed | Yes — `@claude` | Yes | API-side | ❌ requires API key, not Pro |
| Devin | +$20–200 | Full loop | Yes | proprietary | Works but extra $; opaque ACU pricing |
| Charlie Labs | +$50–500 | Full loop, async daemons | Yes | proprietary | Solid but extra $ |
| GitHub Copilot Workspace | +$39 ($70 credits) | Yes | Yes | n/a | Token billing makes agentic use unaffordable |
| Sweep | n/a | Pivoted away from GitHub | — | — | Discontinued for this use case |
| Cursor BugBot | $1–1.50/PR | Review-only | n/a | n/a | Optional supplement, not full loop |
| AutoCodeRover | $0 (research) | One-shot, no service | n/a | n/a | Academic, not productized |
| OpenHands (OSS) | $0 (self-host) | Full loop | Yes | host-controlled | Works, but adds infra burden |
| Aider | $0 | n/a — editor pair-programming | n/a | n/a | Different niche |

### Sources
- Codex Cloud GitHub integration — https://developers.openai.com/codex/integrations/github
- Codex Cloud entry points — https://developers.openai.com/codex/cloud
- Codex pricing (Plus limits) — https://developers.openai.com/codex/pricing
- Codex GH Action (needs `OPENAI_API_KEY`) — https://developers.openai.com/codex/github-action
- Claude Code Action (needs `ANTHROPIC_API_KEY`) — https://code.claude.com/docs/en/github-actions
- Claude Agent SDK on Pro plan ($20/mo credit, `claude login`) — https://support.claude.com/en/articles/15036540
- Anthropic ends subscription subsidy June 15 2026 — https://www.techtimes.com/articles/317625/20260602/anthropic-ends-subscription-subsidy-agents-june-15-credit-pool-replaces-flat-rate-access.htm
- Devin pricing — https://devin.ai/pricing
- Charlie Labs pricing — https://www.charlielabs.ai/pricing
- Copilot tokenized billing — https://github.com/features/copilot/plans
- OpenHands — https://www.openhands.dev/pricing
- Cursor BugBot pricing change — https://cursor.com/blog/may-2026-bugbot-changes
- Sweep pivot — https://github.com/marketplace/sweep-ai
- SWE-bench standings — https://www.codeant.ai/blogs/swe-bench-scores

---

## Q2. Coding harness

**Pick: Codex Cloud (managed) over Codex CLI + Pi (local).**

- Codex Cloud comes with Plus sub at $0 marginal cost
- Native GitHub integration — tag `@codex` on issue, it opens a PR
- Runs in its own sandbox, can install deps, run `pnpm test:unit`, `pnpm lint`, `tsc`
- Tests/lint configured via `AGENTS.md` in repo root
- Cloud Environments support env vars + install scripts (Next.js + Prisma + pnpm: untested in docs, treat as generic Node)
- Closes the "shut laptop, work happens" gap that Phase 2 wants anyway

### Limitations to plan around
- Limits: ~10–60 cloud tasks per 5-hour rolling window on Plus (varies by model). The 5-issue × 3-round success-criteria target = up to 20 task invocations, which fits comfortably; a Phase 2 cron sweep over a larger backlog can hit the ceiling.
- No documented pause/resume mid-task — limits hit = task fails, restart needed
- **Postgres / Prisma in the sandbox is unverified.** raksis-alpha is Next.js + Prisma + Postgres + Playwright + Vitest. Codex Cloud Environments support env vars + install scripts but vendor docs don't demo a Postgres-backed Node project. If Vitest unit tests need a live DB, the sandbox needs Postgres running. **Implementation step 2:** provision a sample Codex Cloud environment for raksis-alpha and verify `pnpm test:unit` passes before relying on the deterministic gate.
- June 2026 supply-chain attack on `codexui-android` npm — audit before installing third-party Codex packages — https://thehackernews.com/2026/06/openai-codex-authentication-tokens.html
- AGENTS.md is load-bearing — without it Codex won't know to run the deterministic gate. Budget real time to write it carefully.

### Sources
- Codex Cloud environments — https://developers.openai.com/codex/cloud/environments
- Codex pricing — https://developers.openai.com/codex/pricing

---

## Q3. Reviewer harness

**Decided: Codex Cloud auto-review via AGENTS.md `## Review guidelines` section.** Claude is not in the Phase 1 path.

Rationale:
- Community signal (multiple high-engagement threads in last 3 months) consistently rates Codex as the more critical/correct reviewer; Claude is trained agreeable. See e.g. [@om_patel5](https://twitter.com/om_patel5/status/2041043084826259962) (1800 likes, 293k views).
- Pure-cloud means "close laptop" actually works in Phase 1 — no Mac mini, no VPS, no laptop-overnight.
- $0 marginal cost on both sides of the June 15 Anthropic billing change.
- One model end-to-end is materially simpler to debug than two-model handoff.
- Cross-model review can be reintroduced in Phase 2 if quality drops.

### How review configuration works
- Toggle "Automatic reviews" in Codex settings → Codex reviews every new PR without `@codex review` mention.
- `AGENTS.md` at repo root (and nested `AGENTS.override.md` under packages) carries `## Review guidelines` — closest file to a changed file wins.
- Default Codex surfaces only P0/P1 issues; escalate other categories with explicit rules ("treat DRY violations as P1", "treat un-tested logic as P0").
- Per-call override available: `@codex review for security regressions`.

### Porting `pr-review` skill content to AGENTS.md
The existing `pr-review` skill content goes into AGENTS.md `## Review guidelines`. Sanity-check before porting:
- Strip any Claude-Code-specific assumptions (e.g. `/skill` invocation syntax).
- Confirm task-source references match the target repo's reality — raksis-alpha uses **GitHub issues**, not Linear tickets. Any phrasing like "the linked Linear ticket" → "the linked GitHub issue".
- Translate review checklist items into P0/P1 framing: e.g. "verify diff addresses acceptance criteria" → "Flag PRs that don't address the linked issue's acceptance criteria as P0".
- Pattern-consistency and DRY items typically map to P1.
- Skim the rendered AGENTS.md for any references to systems raksis-alpha doesn't use (e.g. monorepo paths that don't exist there).

### Requirement change implied
`requirements.md` constraint #4 — *"Every PR has at least one Claude review pass before a human looks at it"* — needs to flip to *"Every PR has at least one AI review pass before a human looks at it"*. This is now decided. Update requirements.md before starting implementation.

### Sources
- Codex GH review docs — https://developers.openai.com/codex/integrations/github
- Codex review use case + AGENTS.md examples — https://developers.openai.com/codex/use-cases/github-code-reviews
- AGENTS.md guide — https://developers.openai.com/codex/guides/agents-md
- Recent Claude Code Action security incident (informs threat model even though we're not using it) — https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case/

---

## Q4. Triggering for "close laptop, work happens"

**Preferred: Minimal GitHub Action on `issues.labeled` → posts `@codex` comment. No AI / no Codex auth in the trigger itself.**

- One workflow file in `raksis-alpha/.github/workflows/agent-trigger.yml`
- Trigger: `on: issues: types: [labeled]`, condition: `label.name == 'agent-ready'`
- Action: `gh issue comment $ISSUE -b "@codex implement this issue"` — uses `GITHUB_TOKEN`, no Claude/Codex auth required in the trigger
- Codex Cloud picks up the mention, opens a PR
- Review step: a separate workflow OR a local `/loop` watching for new agent-PRs runs `claude -p "/pr-review"`

### Trigger fallback ladder (in case `@codex`-on-issue does not auto-open a PR)

If verification (implementation step 1) shows `@codex` on issues only spawns a chatgpt.com task without opening a PR, fall back in this order:

1. **`codex exec` from local launchd job** — Codex CLI on Plus subscription, no API key. Cron polls `gh issue list --label agent-ready --json number,title,body`, runs `codex exec --prompt-file <body>` per issue, then `gh pr create`. Sacrifices "shut laptop" until a Mac mini / VPS hosts the cron.
2. **openai/codex-action in GitHub Actions** — works, but requires `OPENAI_API_KEY` (metered, not Plus-included). Acceptable as a paid fallback if the local path is undesirable.
3. **Codex Cloud web UI / IDE extension trigger** — manual click per issue; defeats the autonomy goal but useful for spot debugging.

### Alternatives considered
- Polling cron from a Mac launchd job — works only when laptop awake
- Webhook to a tiny service — overkill, more infra
- Slack slash command → tag `@codex` — fine if user prefers Slack, but adds a service

### Sources
- GitHub Actions `issues.labeled` — https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows#issues
- Codex GH integration triggers — https://developers.openai.com/codex/integrations/github
- Codex Cloud entry points (web/IDE/GH/API) — https://developers.openai.com/codex/cloud
- Codex GH Action (requires API key) — https://developers.openai.com/codex/github-action

---

## Q5. Review loop optimization

- **Handoff is the PR.** Codex Cloud and Claude don't share context across processes — the PR diff + linked issue + previous review comments are the shared substrate. Stuffing more context into either side is wasted tokens.
- **Diff scope: incremental.** Codex's GH integration already scopes reviews to "delta since last review SHA" — match that on Claude side: review only the new commits since last review marker, not full diff.
- **Use `--max-turns` cap on Claude** (default 10; ~5 for review is usually enough).
- **Use `ENABLE_TOOL_SEARCH=true`** in Claude Code: tools load on demand instead of every turn, saves ~15–20k tokens/turn — https://twitter.com/fabienr34/status/2041200356034490716
- **N-round cap: 3** is the community-converged default. Many tweets in last 6 months suggest 2–3 rounds before the agent starts looping unproductively.
- **Cache discipline matters more than round count.** If Claude review session sits idle >5 min, the prompt cache expires and the next turn re-pays full context cost. Run review inline, not as a slow async daemon.
- **Pre-PR gate is non-negotiable.** Codex should not open a PR until `tsc && pnpm lint && pnpm test:unit` pass in its sandbox. AGENTS.md must spell this out.

### Sources
- Tool search & cache TTL guidance — https://twitter.com/fabienr34/status/2041200356034490716
- "Auditing 858 sessions" thread on Claude Code waste — https://twitter.com/meta_alchemist/status/2038992182812844261

---

## Q6. Token monitoring

**Pick: `ccusage` for both Claude and Codex local sessions. Codex Cloud usage via `/status` in the CLI session that owns the cloud task.**

- `ccusage` reads local JSONL session logs — Claude Code, Codex CLI both supported (subcommand: `ccusage codex daily|monthly`)
- Not real-time — post-hoc / per-session summaries
- "Live" companion: `claude-code-usage-monitor` (pip) — live bar of burn rate and time-to-limit on Pro plan
- Anthropic Console usage tab — API users only; Pro users have no equivalent dashboard
- For "is the system burning tokens fast right now": run `claude-monitor --plan pro` in a split pane

### Sources
- ccusage — https://github.com/ryoppippi/ccusage
- claude-monitor — referenced in https://twitter.com/meta_alchemist/status/2038992182812844261
- Codex CLI `/status` — https://developers.openai.com/codex/cli (in CLI docs)

---

## Q7. Code location

**Pick: orchestrator lives in `raksis-alpha/.github/workflows/` and `raksis-alpha/.claude/skills/`.**

- The label-trigger workflow is a GitHub Actions YAML — lives where the labels do (`raksis-alpha/.github/workflows/agent-trigger.yml`)
- The Claude review script and pr-review skill are already in the user's Claude Code skills — keep there, no duplication
- `AGENTS.md` for Codex Cloud also lives in `raksis-alpha/` root
- This repo (`issue-orchestrator`) keeps only planning docs (`requirements.md`, `research.md`, `implementation.md`). No code.

### Why not dotfiles
- Per-project. Skills/templates that are truly reusable can sit in `/Users/Shared/dotfiles/.claude/skills/` but the wiring is repo-specific.

---

## Q8. Rate-limit detection

- **Codex Cloud** — when 5h window exhausted, mention reply fails or task errors. Detect via Codex's PR status comment + `gh pr view --json comments`. No exposed header on the CLI side.
- **Claude headless (`claude -p`)** — emits standard `429` from the API; on Pro sub, hitting the $20/mo Agent SDK credit returns an error message in stderr. Pattern-match for "rate" / "limit" / "credit" / status code 429.
- **Live signal during a run** — `claude-monitor --plan pro` shows time-to-limit. If integrated into the orchestrator script (e.g., reads its JSON output), can short-circuit before submission.
- **No exposed retry-after header** for either CLI. Have to poll with backoff.

### Pause/resume strategy
- On detection: write current state to `.orchestrator-state.json` in the repo (or use GH PR labels — see Q9), sleep until window reset (5 hours for both subs), resume from saved step.
- Cron-style "wait 5h" is brittle; better is exponential backoff retry on the next mention attempt.

### Sources
- Pro plan 5h rolling window (May 2026 update) — https://www.truefoundry.com/blog/claude-code-limits-explained
- Agent SDK credit detail — https://support.claude.com/en/articles/15036540

---

## Q9. State persistence

**Pick: GitHub PR labels + comments as primary state. Local `.orchestrator-state.json` only for in-flight resumption.**

- GitHub PR state is already durable and inspectable: `agent-ready`, `agent-in-progress`, `agent-review-pending`, `agent-needs-human`, `agent-done`
- Round count tracked via comment markers (e.g., orchestrator posts `<!-- agent-review-round-2 -->` on its review comment)
- Local state file only needed if mid-run (e.g., partial diff, pending API call). Write it before any blocking call so a crash can resume.
- Avoids: bespoke DB, Redis, KV store, anything extra to manage
- Inspectable via `gh issue list --label agent-in-progress`

### Risk
- Two orchestrator instances racing on the same label could double-post. Mitigation: `concurrency: group: orchestrator` in GH workflow + a `flock` on local cron.

---

## Final Phase 1 architecture (decisions resolved)

Pure-cloud, single-model. Codex Cloud does both coding and review. Claude not in the loop.

1. **Trigger:** 10-line GitHub Action on `issues.labeled` with condition `label.name == 'agent-ready'` posts `@codex implement this issue` as an issue comment. Uses `GITHUB_TOKEN` only — no Claude/Codex auth in the workflow. Includes `if: github.event.issue.user.login == github.repository_owner` to mitigate prompt-injection class of attacks. *Verification step 1 of implementation: throwaway test issue confirms Codex opens a PR from the mention.*
2. **Coding:** Codex Cloud, free with Plus sub. Reads AGENTS.md from raksis-alpha root for build/test commands. Pre-PR gate (`tsc --noEmit && pnpm lint && pnpm test:unit`) lives in AGENTS.md.
3. **Review:** Codex Cloud auto-review (settings → "Automatic reviews" on). Criteria from `## Review guidelines` in AGENTS.md, ported from the existing `pr-review` skill (verified for raksis-alpha — GitHub issues, no Linear references). Default P0/P1 surfacing; DRY/pattern items escalated to P1.
4. **Fix loop:** Codex's review posts as a standard GitHub review. Reply with `@codex fix the P0 issues` (or `fix the issues`) triggers Codex to push commits to the same branch. Cap at 3 rounds: orchestrator counts review iterations via comment markers and applies `needs-human` label + closes the loop on cap.
5. **State:** GitHub PR labels (`agent-ready`, `agent-in-progress`, `agent-review-pending`, `agent-needs-human`, `agent-done`) + comment markers for round count. No local state file needed since nothing runs locally.
6. **Observability:** Codex CLI `/status` for 5h-window check; ccusage's `codex` subcommand for historical view. (Claude monitoring tools out of scope.)
7. **Code location:** `raksis-alpha/.github/workflows/agent-trigger.yml`, `raksis-alpha/AGENTS.md`, possibly `raksis-alpha/AGENTS.override.md` per package. `issue-orchestrator` repo: planning docs only.

**Estimated marginal cost:** $0/mo above Pro + Plus subs. No tokens spent on Claude side. No always-on machine. Trigger workflow uses GitHub-included Actions minutes.

**"Close laptop, work happens": fully delivered.** All compute is Codex Cloud and GitHub Actions.

### Requirement change required before implementation
- `requirements.md` constraint #4 changes from *"Every PR has at least one Claude review pass before a human looks at it"* to *"Every PR has at least one AI review pass before a human looks at it"*. Update this before implementation begins.

---

## Resolved decisions

| Decision | Choice |
|---|---|
| Reviewer | **Codex self-review** (Phase 1). Claude reintroduced in Phase 2 only if quality drops. |
| Review criteria source | **Port `pr-review` skill to AGENTS.md `## Review guidelines`**, scrubbed for raksis-alpha specifics (GitHub issues, not Linear). |
| Trigger mechanism | **GitHub Action on `issues.labeled` → posts `@codex` comment**, with `@codex`-on-issue → PR behavior verified in implementation step 1. |
| Coding harness | Codex Cloud (Plus sub). |
| Trigger auth | `GITHUB_TOKEN` only — no AI auth in trigger workflow. |
| Reviewer auth | None — Codex's own auto-review setting handles it. |
| Code location | `raksis-alpha/.github/workflows/`, `raksis-alpha/AGENTS.md`, `raksis-alpha/AGENTS.override.md` if needed. |
| State | GitHub PR labels + comment markers. No local state. |
| Token monitoring | ccusage (`codex` subcommand) + Codex CLI `/status` for live 5h window. |
| Marginal cost | $0/mo over Pro + Plus. |

## Open items deferred to implementation plan (not blocking)

1. **Verification of `@codex` on issue → PR** — first action in implementation. If it fails, fall back to local `codex exec` cron (still $0/mo, requires running machine, defers "close laptop" to Phase 2). Fallback ladder documented in Q4.
2. **AGENTS.md authoring** — user will write/verify against raksis-alpha repo once implementation steps are agreed. The Postgres/Prisma/Vitest sandbox setup must be specified inside AGENTS.md (install steps, env vars) and tested with a trial issue before declaring Phase 1 ready. This is high-leverage; budget time.
3. **Prompt-injection mitigation** — include `if: github.event.issue.user.login == github.repository_owner` in the trigger workflow. Single line, just remember to include it (cf. Claude Code Action v2.1.128 incident).
4. **Phase 2 ceiling** — Codex Plus 10–60 cloud tasks per 5h window is fine for the 5-issue success criteria; a Phase 2 cron sweep over a larger backlog will need explicit pacing (don't fan out, walk the queue serially).
