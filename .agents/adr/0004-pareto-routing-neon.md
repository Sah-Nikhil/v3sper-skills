# 0004: Pareto routing with GPT-6.2, and Gemini 4 Neon for code

Date: 2026-12-05

Supersedes the model choices in [ADR 0003](./0003-model-routing.md). Its other decisions (native page fetches, reference files, delegation triggers) still stand.

## Context

A Slopalytics recheck on 2026-12-05 found GPT-6.2 Sol and GPT-6.2 Astra (released 2026-11-17) replacing GPT-6.1 Sol and GPT-6 Astra, which the data now marks deprecated. Gemini 4 Neon (2026-11-18) and Claude Fable 5.2 (2026-11-09) are new. The T3 catalog lists `gpt-6.2-sol` and `gpt-6.2-astra` under Codex and `google/gemini-4-neon` under the OpenCode provider.

The user asked to follow the cost-score Pareto line, to keep Opus 5.5 for code unless Neon is available, and to keep Codex models on review, verification, and the work they were already cleared for.

## Decision

- Changes: Gemini 4 Neon or Opus 5.5 owns each change end to end (plan, code, tests, integration, first verification), chosen per change by which plan has headroom in its 5-hour and weekly windows. High is the normal effort, medium for small edits, xhigh for the hardest work. The user authorized Neon for this, so it needs no per-task permission, and falling back to Opus needs none either.
- Architecture, planning, design direction, and final verification are a blend: for consequential decisions, the model that is not the owner critiques the plan before code starts and checks the final diff against it.
- Neon counts as available only on a subscription route: the Google AI Pro plan through the unmodified Antigravity harness (T3's Antigravity provider). An API-billed route, such as OpenCode's `google/` provider on `GEMINI_API_KEY`, does not count, and Antigravity's terms bar using its sign-in tokens in third-party tools. When Neon is unavailable, Opus does everything; Gemini 4 Hydrogen does not substitute.
- Review and research: GPT-6.2 Sol medium by default, high for hard diffs or disputed claims, low for narrow documentation lookups. GPT-6.2 Astra high for security, migration, concurrency, or data-loss risk. GPT-6.1 Sol high is the fallback when GPT-6.2 Sol is not listed.
- Terra keeps browser, desktop, and agent-written docs work. Luna and Haiku keep bounded support. Codex still needs the user's permission, asked at the time, before it takes implementation.

## Consequences

- GPT-6.2 Sol medium scores 52.7 for $0.406 a task, above GPT-6.1 Sol high (50.3 for $0.591). Sol high adds 2.2 points for 39 percent more overall cost, so the default effort drops from high to medium.
- Between the two code models, Opus 5.5 is off the overall Pareto line and keeps only a narrow coding point at high effort (0.2 above Neon medium for 35 percent more coding cost). Neon high scores 59.6 overall and 50.6 on coding for $3.74, against Opus high's 51.8 and 44.2 for $3.46, and slightly exceeds Opus xhigh on coding at two thirds of its coding cost. Neon is slower per task.
- Neon reaches a Claude session only through a bridge, so a Neon-owned change runs as an Opus parent plus a Neon child. The parent spends Claude allowance on every turn, which is why Neon is the better owner for meaningful changes when both plans have headroom.
- Claude Pro and Google AI Pro both use a 5-hour window under a weekly cap, and neither publishes numbers. A third-party measurement puts Claude Pro's weekly cap at about 12 full windows, so the weekly cap binds for daily heavy use. Google publishes nothing, so live meter readings take priority. The selection table lives in `skills/orchestration/references/capacity.md`.
- Pricing comparison (Adam Holter, 2026-11-27, $200 tiers): measured monthly allowance at API prices is $13,210 for Claude Ultra on Opus 5.5 (plus 35 percent from limit resets), $9,610 for Google AI Ultra 20x on Neon (no resets, one-user measurement), and $3,880 for ChatGPT Pro 20x on GPT-6.2 Sol (plus 58 percent). In real T3 Code turns that is 15,110, 12,540, and 7,520 a month before resets. Divided by 20 for the $20 tiers, Claude Pro gives about $660 a month (matching the separate $164-a-week measurement) and Google AI Pro about $480. Claude buys the most work per dollar; Google adds a separate pool of roughly 80 percent more turns, and Neon passes more hard coding tasks (46.2 against 36.3 percent on FrontierCode 2.0). This is why the policy uses both pools rather than choosing one, and why Codex stays on review. Full table in `capacity.md`.
- On 2026-12-05 T3's Antigravity provider listed only Gemini 4 Hydrogen, so Neon was not yet available and Opus owned every change.
- The index is a composite, not a task success rate, and it does not measure review recall, browser use, or desktop use. Evidence lives in `skills/orchestration/references/benchmarks.md`.
