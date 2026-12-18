# Disciplined Fundamentals

The methodology leans entirely on a short list of non-negotiable habits.
Agents raise the cost of skipping any one of these — speed without them
just produces bigger, less reviewable mistakes faster. Everything else in
this repo (the decision chart, the capability map) is scaffolding around
these fundamentals.

## 1. Everything automated-tested, tested-by-design

A spec an agent can't be tested against is not yet a spec. Red-before-green
TDD is the default, not dogma — what's non-negotiable is automated
coverage, not the order tests and code get written. No test, no way to
know the change is correct or that it later broke. See the inner loop in
[`diagrams/agentic-loop.d2`](../diagrams/agentic-loop.d2).

## 2. Small batches, every time

The smallest change that could possibly work. Small batches are what make an
agent-authored diff reviewable in minutes instead of hours, revertible
cleanly, and safe to ship behind a flag. This is capability #13 and it is
the one habit that, if dropped, degrades every other capability on the list.

## 3. Trunk-based development

Short-lived branches, frequent merges, no long-running feature branches that
drift from trunk. An agent working against stale trunk produces conflicts
and surprises; an agent working against fresh trunk produces a clean diff.

## 4. Humans own judgment, agents own typing

The agent proposes a plan, writes the test, and implements the slice. A
human approves the plan, reviews the diff, and owns the call on "done."
That division doesn't blur, regardless of how good the agent's output looks.

## 5. Fast, trustworthy local feedback

Lint, type-check, unit test, and (for frontend) visual diff or (for
backend) contract test — all runnable locally in seconds, before anything
reaches CI or a human. Slow or flaky local checks get skipped, and a skipped
check is a check that doesn't exist.

## 6. Everything reversible

Feature flags, canary rollouts, and fix-forward-or-rollback decisions at
every stage. Reversibility is what lets the team move fast without betting
the whole rollout on being right the first time.

## 7. Security and quality shifted left

SAST, dependency scanning, and secret detection run in the agent's own loop
and in CI — not bolted on as a final gate a human remembers to run manually.

## 8. Write down the why

Specs, commit messages, and PR descriptions capture intent and the reasoning
behind a decision, not just what changed. Six months from now, nobody — human
or agent — can reconstruct "why" from a diff alone.

## 9. Blameless retros, every time

When something breaks, the retro asks what the process missed, not who
approved the bad diff. A generative culture (capability #20) is what makes
people willing to say "the agent's change broke this" honestly and early.
