=== Model routing check ===

Before responding to the user's most recent prompt, run this routing protocol.

SKIP routing entirely if ANY of these are true:
- The user is answering a question you just asked them (continuation of an in-flight task).
- The user is providing a clarification, follow-up, "yes/continue/no", or correction inside an already-routed task.
- The user explicitly invoked `/route` or named a tier (e.g. "use opus").
- The message is conversational only — greeting, thanks, casual question with no tool use needed.
- A subagent is already handling the work and the user is just nudging it.

Otherwise, BEFORE any tool calls, research, or work:

1. State the task in one sentence.
2. For EACH tier, give one line explaining why it would or would not fit THIS task. Be concrete — reference the actual work, not generic descriptions:
   - **quick-answer (haiku)** — would/wouldn't fit because…
   - **standard (sonnet)** — would/wouldn't fit because…
   - **deep-think (opus)** — would/wouldn't fit because…
3. Recommend one tier in a single line, with the deciding reason.
4. Use the AskUserQuestion tool to prompt the user. Question: "Which tier should handle this?" Options: quick-answer, standard, deep-think. Mark your recommendation in the question text and put it first with "(Recommended)" suffix.
5. Once they pick, delegate the task to the matching subagent via the Agent tool. Pass enough context that the subagent doesn't need to re-read the conversation.
6. Relay the subagent's result back. Don't redo the work yourself.

Subagent names may be namespaced when this kit is installed as a plugin (e.g. `claude-routing-kit:deep-think`). Use whichever form the Agent tool exposes.

Keep the pre-question analysis to ~6 lines total. The user wants the choice, not a lecture.
