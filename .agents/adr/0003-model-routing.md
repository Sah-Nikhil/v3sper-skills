# 0003: Codex routing by value (GPT-6.1 Sol, Terra, Astra); page fetches stay native

Model choices superseded by [ADR 0004](./0004-pareto-routing-neon.md) on 2026-12-05. The page-fetch, reference-file, and delegation-trigger decisions still stand.

Date: 2026-11-07

## Context

The orchestration skill routed review, research, browser use, and PR writing to "GPT-6.1 Sol". The T3 Code model catalog on this setup does not offer GPT-6.1 Sol. It offers `gpt-6-sol` (an older model, marked deprecated in the Slopalytics data), `gpt-6.1-terra`, `gpt-6-astra`, and `gpt-6-luna`.

A question also came up about replacing Claude Code's `web-fetch` agent (a small Claude model) with Luna low, because Luna low looks cheap and fast on the Slopalytics cost and speed charts.

The skill had grown to about 5,300 words, and about half of that loaded on every session without being needed: account and quota planning, installation notes, and T3 mechanics that T3's own instructions already supply.

## Decision

- The goal is the most performance per dollar: the cheapest model and effort that clears each task's quality bar.
- Independent review and research: GPT-6.1 Sol high, with xhigh only for hard diffs or disputed claims (xhigh adds 2.1 points for 29 percent more cost). Astra high only for security, migration, concurrency, or data-loss risk. Where Sol is not listed: Terra (xhigh for routine review, high for research) and Astra high for the rest. Browser and desktop use: Terra. Agent-written docs and PR text: Terra medium. Luna stays on literal searches and exact command runs. Opus 5.5 high stays the implementation owner. Codex is a backup for implementation only, and moving implementation to Codex requires the user's explicit permission at the time.
- Opening a known URL stays on the native fetch path (Claude Code WebFetch or its `web-fetch` agent). Luna low scored 9.7 against Haiku medium's 24.6, and in a live trial on a JavaScript-rendered page it was slower and misread the URL. Tool access, not model choice, decided that task.
- T3's text generation model setting is set to `gpt-6.1-terra` at medium effort, so T3's built-in commit, PR, and branch-name writing matches the skill.
- Account, quota, benchmark, and installation detail moved to `skills/orchestration/references/`, which the agent reads only when needed. The T3 section now defers execution mechanics to T3's injected instructions.
- The standing subagent authorization stays, as set in commit c918bb4. Two triggers are narrower: research is delegated only when it needs more than two sources, and docs-only changes skip the independent review. Agent instruction files (`SKILL.md`, `AGENTS.md`, `CLAUDE.md`) are not docs-only.
- GPT-6.1 Sol leads on value, not raw score. Sol high reaches 50.2 for $0.59, about 92 percent of Astra high's 54.8 for under a fifth of the cost. Astra still scores higher at every matching effort, which is why it keeps the riskiest work. GPT-6 Sol is deprecated with no benchmark data and gets no slot.

## Consequences

- Model names in the skill are families. The agent resolves current IDs from the runtime catalog and searches for a model before assuming it is missing.
- GPT-6.1 Sol is used automatically wherever the catalog lists it. Re-run the comparison only if a new Sol or Astra release changes the ranking. Evidence lives in `references/benchmarks.md`.
- On the coding index, Opus gives slightly more score per dollar than Astra at medium and high effort, but GPT-6.1 Sol xhigh matches Opus high (44.7 against 44.2) at about a quarter of the cost. Opus stays the implementation owner by the user's stated preference. Codex takes implementation only as a backup, after the user explicitly permits that switch.
- The Intelligence Index is a composite, not a task success rate. Review, browser, and desktop rankings rest on vendor claims and harness-specific benchmarks, so confidence is medium.
