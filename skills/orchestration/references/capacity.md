# Usage limits and account fallback

Read this file before choosing an account for new work, when an applicable usage window is low, or after a provider reports a usage limit. The core routing in `SKILL.md` still applies.

Treat an account as a capacity source, not as a model. Track its applicable short-window, weekly, and model-specific limits separately. A model is eligible only when the account is authenticated, permitted for the task, and has available capacity in every bucket that applies to that request. Unknown capacity is unknown, not full or exhausted.

Claude paid plans have five-hour and weekly limits shared across their product surfaces. Codex limits depend on the plan; some plans have no five-hour cap, and weekly or credit limits can differ. Read actual account status rather than hardcoding a universal reset schedule. These details can change.

Use available usage/status tools or the provider's usage dashboard. Capture remaining allowance, reset timestamps with timezone, affected scope, and observation time. Do not estimate subscription capacity from API prices or benchmark costs. Do not repeatedly poll usage or make model requests to probe a known exhausted account.

## Capacity registry

Use portable logical labels. Resolve their client profiles and credentials from the current environment; never store secrets in this file or a handoff report.

| Label | Normal role | Eligibility |
|---|---|---|
| `claude-primary` | Opus high change owner or critic, and sole owner when Neon is unavailable | Configured, authenticated, authorized account with applicable capacity. |
| `claude-backup` | Opus high continuity reserve and eligible new Opus work | Optional separately configured, authenticated, authorized account. Omit when absent. Verify its actual allowance; do not assume independent capacity. |
| `google-primary` | Gemini 4 Neon change owner or critic | Google AI Pro plan reached through the unmodified Antigravity harness (in T3, the Antigravity provider), with Neon listed and applicable capacity. API-key routes, such as OpenCode's `google/` provider on `GEMINI_API_KEY`, are not eligible. Authorized without per-task permission; when unavailable, changes go to Opus. If the same Antigravity catalog lists Claude Opus 5.5, that is extra Opus capacity on Google's separate Claude meter. |
| `codex-primary` | GPT-6.2 Sol review and research, Terra browser, desktop, and docs work, GPT-6.2 Astra for the riskiest work, Luna bounded support | Configured, authenticated, authorized account with applicable capacity. With the user's explicit permission, GPT-6.2 Sol can own fallback implementation. |

Multiple profiles using the same account do not create new allowance. Do not create accounts, purchase subscriptions, automate login challenges, or copy credentials as a side effect of this policy. Provisioning and access authorization are separate setup work. A configured account can be selected within existing authorization; missing authentication requires user action.

Where supported, Claude Code's `CLAUDE_CONFIG_DIR` provides separate client profiles. Resolve each directory at launch and confirm the actual signed-in account. Keep task policy available in each profile. Profiles isolate client state; they do not establish quota independence or transfer conversation context automatically.

Share reusable instruction assets, not live account state. A common skill source exposed through each profile's `skills` directory is appropriate. Custom agent definitions and rule files can also be shared when they contain common instructions and no profile-specific settings or secrets. Keep credentials, settings with authentication or account-specific configuration, `projects` session history/auto-memory, native backups/file history, and other mutable runtime state separate. Both profiles can work in the same actual repository; the profile's `projects` directory is not that repository. For centralized archival backups, use distinct profile-labelled destinations instead of linking the live backup directories together.

## Plan allowances on the $20 tiers

Both plans have a rolling 5-hour window and a weekly cap, and neither vendor publishes numbers. Use the figures below to judge which window binds, not to predict exact task counts. Recheck them when a plan changes; observed meters always win.

| Plan | 5-hour window | Weekly cap | Known numbers |
|---|---|---|---|
| Claude Pro ($20) | Starts at the first message; resets in full five hours later. Shared by claude.ai, Claude Code, and Desktop. Higher effort uses more tokens. | Resets at a fixed time each week assigned to the account. Applies across all models; Pro has no separate Opus cap. | None official. Third-party measurement (Wokey, 147 Pro accounts, 2026-11-23 to 11-30): about $164 of API-equivalent use per week and about $13 per full 5-hour window, so the weekly cap equals about 12 full windows (about 1.7 a day). At Opus high's benchmark cost ($3.46 a task) that is roughly 3 to 4 benchmark tasks per window and about 47 a week; real tasks vary. The $200-tier comparison below, scaled by 20, gives about $660 a month, which agrees within about 8 percent. |
| Google AI Pro ($19.99) in Antigravity | Quota refreshes every 5 hours until the weekly limit. Neon, Carbon, and Hydrogen share one Gemini meter; Claude models in Antigravity use a separate meter. Quota use scales with the work the agent does. | "Higher weekly limits" than the free tier; reset day not published. | None official. Scaling the $200-tier comparison below by 20 gives an estimate of about $480 of Neon API value a month (about $111 a week), from a single user's measurement. The Neon-to-Hydrogen drain ratio is unknown. Optional AI credit overages exist: keep them set to Never unless the user authorizes a budget. |

### $200-tier comparison (Adam Holter, 2026-11-27)

A third-party comparison of the $200 tiers (Claude Ultra on Opus 5.5, ChatGPT Pro 20x on GPT-6.2 Sol, Google AI Ultra 20x on Gemini 4 Neon) converts each plan's measured allowance into API value, then into work units. Opus and Sol rates are measured at medium confidence; the Neon rate comes from one user. "Resets" are extra allowance from vendor limit resets over the last 30 days; Google gave none.

| Monthly, $200 tier | Claude Ultra (Opus 5.5) | ChatGPT Pro 20x (GPT-6.2 Sol) | Google AI Ultra 20x (Neon) |
|---|---:|---:|---:|
| API value, before resets | $13,210 | $3,880 | $9,610 |
| API value with 30-day resets | $17,840 (+35%) | $6,150 (+58%) | $9,610 (0%) |
| AA index tasks at high effort, base + resets | 3,810 + 1,340 | 6,890 + 4,020 | 2,570 |
| FrontierCode 2.0 tasks, base + resets | 5,450 + 1,910 | 4,430 + 2,590 | 2,190 |
| FrontierCode pass rate | 36.3% | 39.7% | 46.2% |
| FrontierCode tasks solved, with resets | 2,670 | 2,790 | 1,010 |
| Real T3 Code turns, base + resets (Nov 25 to 27, 6.6M turns) | 15,110 + 5,290 | 7,520 + 4,380 | 12,540 |
| Mean cost per T3 turn and cache hit rate | $0.87, 98.3% | $0.52, 98.4% | $0.77, 95.4% |

Neon's turn cost fell from $1.05 to $0.77 between Nov 19 to 20 and Nov 25 to 27 as its cache hit rate rose from 90 to 95.4 percent; the author's Nov 20 version showed Neon at 9,140 turns. Dividing by 20 for the $20 tiers assumes each "20x" plan is exactly 20 times its base plan. On that assumption, a month of real T3 turns without resets is about 755 on Claude Pro, 625 on Google AI Pro, and 375 on ChatGPT Plus. Sources: [Nov 27 post](https://x.com/AdamHoltererer/status/2126344819156902397), [Nov 22 post](https://x.com/AdamHoltererer/status/2124537230286782649) (data is in the attached videos).

What this means for routing:

- On Claude Pro, the weekly cap binds for daily heavy use: about 12 full windows a week is less than two a day. Pace weekly use across the days left before the reset.
- Claude Pro buys the most work per $20 on API value, benchmark tasks, and real T3 turns, and gets limit resets on top. Google AI Pro adds roughly 80 percent more real T3 turns from a separate pool, and Neon solves a larger share of hard coding tasks. Use both pools; neither replaces the other.
- The Opus parent session itself spends Claude allowance on every turn. Giving a complete change to Neon saves Claude for the parent's own judgment and critique, so Neon is the better owner for meaningful changes whenever both plans have headroom.
- Google publishes no numbers, so measure: note the percent of each window a change used on each plan for the first few changes, and keep that observation in the session's durable notes. Prefer those observations to anything in this table.

## Choosing the change owner (Neon or Opus)

Read both meters before assigning a meaningful change: Claude Code's `/usage` (or T3 Usage) for Claude, and Antigravity's Settings or CLI usage view for Google. A plan is eligible when its 5-hour window has at least the conservation margin left (20 percent) and its weekly use is on pace: the share of weekly allowance left is at least the share of the week left before its reset.

| Claude Pro | Google AI Pro (Neon available) | Owner of the next change |
|---|---|---|
| Eligible | Eligible | Neon for meaningful changes; Opus for small edits it can finish inline, where a handoff costs more than it saves. |
| 5-hour window low, weekly on pace | Eligible | Neon, instead of waiting for the Claude reset. |
| Weekly behind pace or exhausted | Eligible | Neon. Keep Claude for the parent's critique and verification only. |
| Eligible | 5-hour low, weekly behind pace, or Neon not listed | Opus. |
| Neither eligible | Neither eligible | Finish the current milestone, checkpoint, and queue new changes for the earliest reset. |

The critic role (the other model's plan critique and final diff check) is short; skip it when that model's plan is below the conservation margin, and say so in one line. Switch owners only at a change boundary.

## Selecting an account for new work

Choose the required model and effort first (for a change, the owner from the table above), then select an eligible account for that provider. For Opus work, prefer `claude-primary` when it has comfortable applicable capacity. Keep existing implementation work on its current account until a safe boundary.

Assign new substantial Opus tasks to `claude-backup` before a hard stop when primary headroom is low, weekly consumption is outpacing planned work, or useful secondary capacity would otherwise reset unused. Retain the conservation margin and continuity reserve; do not alternate accounts on every message. Different plan percentages need observed task consumption for comparison and do not imply equal capacity.

In T3, read fresh per-account details from Usage, Limits or another authorized status source when available. A pooled UI display does not merge the providers' real quota buckets, and `orchestrator_capabilities` carries no allowance data. If fresh usage is unavailable, preserve account preference and the last verified state rather than claiming quota-aware routing. Do not make requests against exhausted accounts to probe them.

An existing T3 Claude thread can switch only among provider instances that share the same config directory. To continue on a different account directory, start a new child or thread and pass a handoff.

## Routing when capacity is exhausted

Neon or Opus owns each change, chosen as above. The user has authorized one switch in advance: when Neon is unavailable on a subscription route or out of allowance, the change goes to Opus, reported in one line. Any move of implementation to Codex requires the user's explicit permission for that switch, asked at the time, in every runtime. In T3, any other provider or model failure (authentication, a crashed child, an unexpected error) requires a report and the user's authorization, as T3's current instructions require. The table below describes preferred routes once a switch is authorized.

| Condition | Action |
|---|---|
| Primary Claude short-window limit reached, weekly capacity remains | Neon, when available, owns new changes. Otherwise use eligible backup Claude with Opus high. Otherwise ask the user whether to move suitable implementation to GPT-6.2 Sol medium, or wait for Claude when the task's uncertainty makes an Opus continuation preferable. |
| Primary Claude weekly limit reached | Remove that account from routing until its weekly reset. A short-window reset cannot make it eligible while the weekly bucket remains exhausted. Neon, when available, owns new changes. Otherwise try eligible backup Claude, then, with the user's permission, GPT-6.2 Sol medium or Astra high. |
| Both Claude accounts unavailable | Neon, when available, owns new changes end to end without the Opus critique; say so in one line. Codex takes research, review, test execution, and documentation. Ask the user before any coding moves to Codex. Once permitted, run coding on GPT-6.2 Sol medium (coding index 47.3 for $0.55, against Opus high's 44.2 for $3.54), high for hard tasks, and GPT-6.2 Astra high when the task is high-risk. Defer unusually uncertain implementation that needs Opus judgment. |
| Neon unavailable (not listed on a subscription route, or Google plan exhausted) | Changes go to Opus at the same effort, without the Neon critique. Report the switch in one line. Never fall back to an API-billed Neon route. |
| Codex unavailable, Claude capacity remains | Keep the change-owner rule (Neon or Opus by plan headroom) and move necessary reasoning/review to Opus high. Use Haiku medium/high for bounded support. Avoid an unnecessary same-model second review; use evidence and targeted checks. |
| Only a model-specific bucket is exhausted | Use another permitted model only if its actual applicable buckets still have capacity and its capability fits the task. |
| Every eligible subscription source is unavailable | Save a checkpoint, finish independent already-running checks where useful, and queue model-dependent work for the earliest eligible reset. Report the blocked capacity and resume route. |

Do not treat switching Astra to Luna or Opus to Haiku as an account reset. Smaller models conserve usable capacity only while the provider allows requests. Different task categories or genuinely separate buckets may remain available; verify them instead of guessing.

Keep one implementation owner. Do not ping-pong providers after each reset or message. Transfer at a safe boundary, and let the current owner finish a coherent milestone before returning to preferred routing (Neon or Opus as change owner by plan headroom).

## Conservation before a hard stop

Use 20 percent remaining in an applicable window as an initial conservation trigger, not as a provider guarantee or a prediction that a task will fit. Adjust with observed task consumption and the next reset. Reduce optional concurrency, duplicate exploration, and redundant review. Preserve the effort needed for consequential reasoning.

For weekly capacity, compare remaining allowance with planned work until the reported reset. A fresh short window does not justify draining the remaining week. Keep the backup Claude account primarily for Opus continuity instead of spending its reserve on routine support. Use Luna or Haiku for bounded tasks and Terra or Astra for support according to the routing table.

## Checkpoint and safe handoff

Update durable task state after meaningful milestones and before a foreseeable limit. Do not wait until the exhausted model must generate a long summary. A compact handoff should include the objective, acceptance criteria, decisions, repository/worktree/branch, changed files, diff state, checks and exact results, unresolved failures, next action, running process ownership, and the chosen resume source. Mark uncertainty explicitly. Do not commit or push merely to make a checkpoint.

Before transferring ownership, stop new work on the old source, reconcile in-flight edits, and cancel any pending automatic resume that could restart the old writer. Do not terminate independent useful checks solely because model capacity changed. Pass the handoff and enough raw evidence to the new owner; require it to inspect the actual files and diff before continuing. Preserve Homonid ultra prompts and max child behavior.

Claude Code can wait and automatically continue after reset in supported interactive subscription sessions; this is not the same as failover to another account or provider, and background/print runs do not offer the same wait. Cancel the pending continuation before assigning a replacement writer. Do not assume Codex or a generic launcher resumes automatically.

Use a runtime-supported wait/resume mechanism only when it is available and authorized. Otherwise return the checkpoint and reset information so a new session can resume. This policy specifies routing and recovery; it does not implement an account switcher, a scheduler, or an out-of-band supervisor that remains active after the orchestrator itself is rate-limited.

## Paid continuation and failure classification

Default paid-overage budget is zero unless the user has explicitly authorized a budget and route. Do not enable usage credits, auto-reload, paid API fallback, a plan upgrade, or a credential-based billing change automatically. If paid continuation is already enabled, inspect its budget before claiming a request will stay within included usage. If no affordable authorized route remains, checkpoint and wait.

Distinguish subscription exhaustion from a transient service rate limit, authentication failure, context exhaustion, or a tool failure. Use the provider's actual message and retry guidance. Retry transient errors within a bounded policy; do not rotate accounts for every generic HTTP 429. Mark a known exhausted source ineligible until the reported applicable reset or a verified capacity change. Report one concise failure and the selected next route; avoid retry storms.

## Sources

- [Codex pricing and usage](https://learn.chatgpt.com/docs/pricing)
- [Claude usage windows and shared allowance](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work)
- [Claude usage credits](https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans)
- [Claude profile configuration](https://code.claude.com/docs/en/env-vars)
- [Claude wait and automatic continuation](https://code.claude.com/docs/en/interactive-mode#wait-for-a-usage-limit-to-reset)
- [T3 Claude profile setup](https://github.com/pingdotgg/t3code/blob/main/docs/user/providers-claude.md)
- [T3 account usage visibility](https://github.com/pingdotgg/t3code/blob/main/docs/user/usage.md)
- [Claude Code on Pro and Max plans](https://support.claude.com/en/articles/11145838-using-claude-code-with-your-pro-or-max-plan) (dated 2026-10-30)
- [Wokey measured Claude limits](https://wokey.ai/claude-usage-limits) (third party, data 2026-11-30; a gateway vendor, so treat as an estimate)
- [Google Antigravity pricing](https://antigravity.google/pricing), [plans](https://antigravity.google/docs/plans), and [terms, clause 6](https://antigravity.google/terms) (read 2026-12-05)
