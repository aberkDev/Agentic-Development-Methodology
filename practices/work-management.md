# Work Management

All work is managed in **Jira**. Every pull request is associated with the
Jira story (or bug, or task) it implements — not referenced loosely in a
commit message as an afterthought, but actually linked, so the two systems
stay honest about each other in both directions.

## Cadence: an established pattern, not a dogma

Scrum, sprints, or whatever cadence gets adopted are a vehicle for
discipline, not a ritual performed for its own sake. Don't follow the
ceremony dogmatically — but do pick one established pattern and actually
stick to it. There are many ways to run a delivery cadence; none of them
produce results unless the team keeps to one long enough for it to work.
There are many ways to lose weight, but you don't actually lose weight
unless you stick to the plan.

## PR ↔ story traceability

- Every branch name or PR title references its Jira story/issue key.
- A PR without a linked story means either an existing story was missed,
  or the work is scope that was never actually defined. Either way, fix
  the linkage before merging — don't let it slide "just this once."
- This is what makes the value stream (24 Capabilities, #12) and the work
  board (#19) actually visible, not aspirational: a reviewer or
  stakeholder can trace from a Jira epic down to the exact commits that
  closed it, and from any commit back up to why it exists.

## Why this matters more with agents in the loop

An agent can generate a plausible-looking branch for almost anything,
fast. The Jira story is what keeps "fast" tied to "actually asked for" —
if a change doesn't trace back to a story, that's the signal to stop and
ask why it exists before merging it, not after.
