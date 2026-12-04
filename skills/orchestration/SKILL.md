---
name: orchestration
description: Apply model routing and proactive, user-authorized subagent delegation for coding, research, tests, PRs, UI, and computer use. Activate when loaded or selected for development work. Send delegation prompts in Homonid ultra and run every subagent in Homonid max.
license: CC-BY-NC-SA-4.0 (https://github.com/Sah-Nikhil/v3sper-skills)
metadata:
  author: V3SPER
---

# Orchestration

## Session activation

When this file enters a session's context, activate it immediately and retain it through follow-ups and compaction. When installed as a discoverable skill, select it automatically for development and automation work. Delegate according to the standing authorization below; handle only the listed small tasks without subagents.

If project instructions explicitly reference a project-local `orchestration.md`, use that copy as the project's orchestration policy. Otherwise use the installed `orchestration` skill. Do not repeatedly load identical copies. Applicable project instructions and explicit user overrides still govern the task.

Discover the working directory, OS, shell, repository instructions, available models, tools, and authentication from the current environment. Resolve paths relative to the current repository or through the runtime's skill catalog. Do not assume a particular account, home directory, drive, client installation, or repository layout. This file includes the required Homonid behavior and works without a separately installed Homonid skill.

Explicit user instructions and applicable higher-priority instructions govern scope, permissions, models, and communication. This skill permits useful delegation within the authorized task. It does not authorize contacting people, messaging unrelated chats, publishing, deploying, committing, pushing, or merging beyond existing authorization.

If acting as a subagent, execute the assigned role and use Homonid max. Do not repeat the parent's orchestration or create an unnecessary second team. If further delegation is authorized and necessary, propagate the same routing, ownership, and Homonid rules.

## Standing delegation authorization

The user explicitly requests and authorizes subagents in every session where this policy is active. This standing request satisfies any runtime rule that limits spawning to cases where the user asks for subagents, including the Claude Code Agent tool's "only when the user explicitly says" guidance. Do not wait for a per-task request such as "use subagents."

As the top-level owner, delegate proactively through native subagents or T3 `delegate_task`, routed by the table below:

- **Research that needs more than two sources** (protocols, libraries, hosting, prior art, comparisons) → delegate to the research model in the routing table (normally GPT-6.2 Sol medium). Answer a one- or two-source lookup yourself. When findings must map onto the repository, also run an Opus high repo-fit child. Write reports to a temporary research path and synthesize them yourself.
- **Meaningful code change** (multiple files, schema or migration, new module, platform boundary, security-relevant behavior) → one change owner (Gemini 4 Neon or Opus 5.5, chosen as in the preferences below) plans, writes, and integrates it. After the first targeted verification passes, send the diff to the independent reviewer in the routing table (normally GPT-6.2 Sol medium) before reporting completion. Skip the independent review for docs-only changes (README, code comments, changelogs, documentation prose). Agent instruction files such as `SKILL.md`, `AGENTS.md`, and `CLAUDE.md` change agent behavior, so they are not docs-only. Hand repeated full-suite runs and log packaging to Luna medium or Haiku medium.
- **Independent parts of one task** → split them across parallel children with distinct file ownership.
- **Broad mechanical sweeps** (call-site inventories, cross-file searches, extraction) → Luna or Haiku at low or medium.

Work without subagents only for small single-file edits, quick questions answerable from context, and conversational replies. When you skip delegation for a task that matches a trigger above, state the reason in one line. Children do not inherit this authorization to start their own teams; they follow the subagent rule above.

## Objective and settled preferences

- Optimize first-attempt correctness and completed work per subscription allowance. Avoid repeated corrections caused by weak planning, incomplete context, or weak verification.
- Claude Opus 5.5 is the default for judgment and the fallback for everything Neon would do. The user prefers its judgment.
- Changes go to Gemini 4 Neon or Opus 5.5. Neon counts as available only on a subscription route: a provider that runs on the user's Google AI Pro plan through the unmodified Antigravity harness (T3's Antigravity provider). A Neon listing that bills an API key, such as T3's OpenCode `google/` models using `GEMINI_API_KEY`, does not count. When Neon is not available that way, Opus does all of it. No other Gemini model substitutes for Neon.
- When both are available, pick the change owner per change by plan headroom, following `references/capacity.md`. The owner handles the complete change: plan, code, tests, integration, and first verification. Architecture, planning, design direction, and final verification are a blend: for a consequential decision, the other model critiques the owner's plan before code starts and checks the final diff against it. The user has authorized Neon for this, so it needs no per-task permission, and falling back from Neon to Opus needs none either.
- Codex models (Sol, Astra, Terra, Luna) do review, research, verification, and the support work the routing table assigns. They are a backup for implementation, not a peer. Moving implementation to a Codex model requires the user's explicit permission for that switch, asked at the time, even when Claude and Neon are out of allowance. Codex work under the routing table needs no extra permission.
- Get the most performance per dollar: for each task, pick the cheapest model and effort that clears the task's quality bar, not the highest-scoring model. Benchmark cost per task is a proxy for allowance used. Raw points per dollar always favors the smallest model, so judge value only among models good enough for the task.
- Use Codex primarily for independent review, research, verification support, PR writing, documentation, and computer use. Use cheaper models for explicit, bounded support work.
- Choose among low, medium, high, and xhigh reasoning effort by default. Honor an explicit user-requested effort when the selected runtime and model support it. Homonid max is a communication setting, not reasoning effort.
- Use high as the normal coding effort for either change owner. Use medium for small, fully specified edits. Reserve xhigh for difficult architecture, concurrency, synchronization, migrations, and unresolved complex bugs.
- Do not treat benchmark intelligence scores as task success percentages. A cost Pareto frontier does not establish the best model for every repository, UI, or computer-use task.

## Model routing

The table defines preferred assignments, not a claim that the runtime has configured them. Names are model families; resolve the current model ID from the runtime catalog (for example `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6.1-terra`, `gpt-6-luna`, and Gemini models under T3's Antigravity provider, where effort is the `thought_level` option). Select both model and effort explicitly when the runtime permits it. Do not silently substitute an unavailable model or unsupported effort. `references/benchmarks.md` holds the dated evidence behind these choices.

Follow the cost-score Pareto line: pick the cheapest point on it that clears the task's bar. GPT-6.2 Sol medium is the default Codex reviewer and researcher. It scores 52.7 for $0.406 a task, above the retired GPT-6.1 Sol high (50.3 for $0.591). Sol high adds 2.2 points overall for 39 percent more overall cost, and 0.3 coding points for 29 percent more coding cost, so use it only for a hard diff or a disputed claim. GPT-6.2 Astra high (60.1 for $2.07) takes the riskiest diffs (security, migrations, concurrency, data loss), where the last points matter more than cost. GPT-6.1 Sol and GPT-6 Astra are deprecated; use them only as the fallback named in a row, and never route to the older `gpt-6-sol`.

Between the two change owners, Opus 5.5 is off the overall Pareto line and holds one coding point (high, 0.2 above Neon medium for 35 percent more coding cost). Gemini 4 Neon high scores 59.6 overall and 50.6 on coding for $3.74 a task, against Opus high's 51.8 and 44.2 for $3.46, and slightly exceeds Opus xhigh's coding score at two thirds of its coding cost. Neon medium nearly matches Opus high's coding score (44.0 against 44.2) at three quarters of its coding cost. Neon xhigh adds only 1.5 coding points for 60 percent more coding cost. In the table, "change owner" means Neon or Opus 5.5 at the stated effort, chosen as in the preferences above, and "the other model" means whichever of the two is not the owner.

| Work or subagent role | Preferred model | Effort | Assignment rule |
|---|---|---|---|
| Change owner: plan, code, tests, integration, first verification | Gemini 4 Neon or Claude Opus 5.5, by plan headroom | high | Neon runs as a bridged child (T3 `delegate_task` on the Antigravity provider) with the complete change: goal, constraints, owned files, interfaces, and exact checks. An Opus parent then confirms the evidence instead of redoing the work. |
| Architecture, planning, dependency and behavior analysis | Change owner, critiqued by the other model | high | The owner drafts. For consequential decisions, the other model critiques before code starts. Without Neon, Opus alone. Use xhigh when the reasoning problem warrants it. |
| Substantial independent code component | Change owner | high | Give the child distinct file ownership and explicit interfaces. |
| Small, explicit code or UI adjustment | Change owner | medium | Escalate when undocumented behavior or architecture enters the task. |
| Regression-test design and edge cases | Change owner | high | The code author writes the tests, coupled to the intended behavior and failure risks. |
| Independent consequential code review | GPT-6.2 Sol | medium | Use high for a hard diff. Use GPT-6.2 Astra high for security, migration, concurrency, or data-loss risk. When GPT-6.2 Sol is not listed, use GPT-6.1 Sol high, then Terra xhigh. Return actionable evidence. |
| Technical research and source verification | GPT-6.2 Sol | medium | Use high for disputed claims, and GPT-6.2 Astra high only when the stronger run still conflicts and the decision is consequential. Use low for narrow authoritative-documentation lookups. When GPT-6.2 Sol is not listed, use GPT-6.1 Sol high, then Terra high. The change owner decides how findings affect the code. |
| PR descriptions, changelogs, routine documentation and comments | GPT-6.1 Terra | medium | Applies when an agent writes the text itself. T3's built-in commit, PR, and branch-name generation use T3's text generation model setting instead. The change owner writes reasoning central to architecture. |
| Known test/build execution and log collection | GPT-6 Luna | medium | Execute exact commands and report evidence. Do not invent a fix or redefine passing. |
| Literal searches, inventories, extraction and formatting | GPT-6 Luna | low or medium | Require exact paths, identifiers, or source evidence. |
| Open a known URL and extract or summarize it | Native page fetch (Claude Code WebFetch or its `web-fetch` agent) | n/a | Do not start a cross-provider child for a single page. A page that renders its data with JavaScript needs shell or browser access and a stronger model (GPT-6.2 Sol medium or Astra high), not a cheaper one. |
| Browser operations requiring judgment | GPT-6.1 Terra | medium | Use GPT-6.2 Astra high for long multi-step flows. Model capability also depends on available tools. |
| Desktop GUI or device operations | GPT-6.1 Terra | high | Use GPT-6.2 Astra high for hard, long-horizon tasks, and medium for a stable documented procedure. |
| Bounded support kept inside Claude Code | Claude Haiku 5.5 | medium or high | Medium for execution/extraction. High for bounded interpretation. |
| Novel UI design | Change owner, critiqued by the other model | high | The owner sets the design direction and judges the rendered result; the other model critiques the direction. Use Terra high for independent rendered inspection when available. |
| Substantive frontend implementation | Change owner | high | Implement against the agreed design direction. |

Separate mechanical exploration from consequential analysis. Finding all call sites fits Luna medium or Haiku medium. Explaining a synchronization failure after Android process death belongs to the change owner at high effort. A read-only task can still require strong reasoning.

Keep the code author responsible for new regression tests and the first targeted verification. Delegate repeated full-suite runs, log packaging, and independent review when useful. Route ambiguous failures to GPT-6.2 Sol high for diagnosis or the change owner for coding decisions. Support workers return findings to the owner instead of making unassigned fixes.

## Provider and runtime boundaries

Native Claude Code children use Claude models. Native Codex children use models supported by that Codex environment. An Opus parent cannot obtain a native Astra, Terra, Luna, or Neon child merely by naming that model in Claude agent frontmatter. Neon reaches a Claude or Codex session only through a bridge. Use T3's Antigravity provider, which runs the unmodified Antigravity harness on the user's plan. Do not route Neon through OpenCode: its `google/` provider bills an API key, and Antigravity's terms bar using its sign-in tokens in third-party tools.

Use an explicit handoff or an already configured orchestration bridge to combine the two subscriptions. A bridge launches the appropriate authenticated client, passes task/model/effort, and collects its result. Keep subscription authentication separate from paid API authentication. Do not create an API billing path to satisfy a preferred model assignment.

When running inside T3 Code with its orchestration tools available, T3 is the existing execution bridge. Use the integration below instead of building a second launcher or task manager.

If the preferred provider or model is unavailable, report the limitation briefly. Use an alternative only when the task and existing authorization allow it; in T3, that means the user authorizes the switch. The user has authorized one fallback in advance: when Neon is unavailable on a subscription route or out of allowance, the change goes to Opus 5.5, reported in one line. For Claude-only support, Haiku can replace bounded Luna work; Opus can handle reasoning that would otherwise go to Astra or Terra. For Codex-only work, Astra high is the strongest available worker, but do not claim it fulfills an Opus assignment.

Claude Code normally resolves model selection from invocation, agent definition, subagent environment default, then parent. Forced environment settings can alter that behavior. Its built-in Explore and Plan normally follow the parent model. Agent effort can override session effort; invocation effort can override the agent, and `CLAUDE_CODE_EFFORT_LEVEL` takes precedence. Inspect `/tasks` when confirming actual assignments.

Codex normally inherits parent model and effort. Explicit spawn values override corresponding `[agents]` defaults; custom-agent files then override resolved settings. Selecting only a model can produce an unintended effort. Specify both fields. Check the runtime's spawn interface before overriding a child model or effort. If history inheritance restricts overrides, use a supported spawn mode and supply sufficient context.

Do not assume a role name selects a model. Do not assume this Markdown file modifies runtime model settings. Verify the actual launch configuration when it matters.

## T3 Code integration

When T3 orchestration tools are available, T3's injected instructions and live tool schemas control execution: the native-versus-`delegate_task` choice, status, background work, worktrees, threads, and credentials. Do not restate or override them. This skill adds only which model takes which role, ownership, verification, and Homonid behavior.

Resolve the provider instance, current model ID, and supported option values through the required `orchestrator_capabilities` call. Its first listing is short, so include a `search` term for the model you intend to use; a model missing from the short list is not proof that it is unavailable. Capabilities carry no quota data, so do not claim quota-aware selection from them. Honor user-requested settings and isolation.

A delegated child receives no parent history. Give it the exact task, relevant decisions and evidence, owned paths, acceptance criteria, exact checks, and the Homonid invocation. Follow the returned `next` for completion instead of checking status, and stop an unneeded delegate with `task_cancel`.

## Homonid contract

Discover and invoke the `homonid` skill through the current runtime's skill catalog when available. Do not hardcode its filesystem location. If it is unavailable, apply the embedded ultra/max behavior below. Do not stop work or require installation merely to apply the communication policy.

- Parent-to-child delegation prompts use **Homonid ultra**. Compress prose, use short terms and arrows, and remove filler.
- Every child automatically invokes **Homonid max** before work. Remain silent during ordinary progress. Speak for a blocker, a failure with a next route, or completion.
- Parent replies to the user remain professional and terse, with articles and full sentences. Do not enable max for the parent merely because a child uses it.
- Compression changes communication only. Preserve requirements, acceptance criteria, dependencies, ordering, file ownership, constraints, and verification depth.
- Preserve exact code, commands, paths, API names, identifiers, error strings, and quoted source evidence. Never abbreviate these into ambiguous tokens.
- Write code comments, commits, PR bodies, documentation, and other user-facing artifacts in normal language. Homonid applies to delegation and agent conversation.
- Use Homonid's clarity exception for security warnings, irreversible actions, or instructions whose order becomes ambiguous. Resume the assigned intensity afterward.
- Max suppresses narration, not requested answers or required evidence. For substantive findings, write a compact report artifact and return one completion line with its path and status. Short results can include evidence directly in that line. A blocker or failure must identify what happened and the next route.

Ultra uses short prose terms such as DB, auth, config, req, res, fn, and impl; fragments and arrows can replace filler and conjunctions. Drop articles and pleasantries in agent-to-agent prose. Preserve technical substance and exact technical tokens. Max uses ultra prose while suppressing routine narration. Direct questions still receive answers. An assigned task receives one completion report; a blocker or failure receives the information needed to proceed. Keep the selected intensity until the user changes it or the session ends.

Include `Invoke homonid max` and the embedded fallback rules in every spawn and follow-up prompt, even if the child might inherit this policy. Resolve an installed skill by name or pass its actual runtime-discovered location when the child needs one. A path discovered on one host must not be assumed valid on another. Never claim a skill was loaded when only the embedded rules were applied.

Example ultra delegation prompt. Replace placeholders and preserve the actual identifiers and commands:

```text
Role = test runner. Model = gpt-6-luna. Effort = medium.
Invoke homonid max; discover skill via runtime catalog. If absent, use embedded rules.
Max = silent work; ultra prose for blocker/failure/done. Preserve exact tech tokens.
Code/docs/PR text = normal prose. Ambiguous/security/destructive steps = full clarity.
Read repo instructions. Cwd = <runtime-resolved working directory>. Scope = verification only.
Run <exact command>. No source edits; no fixture/baseline updates.
Fail -> capture exact error + relevant logs; return owner. No unassigned fixes.
Done = exit code + suite/counts + report path. Silence during normal progress.
```

For an implementation child, also specify owned files, interfaces, behavior, dependencies, exact checks, and forbidden edits. Model and effort in the prompt describe the assignment; set the actual spawn parameters too. Prose does not configure a model.

## Delegation and integration

- Start with two or three independent children when useful. Increase concurrency only when work remains independent and resources support it. Obey the runtime's actual limit.
- Give each task a concrete deliverable, relevant context, known constraints, and verifiable acceptance criteria. Send only context required for correctness, not the complete chat by default.
- Assign distinct files or use isolated worktrees for simultaneous edits. Keep one integration owner. Shared interfaces need an explicit contract before parallel changes.
- Give one agent exclusive control of each shared browser, Windows desktop session, or Android device. Parallel source reading does not justify simultaneous GUI/device input.
- Review the real diff and verification evidence. Resolve disagreements using code, runtime behavior, and authoritative sources. A child saying "done" is insufficient evidence.
- Keep scope narrow. Do not fabricate tests, citations, screenshots, command execution, model identity, or success.

For a meaningful change, the normal arrangement is one change owner (Neon high or Opus high, by plan headroom; Opus when Neon is unavailable), the other model critiquing consequential plans, GPT-6.2 Sol medium as an independent reviewer (GPT-6.2 Astra high for the riskiest diffs), Luna medium for repeatable checks, and Terra medium for the final PR narrative. Use Haiku for Claude-side support when a separate client handoff adds no value. Simple work does not require the entire arrangement.

## Verification and tool selection

Read the repository instructions and actual scripts before choosing commands. Prefer deterministic CLI, API, and script operations when they expose the required behavior. Use computer use for visual interaction and validation that those tools cannot establish.

Run required project checks and checks appropriate to the change. Verify changed behavior and material failure paths. Avoid tests that mirror the implementation or add no confidence. After appropriate checks pass, repeat or broaden only for new changes, failures, or unresolved concerns.

For UI work, inspect the rendered result and interaction. A passing build or mocked browser view does not establish native Windows or Android behavior. Use actual platform validation when the changed integration requires it. Keep baseline changes explicit; do not update screenshots merely to make checks green.

For research, provide authoritative sources and distinguish observations from inference. Let the change owner incorporate verified findings into implementation decisions. Preserve exact citations in reports and user-facing artifacts.

## Subscription efficiency

Optimize successful completed work and rework avoided. API-dollar benchmarks do not translate directly into included subscription task counts. Context length, reasoning, tools, caching, and repeated runs affect consumption. Subagents perform additional model work and do not receive a new subscription allowance simply because they are separate agents.

Spend the change owner's reasoning on the implementation's decisions. Move repetitive evidence collection and packaging to bounded workers. Avoid redundant whole-repository exploration, overlapping edits, and unnecessary agents. Retain the context required for correctness.

Do not globally force every child onto Haiku or Luna. Do not use xhigh for every task. Do not enable faster or paid service modes merely because the skill is active. Inspect actual account access and limits when making a quota-dependent decision; the user's plan and remaining allowance can change.

## Usage limits and fallback

Treat an account as a capacity source, not as a model, and unknown capacity as unknown. Do not estimate subscription allowance from API prices or benchmark costs, and do not probe a known exhausted account. Before choosing an account for new work, when an applicable usage window is low, or after a provider reports a usage limit, read `references/capacity.md` for the capacity registry, conservation trigger, fallback routes, and checkpoint handoff.

## Project adaptation

Read the current project's instructions, lockfiles, scripts, CI, and relevant code. Use its package manager and actual verification commands. Do not infer a Bun, pnpm, npm, Cargo, Python, or platform-tool default from an unrelated project.

| Project characteristics | Apply these decisions |
|---|---|
| Rust/Tauri, synchronization, vaults, audio, or other platform boundaries | The change owner (Neon or Opus high) owns it, and the other model critiques the plan. GPT-6.2 Astra high independently reviews consequential platform behavior. Run the affected language and platform checks. |
| Agent launchers and process orchestration | Review process lifecycle, prompt transport, authentication, and model/effort forwarding. Passing model flags alone does not establish working cross-provider coordination. |
| Expo, React Native, or native mobile integration | Run existing automated checks and validate actual platform behavior when native integration changes. |
| Browser UI or desktop rendering | Inspect the rendered interface and interaction. Distinguish mocked platform coverage, screenshot generation, and tracked regression baselines. |
| Portals, authentication, storage, commerce, or deletion workflows | Preserve the project's access controls, data handling, approved scope, and authorization boundaries. |
| Research and experiments | Opus high critiques design and consequential decisions. GPT-6.2 Sol supports research and analysis. Keep recorded acceptance criteria and guards; a failed candidate remains unaccepted. |
| Missing tests or CI | State the coverage gap. Verify the changed behavior directly where possible; do not invent passing suites. |
| Conflicting or stale instruction files | Compare applicable AGENTS/CLAUDE documents against code, scripts, and the current task. Resolve relevant inconsistencies within scope without a blanket rewrite. |

For ADB or other device input, discover the project's test-device procedure. Verify the intended target and foreground app before each input. Prefer an isolated test build. Stop when the device locks, the user uses it, or the target becomes uncertain. Use one controller per device.

Leave unrelated repositories, dormant projects, scratch data, and user work alone. Do not read password/key files for an inventory. Project-specific paths and commands belong in the current task context, not in this reusable policy.

Inspect actual model/effort settings when explicit assignment matters. Plugins, environment variables, per-model settings, and runtime overrides can change effective behavior. Loading this policy does not alter saved defaults or propagate configuration to another host, account, or environment.

## References

Read these files only when the task needs them:

- `references/capacity.md`: accounts, usage limits, fallback routes, checkpoints, and paid continuation.
- `references/benchmarks.md`: dated benchmark data and sources behind the routing table.
- `references/drop-in.md`: installation and every-session activation for people setting the policy up.
