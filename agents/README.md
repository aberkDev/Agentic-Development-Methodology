# Agents

Claude Code subagent definitions that operationalize this methodology —
each one drives a specific phase instead of leaving it to a human to
re-derive from the docs every time. Written as standard subagent files
(YAML frontmatter + a system prompt body) so they can be copied directly
into any project's `.claude/agents/` directory, or invoked from this repo
if it's checked out alongside a new service.

Each agent is self-contained: it carries the decision criteria and
defaults it needs inline, so it works even if this methodology repo isn't
present at runtime. Where it helps, it also points back to the fuller
rationale here (`practices/`, `process/`) for anyone who wants the
underlying reasoning.

## Available agents

- [`initializer.md`](initializer.md) — run once per new service, before
  anything else. Interviews the technical choices the
  [Foundation Phase](../process/foundation-phase.md) defers, writes up a
  plan, scaffolds the repo and its components, walks through the data
  model, and drives the walking skeleton through DEV, QA, and PROD.

More agents belong here as the rest of the methodology gets
operationalized (for example, a reviewer agent for the delivery process,
or a retro agent for the Iterate phase) — follow the same frontmatter +
self-contained-prompt pattern when adding one.
