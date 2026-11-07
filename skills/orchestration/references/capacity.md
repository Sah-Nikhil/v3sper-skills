# Usage limits and account fallback

Read this file before choosing an account for new work, when an applicable usage window is low, or after a provider reports a usage limit. The core routing in `SKILL.md` still applies.

Treat an account as a capacity source, not as a model. Track its applicable short-window, weekly, and model-specific limits separately. A model is eligible only when the account is authenticated, permitted for the task, and has available capacity in every bucket that applies to that request. Unknown capacity is unknown, not full or exhausted.

Claude paid plans have five-hour and weekly limits shared across their product surfaces. Codex limits depend on the plan; some plans have no five-hour cap, and weekly or credit limits can differ. Read actual account status rather than hardcoding a universal reset schedule. These details can change.

Use available usage/status tools or the provider's usage dashboard. Capture remaining allowance, reset timestamps with timezone, affected scope, and observation time. Do not estimate subscription capacity from API prices or benchmark costs. Do not repeatedly poll usage or make model requests to probe a known exhausted account.

## Capacity registry

Use portable logical labels. Resolve their client profiles and credentials from the current environment; never store secrets in this file or a handoff report.

| Label | Normal role | Eligibility |
|---|---|---|
| `claude-primary` | Opus high implementation owner | Configured, authenticated, authorized account with applicable capacity. |
| `claude-backup` | Opus high continuity reserve and eligible new Opus work | Optional separately configured, authenticated, authorized account. Omit when absent. Verify its actual allowance; do not assume independent capacity. |
| `codex-primary` | GPT-6.1 Sol or Terra review and research, Astra for the riskiest work, Luna bounded support | Configured, authenticated, authorized account with applicable capacity. With the user's explicit permission, GPT-6.1 Sol high (or Astra high when Sol is not listed) can own fallback implementation. |

Multiple profiles using the same account do not create new allowance. Do not create accounts, purchase subscriptions, automate login challenges, or copy credentials as a side effect of this policy. Provisioning and access authorization are separate setup work. A configured account can be selected within existing authorization; missing authentication requires user action.

Where supported, Claude Code's `CLAUDE_CONFIG_DIR` provides separate client profiles. Resolve each directory at launch and confirm the actual signed-in account. Keep task policy available in each profile. Profiles isolate client state; they do not establish quota independence or transfer conversation context automatically.

Share reusable instruction assets, not live account state. A common skill source exposed through each profile's `skills` directory is appropriate. Custom agent definitions and rule files can also be shared when they contain common instructions and no profile-specific settings or secrets. Keep credentials, settings with authentication or account-specific configuration, `projects` session history/auto-memory, native backups/file history, and other mutable runtime state separate. Both profiles can work in the same actual repository; the profile's `projects` directory is not that repository. For centralized archival backups, use distinct profile-labelled destinations instead of linking the live backup directories together.

## Selecting an account for new work

Choose the required model and effort first, then select an eligible account. Prefer `claude-primary` when it has comfortable applicable capacity. Keep existing implementation work on its current account until a safe boundary.

Assign new substantial Opus tasks to `claude-backup` before a hard stop when primary headroom is low, weekly consumption is outpacing planned work, or useful secondary capacity would otherwise reset unused. Retain the conservation margin and continuity reserve; do not alternate accounts on every message. Different plan percentages need observed task consumption for comparison and do not imply equal capacity.

In T3, read fresh per-account details from Usage, Limits or another authorized status source when available. A pooled UI display does not merge the providers' real quota buckets, and `orchestrator_capabilities` carries no allowance data. If fresh usage is unavailable, preserve account preference and the last verified state rather than claiming quota-aware routing. Do not make requests against exhausted accounts to probe them.

An existing T3 Claude thread can switch only among provider instances that share the same config directory. To continue on a different account directory, start a new child or thread and pass a handoff.

## Routing when capacity is exhausted

Claude is the preferred implementation provider. Any move of implementation from Claude to Codex requires the user's explicit permission for that switch, asked at the time, in every runtime. In T3, any provider or model failure also requires a report and the user's authorization, as T3's current instructions require. The table below describes preferred routes once a switch is authorized.

| Condition | Action |
|---|---|
| Primary Claude short-window limit reached, weekly capacity remains | Use eligible backup Claude with Opus high. Otherwise ask the user whether to move suitable implementation to GPT-6.1 Sol high (or Astra high when Sol is not listed), or wait for Claude when the task's uncertainty makes an Opus continuation preferable. |
| Primary Claude weekly limit reached | Remove that account from routing until its weekly reset. A short-window reset cannot make it eligible while the weekly bucket remains exhausted. Try eligible backup Claude, then, with the user's permission, GPT-6.1 Sol high or Astra high. |
| Both Claude accounts unavailable | Codex takes research, review, tests, documentation, and suitable coding. Ask the user before any coding moves to Codex. Once permitted, run coding on GPT-6.1 Sol high (coding index 42.6 for $0.71, against Opus high's 44.2 for $3.54), xhigh for hard tasks, and Astra high when Sol is not listed or the task is high-risk. Defer unusually uncertain implementation that needs Opus judgment. |
| Codex unavailable, Claude capacity remains | Keep Opus on coding and move necessary reasoning/review to Opus high. Use Haiku medium/high for bounded support. Avoid an unnecessary same-model second review; use evidence and targeted checks. |
| Only a model-specific bucket is exhausted | Use another permitted model only if its actual applicable buckets still have capacity and its capability fits the task. |
| Every eligible subscription source is unavailable | Save a checkpoint, finish independent already-running checks where useful, and queue model-dependent work for the earliest eligible reset. Report the blocked capacity and resume route. |

Do not treat switching Astra to Luna or Opus to Haiku as an account reset. Smaller models conserve usable capacity only while the provider allows requests. Different task categories or genuinely separate buckets may remain available; verify them instead of guessing.

Keep one implementation owner. Do not ping-pong providers after each reset or message. Transfer at a safe boundary, and let the current owner finish a coherent milestone before returning to preferred Opus routing.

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
