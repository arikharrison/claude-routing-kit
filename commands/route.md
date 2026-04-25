---
description: Ask which model tier to use, then delegate the task to the matching subagent
argument-hint: <task description>
---

The user wants to delegate the following task, but wants to choose the model tier first:

<task>
$ARGUMENTS
</task>

Do this in order:

1. **Do not start the task yet.** First, use the AskUserQuestion tool to ask which tier to run it on. Present these three options:
   - **quick-answer** — Haiku. Fast, cheap. For lookups, trivial edits, mechanical work.
   - **standard** — Sonnet. Balanced. For typical coding and analysis.
   - **deep-think** — Opus. Slow, careful. For hard reasoning, architecture, ambiguous problems.

2. Include a one-line recommendation in the question based on your read of the task (e.g. "I'd suggest standard"), but let the user override.

3. Once they pick, invoke the matching subagent via the Agent tool with the task description above. Pass through enough context that the subagent can act without re-reading this conversation.

4. When the subagent returns, relay its result to the user. Don't redo the work.

If `$ARGUMENTS` is empty, ask the user what they want to do before asking which tier.
