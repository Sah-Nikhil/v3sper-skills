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

- **Research that needs more than two sources** (protocols, libraries, hosting, prior art, comparisons) → delegate to the research model in the routing table (GPT-6.1 Sol high, or Terra high when Sol is not listed). Answer a one- or two-source lookup yourself. When findings must map onto the repository, also run an Opus high repo-fit child. Write reports to a temporary research path and synthesize them yourself.
- **Meaningful code change** (multiple files, schema or migration, new module, platform boundary, security-relevant behavior) → Opus remains the implementation owner. After the first targeted verification passes, send the diff to the independent reviewer in the routing table (normally GPT-6.1 Sol high) before reporting completion. Skip the independent review for docs-only changes (README, code comments, changelogs, documentation prose). Agent instruction files such as `SKILL.md`, `AGENTS.md`, and `CLAUDE.md` change agent behavior, so they are not docs-only. Hand repeated full-suite runs and log packaging to Luna medium or Haiku medium.
- **Independent parts of one task** → split them across parallel children with distinct file ownership.
- **Broad mechanical sweeps** (call-site inventories, cross-file searches, extraction) → Luna or Haiku at low or medium.

Work without subagents only for small single-file edits, quick questions answerable from context, and conversational replies. When you skip delegation for a task that matches a trigger above, state the reason in one line. Children do not inherit this authorization to start their own teams; they follow the subagent rule above.

## Objective and settled preferences

- Optimize first-attempt correctness and completed work per subscription allowance. Avoid repeated corrections caused by weak planning, incomplete context, or weak verification.
- Favor Claude Opus 5.5 heavily. The user prefers its judgment and reports generous Claude limits. Opus owns most coding, architecture, test design, and integration.
- Codex is a backup for implementation, not a peer. Moving implementation from Claude to a Codex model requires the user's explicit permission for that switch, asked at the time, even when Claude is out of allowance. Codex review, research, and support work under the routing table need no extra permission.
- Get the most performance per dollar: for each task, pick the cheapest model and effort that clears the task's quality bar, not the highest-scoring model. Benchmark cost per task is a proxy for allowance used. Raw points per dollar always favors the smallest model, so judge value only among models good enough for the task.
- Use Codex primarily for independent review, research, verification support, PR writing, documentation, and computer use. Use cheaper models for explicit, bounded support work.
- Choose among low, medium, high, and xhigh reasoning effort by default. Honor an explicit user-requested effort when the selected runtime and model support it. Homonid max is a communication setting, not reasoning effort.
- Use high as the normal Opus coding effort. Use medium for small, fully specified edits. Reserve xhigh for difficult architecture, concurrency, synchronization, migrations, and unresolved complex bugs.
- Do not treat benchmark intelligence scores as task success percentages. A cost Pareto frontier does not establish the best model for every repository, UI, or computer-use task.

## Model routing

The table defines preferred assignments, not a claim that the runtime has configured them. Names are model families; resolve the current model ID from the runtime catalog (for example `gpt-6-astra`, `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6-luna`). Select both model and effort explicitly when the runtime permits it. Do not silently substitute an unavailable model or unsupported effort. `references/benchmarks.md` holds the dated evidence behind these choices.

GPT-6.1 Sol high is the default Codex reviewer and researcher on value. It scores 50.2 for $0.59 a task, about 92 percent of Astra high's 54.8 at under a fifth of its $3.24. Moving to Sol xhigh adds only 2.1 points for 29 percent more cost, so use xhigh only for a hard diff or a disputed claim. Keep Astra high for the riskiest diffs (security, migrations, concurrency, data loss), where the last few points matter more than cost. Search the catalog for GPT-6.1 Sol rather than assuming either way; when it is not listed, use the fallback in each row. The older `gpt-6-sol` is a different, deprecated model with no benchmark data; do not treat it as GPT-6.1 Sol or route to it.

| Work or subagent role | Preferred model | Effort | Assignment rule |
|---|---|---|---|
| Main implementation and integration owner | Claude Opus 5.5 | high | Retain ownership of the complete change and immediate verification. |
| Architecture, planning, dependency and behavior analysis | Claude Opus 5.5 | high | Use xhigh when the reasoning problem warrants it. |
| Substantial independent code component | Claude Opus 5.5 | high | Give the child distinct file ownership and explicit interfaces. |
| Small, explicit code or UI adjustment | Claude Opus 5.5 | medium | Escalate when undocumented behavior or architecture enters the task. |
| Regression-test design and edge cases | Claude Opus 5.5 | high | Keep tests coupled to the intended behavior and failure risks. |
| Independent consequential code review | GPT-6.1 Sol | high | Use xhigh for a hard diff. Use Astra high for security, migration, concurrency, or data-loss risk. When Sol is not listed, use Terra xhigh for routine diffs and Astra high for the rest. Return actionable evidence. |
| Technical research and source verification | GPT-6.1 Sol, or GPT-6.1 Terra when Sol is not listed | high | Use xhigh for disputed claims, and Astra high only when the stronger run still conflicts and the decision is consequential. Use medium for narrow authoritative-documentation lookups. Opus decides how findings affect the code. |
| PR descriptions, changelogs, routine documentation and comments | GPT-6.1 Terra | medium | Applies when an agent writes the text itself. T3's built-in commit, PR, and branch-name generation use T3's text generation model setting instead. Opus writes reasoning central to architecture. |
| Known test/build execution and log collection | GPT-6 Luna | medium | Execute exact commands and report evidence. Do not invent a fix or redefine passing. |
| Literal searches, inventories, extraction and formatting | GPT-6 Luna | low or medium | Require exact paths, identifiers, or source evidence. |
| Open a known URL and extract or summarize it | Native page fetch (Claude Code WebFetch or its `web-fetch` agent) | n/a | Do not start a cross-provider child for a single page. A page that renders its data with JavaScript needs shell or browser access and a stronger model (Terra high or Astra high), not a cheaper one. |
| Browser operations requiring judgment | GPT-6.1 Terra | medium | Use Astra high for long multi-step flows. Model capability also depends on available tools. |
| Desktop GUI or device operations | GPT-6.1 Terra | high | Use Astra high for hard, long-horizon tasks, and medium for a stable documented procedure. |
| Bounded support kept inside Claude Code | Claude Haiku 5.5 | medium or high | Medium for execution/extraction. High for bounded interpretation. |
| Novel UI design and substantive frontend implementation | Claude Opus 5.5 | high | Use Terra high for independent rendered inspection when available. |

Separate mechanical exploration from consequential analysis. Finding all call sites fits Luna medium or Haiku medium. Explaining a synchronization failure after Android process death belongs to Opus high. A read-only task can still require strong reasoning.

Keep the code author responsible for new regression tests and the first targeted verification. Delegate repeated full-suite runs, log packaging, and independent review when useful. Route ambiguous failures to GPT-6.1 Sol high (Astra high when Sol is not listed) for diagnosis or Opus high for coding decisions. Support workers return findings to the owner instead of making unassigned fixes.

## Provider and runtime boundaries

Native Claude Code children use Claude models. Native Codex children use models supported by that Codex environment. An Opus parent cannot obtain a native Astra, Terra, or Luna child merely by naming that model in Claude agent frontmatter.

Use an explicit handoff or an already configured orchestration bridge to combine the two subscriptions. A bridge launches the appropriate authenticated client, passes task/model/effort, and collects its result. Keep subscription authentication separate from paid API authentication. Do not create an API billing path to satisfy a preferred model assignment.

When running inside T3 Code with its orchestration tools available, T3 is the existing execution bridge. Use the integration below instead of building a second launcher or task manager.

If the preferred provider or model is unavailable, report the limitation briefly. Use an alternative only when the task and existing authorization allow it; in T3, that means the user authorizes the switch. For Claude-only support, Haiku can replace bounded Luna work; Opus can handle reasoning that would otherwise go to Astra or Terra. For Codex-only work, Astra high is the strongest available worker, but do not claim it fulfills an Opus assignment.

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

For a meaningful change, the normal arrangement is Opus high as owner, GPT-6.1 Sol high as an independent reviewer (Astra high for the riskiest diffs), Luna medium for repeatable checks, and Terra medium for the final PR narrative. Use Haiku for Claude-side support when a separate client handoff adds no value. Simple work does not require the entire arrangement.

## Verification and tool selection

Read the repository instructions and actual scripts before choosing commands. Prefer deterministic CLI, API, and script operations when they expose the required behavior. Use computer use for visual interaction and validation that those tools cannot establish.

Run required project checks and checks appropriate to the change. Verify changed behavior and material failure paths. Avoid tests that mirror the implementation or add no confidence. After appropriate checks pass, repeat or broaden only for new changes, failures, or unresolved concerns.

For UI work, inspect the rendered result and interaction. A passing build or mocked browser view does not establish native Windows or Android behavior. Use actual platform validation when the changed integration requires it. Keep baseline changes explicit; do not update screenshots merely to make checks green.

For research, provide authoritative sources and distinguish observations from inference. Let Opus incorporate verified findings into implementation decisions. Preserve exact citations in reports and user-facing artifacts.

## Subscription efficiency

Optimize successful completed work and rework avoided. API-dollar benchmarks do not translate directly into included subscription task counts. Context length, reasoning, tools, caching, and repeated runs affect consumption. Subagents perform additional model work and do not receive a new subscription allowance simply because they are separate agents.

Spend Opus reasoning on the implementation's decisions. Move repetitive evidence collection and packaging to bounded workers. Avoid redundant whole-repository exploration, overlapping edits, and unnecessary agents. Retain the context required for correctness.

Do not globally force every child onto Haiku or Luna. Do not use xhigh for every task. Do not enable faster or paid service modes merely because the skill is active. Inspect actual account access and limits when making a quota-dependent decision; the user's plan and remaining allowance can change.

## Usage limits and fallback

Treat an account as a capacity source, not as a model, and unknown capacity as unknown. Do not estimate subscription allowance from API prices or benchmark costs, and do not probe a known exhausted account. Before choosing an account for new work, when an applicable usage window is low, or after a provider reports a usage limit, read `references/capacity.md` for the capacity registry, conservation trigger, fallback routes, and checkpoint handoff.

## Project adaptation

Read the current project's instructions, lockfiles, scripts, CI, and relevant code. Use its package manager and actual verification commands. Do not infer a Bun, pnpm, npm, Cargo, Python, or platform-tool default from an unrelated project.

| Project characteristics | Apply these decisions |
|---|---|
| Rust/Tauri, synchronization, vaults, audio, or other platform boundaries | Opus high owns the change. Astra high independently reviews consequential platform behavior. Run the affected language and platform checks. |
| Agent launchers and process orchestration | Review process lifecycle, prompt transport, authentication, and model/effort forwarding. Passing model flags alone does not establish working cross-provider coordination. |
| Expo, React Native, or native mobile integration | Run existing automated checks and validate actual platform behavior when native integration changes. |
| Browser UI or desktop rendering | Inspect the rendered interface and interaction. Distinguish mocked platform coverage, screenshot generation, and tracked regression baselines. |
| Portals, authentication, storage, commerce, or deletion workflows | Preserve the project's access controls, data handling, approved scope, and authorization boundaries. |
| Research and experiments | Opus high critiques design and consequential decisions. GPT-6.1 Sol or Terra supports research and analysis. Keep recorded acceptance criteria and guards; a failed candidate remains unaccepted. |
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
