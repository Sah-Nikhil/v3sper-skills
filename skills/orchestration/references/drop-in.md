# Drop-in activation

Setup notes for people installing the orchestration policy. An agent does not need this file during ordinary work.

The policy is self-contained. Attach it to a session, include it in a session template, or load it through the client's instruction mechanism. No account paths, machine-specific configuration, repository inventory, or separate Homonid installation is required.

## Repository drop-in

Copy `SKILL.md` to `orchestration.md` beside the repository's root `AGENTS.md` and `CLAUDE.md`, and copy the `references/` folder next to it. Append the following block to `AGENTS.md` without replacing its existing instructions:

```markdown
## Orchestration

At session startup, read `orchestration.md` relative to this instruction file
and apply it throughout the session. Use this project copy as the orchestration
policy. Send delegation prompts in Homonid ultra. Every subagent invokes
Homonid max, using the embedded rules when the Homonid skill is unavailable.
```

Append this block to the root `CLAUDE.md`. The import loads the file relative to the instruction file containing it:

```markdown
## Orchestration

@orchestration.md

Apply this project orchestration policy throughout the session. Send delegation
prompts in Homonid ultra. Every subagent invokes Homonid max, using the embedded
rules when the Homonid skill is unavailable.
```

If the instruction file lives in a subdirectory, adjust the relative reference to the actual location of `orchestration.md`. Do not create duplicate policy copies merely to accommodate a nested instruction file.

## Native skill discovery

Install the whole `orchestration` directory, including `references/`:

| Client | User-wide skill location | Project skill location |
|---|---|---|
| Codex | `~/.agents/skills/orchestration/SKILL.md` | `.agents/skills/orchestration/SKILL.md` |
| Claude Code | `~/.claude/skills/orchestration/SKILL.md` | `.claude/skills/orchestration/SKILL.md` |

The paths describe conventional installation layouts. Resolve the current client's actual home/profile and supported skill locations; `~` is notation, not a literal path to pass to an API. A shared directory exposed to both clients can keep one installed source, as long as the host supports it. Project copies travel with the repository; user-wide installation covers that user's projects on the current host.

For user-wide startup use, mention the installed skill in the client's global instruction file:

```text
At session startup, load and apply the installed orchestration skill.
If project instructions explicitly reference a project-local orchestration.md,
use that project copy instead. Resolve installed skills through the runtime
catalog; do not hardcode an account path. Keep the policy active for the session.
```

Keep automatic skill selection enabled. Codex permits implicit invocation by default; when supplying `agents/openai.yaml`, use:

```yaml
policy:
  allow_implicit_invocation: true
```

Claude Code permits automatic selection when `disable-model-invocation` is absent. Implicit selection makes the skill eligible; it does not guarantee that its full content loads in every session. Use the startup rule or session-template attachment for every-session loading.

Loading the policy does not change reasoning effort, install agent roles, supply unavailable models or tools, or force loading in a client that ignores its instruction files.
