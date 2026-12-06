# Agent models

Which model each agent runs on, and where that is configured for OpenCode and for Claude Code. The agents in [`agents/`](../../agents/) are shared by both tools. The tools pin a model in incompatible ways, so each one gets the pin in its own config and the agent files stay neutral.

Checked against OpenCode v2.4.5 and Claude Code v2.1.336.

## Table of contents

- [The rules](#the-rules)
- [Which agent runs on which model](#which-agent-runs-on-which-model)
- [Why the pin cannot live in one file](#why-the-pin-cannot-live-in-one-file)
- [OpenCode: pin in `opencode.jsonc`](#opencode-pin-in-opencodejsonc)
- [Claude Code: pin in the agent file](#claude-code-pin-in-the-agent-file)
- [The same restriction in both tools](#the-same-restriction-in-both-tools)
- [Add or change an agent](#add-or-change-an-agent)
- [Gotchas](#gotchas)
- [Verified against](#verified-against)

## The rules

1. **Judgment moves up, execution moves down.** The main thread, which orchestrates, runs on the strongest model. Subagents run on cheaper ones. The cheaper the subagent, the more decision-complete the orchestrator's prompt has to be: a cheap model executes decisions well and guesses badly.
2. **One tier per agent, the same in every tool.** An agent file says what its job is. Each tool maps that job to one of its own models. No model is named at the top level of `agents/*.md` or in the [orchestrating-ts-agents](../../skills/orchestrating-ts-agents/) skill.
3. **The reviewer is not downgraded.** A weak reviewer costs more than it saves: false positives send the implementer off to "fix" working code, and misses give false confidence.
4. **Cheap agents are made safe by config, not prose.** Permissions make "read-only", "no spawning" and "no prompting the user" enforceable. A step cap ends a runaway in a report. A real command (typecheck, tests) is what proves the work.
5. **A subagent never prompts the user.** It decides and records the decision, or it stops and ends its report with "Questions for the orchestrator". Only the orchestrator talks to the user.
6. **Add permission denies only.** OpenCode appends an agent's own rules after the global ones, and the last matching rule wins. An allow rule inside an agent can therefore out-rank the global secret denies.
7. **One source file per agent.** Tool-specific settings live in the tool's config or in the agent's `claude:` block, never as a top-level `model:` in the shared file.

## Which agent runs on which model

Three tiers: **reasoning** is the strongest model, **execution** the mid-tier one and **mechanical** the fast one.

| Agent | Tier | OpenCode | Claude Code | Enforced by config |
|-------|------|----------|-------------|--------------------|
| Orchestrator (the main thread running the skill) | Reasoning | `zai-coding-plan/glm-5.4` | `opus` | Nothing to enforce: it is the main thread |
| [`ts-reviewer`](../../agents/ts-reviewer.md) | Reasoning | `zai-coding-plan/glm-5.4` | `opus` | Cannot edit, spawn, or prompt the user |
| [`ts-implementer`](../../agents/ts-implementer.md) | Execution | `zai-coding-plan/glm-5.3` | `sonnet` | Cannot spawn or prompt the user |
| [`ts-tester`](../../agents/ts-tester.md) | Execution | `zai-coding-plan/glm-5.3` | `sonnet` | Cannot spawn or prompt the user |
| [`code-explorer`](../../agents/code-explorer.md) | Execution | `zai-coding-plan/glm-5.3` | `sonnet` | Cannot edit, spawn, or prompt the user |
| [`code-clerk`](../../agents/code-clerk.md) | Mechanical | `zai-coding-plan/glm-5.3-flash` | `haiku` | Cannot spawn or prompt the user, no MCP tools in Claude Code, capped at 40 steps |
| Built-in `explore` / `Explore` (quick lookup) | Mechanical | `zai-coding-plan/glm-5.3-flash` | The main conversation's model | Built-in behavior |

- The OpenCode column shows the catalog IDs of our provider. Substitute your own and keep the tiers.
- The Claude Code column uses the aliases `opus`, `sonnet` and `haiku`, which move to the newest version over time. Use a full model ID, such as `claude-opus-5-5`, to pin an exact version.
- Claude Code's built-in `Explore` is not pinned, so quick lookups run on the main conversation's model there. A user subagent named `Explore` with `model: haiku` would replace it, but it needs its own prompt because the override does not keep the built-in one. We have not done that.
- [`ts-planner`](../../agents/ts-planner.md) is the one agent not yet on this scheme. Its file still has a top-level `model: opus`, so Claude Code runs it on Opus and OpenCode skips the file.

## Why the pin cannot live in one file

Claude Code reads a subagent's model from the top-level `model` field of the agent file's frontmatter. It accepts an alias (`sonnet`, `opus`, `haiku`, `fable`), a full model ID or `inherit`. OpenCode reads `model` from the same place, but only in the form `provider/model`, and it skips the whole file when the value does not match. So `model: sonnet` pins the agent in Claude Code and removes it from OpenCode, with no error in the session. The only trace is a warning in the log:

```
agent file skipped ... reason=frontmatter issue="Expected a string matching the RegExp ^[^/#]+\/[^#]+(?:#[^#]+)?$ at [\"model\"]"
```

OpenCode's own way to pin a model, the `agents` block in `opencode.jsonc`, is a file Claude Code never reads.

The setup keeps the agent file neutral and gives each tool the pin in the form it accepts:

- **OpenCode** gets `agents.<id>.model` in `opencode.jsonc`.
- **Claude Code** gets the `model` field of the agent file's frontmatter. The shared file carries it inside a nested `claude:` block, which OpenCode ignores, and an install step flattens that block for the copy Claude Code reads.

```mermaid
flowchart LR
    A["agents/name.md<br/>name, description, mode<br/>claude: block"]
    C["opencode.jsonc<br/>agents.name.model<br/>permissions"]
    D["~/.claude/agents/name.md<br/>model, disallowedTools, maxTurns"]
    E["~/.claude/settings.json<br/>CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH"]

    A -->|read as is| OC["OpenCode"]
    C --> OC
    A -->|install step flattens the claude block| D
    D --> CC["Claude Code"]
    E --> CC
```

## OpenCode: pin in `opencode.jsonc`

**Where.** The `agents` block of `opencode.jsonc`, the global one being `~/.config/opencode/opencode.jsonc`. Each entry is keyed by the agent's `name`.

Ours:

```jsonc
{
  // The default session model, which is also the orchestrator's. Written as an
  // exact catalog ID, because anything else is skipped.
  "model": "zai-coding-plan/glm-5.4",
  // In V2 this only picks the model of the built-in title agent.
  "small_model": "zai-coding-plan/glm-5.3-flash",
  // One model per agent, so subagents stop inheriting the session model.
  "agents": {
    "ts-reviewer": {
      "model": "zai-coding-plan/glm-5.4",
      "permissions": [
        { "action": "edit", "resource": "*", "effect": "deny" },
        { "action": "question", "resource": "*", "effect": "deny" },
        { "action": "subagent", "resource": "*", "effect": "deny" }
      ]
    },
    "code-explorer": {
      "model": "zai-coding-plan/glm-5.3",
      "permissions": [
        { "action": "edit", "resource": "*", "effect": "deny" },
        { "action": "question", "resource": "*", "effect": "deny" },
        { "action": "subagent", "resource": "*", "effect": "deny" }
      ]
    },
    "ts-implementer": {
      "model": "zai-coding-plan/glm-5.3",
      "permissions": [
        { "action": "question", "resource": "*", "effect": "deny" },
        { "action": "subagent", "resource": "*", "effect": "deny" }
      ]
    },
    "ts-tester": {
      "model": "zai-coding-plan/glm-5.3",
      "permissions": [
        { "action": "question", "resource": "*", "effect": "deny" },
        { "action": "subagent", "resource": "*", "effect": "deny" }
      ]
    },
    "code-clerk": {
      "model": "zai-coding-plan/glm-5.3-flash",
      "steps": 40,
      "permissions": [
        { "action": "question", "resource": "*", "effect": "deny" },
        { "action": "subagent", "resource": "*", "effect": "deny" }
      ]
    },
    "explore": { "model": "zai-coding-plan/glm-5.3-flash" }
  }
}
```

What each part does:

- **`model`** is an exact catalog ID, `provider/model`, optionally followed by `#variant`. The ID is case-sensitive.
- **`permissions`** holds deny rules only. They make the promises in the agent files enforceable: `edit` denied makes "never edits" true for the two read-only agents, and `question` and `subagent` denied make "only the orchestrator talks to the user" and "you cannot spawn other agents" true for all of them.
- **`steps`** bounds the clerk. On its final step OpenCode removes the tools and asks for a text summary, so a runaway ends in a report instead of a loop.
- **`explore`** overrides the built-in agent with that ID, so quick lookups stop running on the session model.

**Install step.** Put the `agents` block into `opencode.jsonc` and make the agent files reachable as `~/.config/opencode/agents/` or `.opencode/agents/`. OpenCode reads them unchanged, so that folder can be a symlink to the `agents/` folder of a clone:

```bash
mkdir -p ~/.config/opencode
ln -s /path/to/claude-skills/agents ~/.config/opencode/agents
```

Run `ln` only while that path does not exist yet. Pointed at an existing folder, it would create the link inside it.

**Precedence**, strongest first:

1. `model` in the agent file's frontmatter.
2. `agents.<id>.model` in `opencode.jsonc`.
3. The session model, inherited when neither is set.

The third line is why every agent needs a pin. An unpinned agent runs on whatever model the session uses, and it follows every change of that model.

**The root `model`** is the default session model and so the orchestrator's. Write it as an exact catalog ID. A bare or differently cased name is skipped, and OpenCode falls back to the newest model in the catalog. `small_model` does not make exploring cheaper: in V2 it only picks the model of the hidden `title` agent.

**Reload.** Run `/reload` in every open session after editing the config or an agent file, or restart. Where `opencode.jsonc` is a symlink to a file in another folder, saving that file does not trigger OpenCode's config watcher, so the reload never happens on its own.

**Verify.**

```bash
opencode api get "/api/agent/ts-reviewer?location[directory]=$PWD"
```

The `model` field of the response is the pin, for example `{"id":"glm-5.4","providerID":"zai-coding-plan"}`. An agent with no `model` field inherits the session model. `Agent not found` means the agent was not loaded at all, for example because its file was skipped; look for `agent file skipped` in the log under `~/.local/share/opencode/log/`.

## Claude Code: pin in the agent file

**Where.** The top-level `model` field of the agent file's frontmatter. Claude Code has no per-agent setting in `settings.json`, so unlike OpenCode this pin can only live in the agent files.

**The `claude:` block.** Each agent file on this scheme keeps its Claude Code settings in a nested `claude:` block of its frontmatter. Keep the block to `model`, `disallowedTools` and `maxTurns`:

| Agent | `model` | Other keys in the block |
|-------|---------|-------------------------|
| `ts-reviewer` | `opus` | `disallowedTools: Write, Edit, NotebookEdit` |
| `code-explorer` | `sonnet` | `disallowedTools: Write, Edit, NotebookEdit` |
| `ts-implementer` | `sonnet` | none |
| `ts-tester` | `sonnet` | none |
| `code-clerk` | `haiku` | `disallowedTools: mcp__*`, `maxTurns: 40` |

This is `ts-reviewer` as OpenCode reads it and as Claude Code reads it (the description is shortened here):

```yaml
# source: agents/ts-reviewer.md
---
name: ts-reviewer
description: Skeptical read-only reviewer for TypeScript diffs and existing code ...
mode: subagent
claude:
  model: opus
  disallowedTools: Write, Edit, NotebookEdit
---
```

```yaml
# rendered: ~/.claude/agents/ts-reviewer.md
---
name: ts-reviewer
description: Skeptical read-only reviewer for TypeScript diffs and existing code ...
mode: subagent
model: opus
disallowedTools: Write, Edit, NotebookEdit
---
```

`mode: subagent` is there for OpenCode: it keeps the agent out of the list of main agents, so the agent can only be spawned. Claude Code ignores the field, like every field it does not recognize.

**Install step.** Claude Code reads a copy. This filter walks the frontmatter only, drops the `claude:` line and dedents the two-space-indented lines under it; any other line ends the block. A file without the block comes out unchanged.

```bash
render_agent() {
  awk '
    $0 == "---" { dashes++ }
    dashes < 2 && $0 == "claude:" { inside = 1; next }
    dashes < 2 && inside && /^  / { sub(/^  /, ""); print; next }
    { inside = 0; print }
  ' "$1"
}

dest=~/.claude/agents     # use .claude/agents to install into one project only
mkdir -p "$dest"
for source in agents/*.md; do
  render_agent "$source" > "$dest/$(basename "$source")"
done
```

Run it from a clone of this repository. Without a clone, download the agent file from GitHub and pass it through the same filter.

A plain copy is not enough. With the block still nested, Claude Code ignores it: the agent loads, but unpinned and without its tool restrictions. Re-run the loop after editing an agent file. Claude Code picks up the new copy within seconds, with no restart.

We run the loop from a small install script that also links the folder for OpenCode and warns about an agent file without a `claude:` block.

**Precedence**, strongest first:

1. A `model` passed on the call.
2. `model` in the agent file.
3. `CLAUDE_CODE_SUBAGENT_MODEL`.
4. The main conversation's model.

Leave `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` unset. While it is on, Claude Code ignores the `model` field of every agent, which undoes all the pins. `CLAUDE_CODE_SUBAGENT_MODEL` on its own is safe and acts as a net for unpinned agents: they get that model instead of the main conversation's. We leave it unset as well, because every agent here is pinned.

**Aliases.** `opus`, `sonnet` and `haiku` follow the newest version over time. `opus` has one special case: when the main conversation already runs an Opus model, a subagent with `model: opus` runs on that same version, and when Claude Code cannot tell which family the main conversation's model belongs to (only possible with `opus` on a provider other than the Anthropic API), the subagent follows the main conversation's model.

**Settings in `~/.claude/settings.json`:**

```json
{
  "env": {
    "CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH": "1"
  },
  "model": "opus"
}
```

- `"model": "opus"` is the main conversation's model, so it sets the orchestrator's tier. Nothing else is needed for the orchestrator.
- `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=1` turns nesting off. Without it, Claude Code lets subagents spawn subagents up to three layers deep, which contradicts what the agent files and the skill say. To keep nesting for other work and stop it for one agent, put `Agent` in that agent's `disallowedTools` instead.
- No prompting the user needs no setting: Claude Code removes `AskUserQuestion` from every subagent.

**Verify.**

- `/tasks` while a subagent runs shows the model on its row.
- `claude plugin validate ~/.claude/agents` checks that every file's frontmatter parses. A copy whose `claude:` block is still nested passes too, because the frontmatter parses either way, so this is not the check that confirms the pin.
- `grep -L '^model:' ~/.claude/agents/*.md` prints the files without a top-level `model` line. It should print nothing.

## The same restriction in both tools

| Concern | OpenCode | Claude Code |
|---------|----------|-------------|
| Pin one agent's model | `agents.<id>.model` in `opencode.jsonc` | `model` in the agent file |
| Read-only agent | `{ "action": "edit", "resource": "*", "effect": "deny" }` | `disallowedTools: Write, Edit, NotebookEdit` |
| No spawning | `{ "action": "subagent", "resource": "*", "effect": "deny" }` (the default depth is already one) | `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=1`, or `Agent` in `disallowedTools` |
| No prompting the user | `{ "action": "question", "resource": "*", "effect": "deny" }` | Built in |
| Bound a cheap agent | `steps: 40` | `maxTurns: 40` |
| Keep MCP tools from the clerk | Not restricted | `disallowedTools: mcp__*` |
| Check what a subagent runs on | `opencode api get "/api/agent/<id>?location[directory]=..."` | `/tasks` while it runs |

Read-only means the editing tools are denied. Shell stays available in both tools, subject to the global permission rules, so it is not a guarantee against every possible write.

## Add or change an agent

1. Create or edit `agents/<name>.md`: `name`, `description`, `mode: subagent` and a `claude:` block in the frontmatter, a "When you are unsure" section and a "Return" section in the body.
2. Add its OpenCode pin to the `agents` block of `opencode.jsonc`, keyed by the same `name`, with deny rules only.
3. Render the Claude Code copies again with the loop above.
4. Run `/reload` in every open OpenCode session.
5. Verify in both tools, then update the table on this page and the agent's tier in the [orchestrating-ts-agents](../../skills/orchestrating-ts-agents/SKILL.md) skill.

## Gotchas

Each of these has happened here.

- `model: sonnet` in a shared agent file: OpenCode skips the whole file and the agent disappears.
- A root `model` without the provider, or with another case: OpenCode silently uses the newest model instead.
- `small_model` does not make exploring cheaper. It only picks the `title` agent's model.
- An unpinned agent inherits the session model, so an autonomous run started on a small local model ran every subagent on it.
- A model that the provider's catalog does not list answers "Model unavailable". Define it under the provider's `models` first.
- A plain copy of an agent file into `~/.claude/agents/`: the agent loads, but unpinned and without its tool restrictions, because the `claude:` block is still nested.

## Verified against

- **OpenCode v2.4.5.** An agent file with `model: sonnet` is skipped. A pin in `opencode.jsonc` applies to an agent file that has no model and overrides a built-in agent. A `model` in the agent file beats the pin in `opencode.jsonc`. The `claude:` block is ignored. Every pin in the table resolves as listed.
- **Claude Code v2.1.336.** The rendered files pass `claude plugin validate`, and Claude Code itself reports that `opus`, `sonnet` and `haiku` resolve to `claude-opus-5-5`, `claude-sonnet-5-5` and `claude-haiku-5-5` on the Anthropic API. No subagent has been run in Claude Code yet to confirm its model with `/tasks`.
- **Not benchmarked.** The tiers are judgments based on what each agent's prompt demands. If the reviewer keeps finding blockers in the implementer's output, move the implementer up a tier before blaming the prompt.
