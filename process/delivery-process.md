# The Delivery Process

A narrated walk through
[`diagrams/decision-chart.d2`](../diagrams/decision-chart.d2) — the step by
step path a change takes, frontend or backend, from intake to full rollout.
The inner implementation loop referenced in steps 4–5 is detailed separately
in [`diagrams/agentic-loop.d2`](../diagrams/agentic-loop.d2).

## 1. Intake & Framing

Every change starts with a plain statement of the problem: what, for whom,
and why now. If you can't say this in a sentence, you're not ready to
branch. This is also where the work gets a Jira story — see
[`practices/work-management.md`](../practices/work-management.md). If
there's no story, there's nothing for the eventual PR to trace back to.

## 2. Write the spec

Acceptance criteria, explicit non-goals, and a rollback plan — written down
before any code exists. This is the document the agent is held to, and the
document the human reviewer checks the diff against later. Capability:
*gather and implement customer feedback* (#11).

**Decision point — spike needed?** If there's a real unknown (an unfamiliar
API, an unproven approach), timebox a throwaway spike to answer that one
question. The spike's code is never merged. Capability: *foster team
experimentation* (#14).

## 3. Branch from trunk

Small, named for the change, short-lived, referencing its Jira story key.
The branch should be mergeable in hours or a few days, not weeks.
Capability: *trunk-based development* (#4).

## 4. Decompose into the smallest reversible steps

Break the spec into slices that are each independently shippable and easy to
revert on their own. This is where small-batch discipline either happens or
doesn't — see [`practices/fundamentals.md`](../practices/fundamentals.md).

## 4–5. Implementation loop (frontend or backend)

Each slice runs through the same inner loop regardless of which side of the
stack it touches: write a failing test, have the agent implement the smallest
change that passes it, then run the full local check suite (lint, types,
unit, and either visual diff or contract tests). If it's not green, the loop
repeats — it does not escalate to a human yet. Capability: *test automation*
(#5).

## 5. Agent self-review

Before any human sees the diff, the agent summarizes it: what changed, the
blast radius, what tests cover it, and — just as important — what was
deliberately *not* touched. This step exists to make the human review in
step 6 faster and sharper, not to replace it.

## 6. Human review

A person checks intent match, risk, readability, and anything
security-sensitive. This is the lightweight change-approval capability (#15)
— one reviewer's judgment, not a committee. If it's not approved, the change
goes back into the implementation loop with specific feedback, not a vague
"try again."

## 7. CI pipeline

Full build, the full test suite (not just the fast subset the agent ran
locally), and security scanning (SAST, dependency, secrets). CI is the
system's independent witness — it runs the same way for every change,
agent-authored or not. Capability: *continuous integration* (#3), *shift left
on security* (#7).

## 8. Merge to trunk

Squash to one commit with a message that captures the *why*, not just the
diff. Trunk stays releasable at every commit — that's the whole point of
continuous delivery (#8). The PR's link to its Jira story is checked here
too, before merge, not left for later cleanup.

## 9–10. Deploy to staging and verify

Fully automated deploy, followed by smoke tests and synthetic checks. If
staging isn't healthy, fix forward or roll back *before* this ever reaches
production — don't let a staging problem become a production incident.

## 11. Progressive production rollout

Canary or feature-flagged rollout in stages, not a single flip to 100%.
This is what makes rollback cheap instead of catastrophic.

## 12. Observe

Metrics, logs, traces, alerts, and actual user signal — watched at each
rollout stage, not just after full rollout. Capability: *monitor
infrastructure and applications* (#16), *check system health proactively*
(#17).

## 13. Full rollout

Only once every staged increment has been healthy. If any stage wasn't,
automatic rollback or flag-off sends the change back to the implementation
loop with a concrete failure to fix, not a hunch.

## 14. Feedback loop

Customer signal, telemetry, and a retro feed directly back into the next
Intake. The process is a loop, not a pipeline with an end — each shipped
change changes what the team knows for the next one.
