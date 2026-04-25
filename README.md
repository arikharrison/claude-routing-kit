# claude-routing-kit

A Claude Code plugin that picks the right model tier (haiku / sonnet / opus) for each task. Before any new task, Claude analyzes per-tier trade-offs, recommends one, and asks you which to use — then delegates to the matching subagent.

## What's in the box

- **Three subagents** with pinned models:
  - `quick-answer` (haiku) — fast lookups, trivial edits
  - `standard` (sonnet) — typical day-to-day coding and analysis
  - `deep-think` (opus) — architectural decisions, hard debugging, ambiguous problems
- **`/route <task>`** — explicit on-demand tier picker
- **`UserPromptSubmit` hook** — auto-injects the routing protocol on every new task (skip rules baked in for follow-ups, clarifications, conversational messages)

## Install — for a teammate on their own machine

From inside Claude Code:

```
/plugin marketplace add <git-url-or-path-to-this-repo>
/plugin install claude-routing-kit
```

That's it. Restart the session and the hook fires on your next prompt.

## Install — on a shared dev server / VM

SSH in as the shared user, then run the same two slash commands inside Claude Code on that machine. The plugin lives in that user's `~/.claude/plugins/` so anyone who SSHes in as that user gets the same routing experience.

If multiple Linux users on the box should each get it, each one runs the install commands once.

## Install — local-only (no plugin / no git)

If you don't want to publish a marketplace, copy this folder into the user's plugins dir directly:

```
mkdir -p ~/.claude/plugins
cp -R claude-routing-kit ~/.claude/plugins/
```

Then in Claude Code: `/plugin install claude-routing-kit` (it'll find the local copy).

## Verify it's working

Start a new Claude Code session, send any non-trivial task. Before doing the work, Claude should:

1. State the task in one line.
2. List per-tier fit (haiku / sonnet / opus) with one-line reasons.
3. Recommend one.
4. Open an `AskUserQuestion` prompt with three options.

If it skips that flow, the hook isn't loading. Check `claude --debug` output for hook firing.

## Uninstall

```
/plugin uninstall claude-routing-kit
/plugin marketplace remove <name>
```
# claude-routing-kit
