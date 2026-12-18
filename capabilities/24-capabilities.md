# The 24 Capabilities — Adapted for Agentic Software Development

Source: *Accelerate: The Science of Lean Software and DevOps* (Forsgren, Humble, Kim)
and the DORA research program's 24 Key Capabilities.

This is not a replacement for the original research. It's a re-reading of the
same 24 capabilities for teams where an AI coding agent does a large share of
the typing, and a human retains ownership of intent, risk, and "done." The
claim underneath all 24 still holds: these capabilities drive software
delivery performance *and* make the work sustainable. Agents change who types
the code. They do not change which habits produce reliable software.

See [`diagrams/capability-map.d2`](../diagrams/capability-map.d2) for the
taxonomy view of this page.

---

## Continuous Delivery

1. **Version control for all production artifacts.** Every prompt-driven
   change lands as a commit. No agent writes directly to a shared environment,
   a database, or a branch without a diff someone can read. If it isn't in
   version control, it didn't happen.
2. **Automate your deployment process.** The agent should never be the thing
   standing between "merged" and "running." Deploys are scripted, repeatable,
   and identical whether triggered by a human or a pipeline.
3. **Implement continuous integration.** Every change — agent-authored or not
   — builds and runs the full fast test suite on every push. CI is the first
   independent witness to the agent's work.
4. **Use trunk-based development.** Short-lived branches, frequent merges.
   Agents are fast; long-lived branches turn that speed into a bigger,
   scarier diff. Keep batches small enough that an agent-authored branch is
   never the oldest thing in the repo.
5. **Implement test automation.** Tests are the agent's actual spec. A change
   without a test is a change nobody — human or agent — can safely repeat or
   refactor later.
6. **Support test data management.** Agents need realistic, safe-to-use data
   to write meaningful tests against. Synthetic or masked data, provisioned on
   demand, so no agent ever touches production data to "see what happens."
7. **Shift left on security.** SAST, dependency scanning, and secret
   detection run in the agent's own feedback loop — before a human reviewer
   ever sees the diff, not as a gate bolted on at the end.
8. **Implement continuous delivery.** The system stays releasable after every
   merge. "I'll clean it up later" is not a valid state for trunk.

## Architecture

9. **Use a loosely coupled architecture.** Agents work best against small,
   well-bounded modules with clear contracts. A tightly coupled monolith
   doesn't just slow humans down — it hands an agent a blast radius it cannot
   reason about.
10. **Architect for empowered teams (and agents).** Teams — and the agents
    they direct — should be able to test, deploy, and release their own
    changes without waiting on a central gatekeeper for every decision.
    Concretely: own the full stack of delivery by default. Take on an
    external dependency only when it's mature and well-established enough
    to set clear expectations — a dependency without clear expectations
    doesn't just add risk, it hands control of the team's own delivery to
    someone else's roadmap.

## Product & Process

11. **Gather and implement customer feedback.** An agent can generate
    plausible-looking features all day; only real user signal tells you
    whether any of it was worth building.
12. **Make the flow of work visible through the value stream.** Everyone —
    human and agent — can see what's in flight, what's blocked, and where the
    work actually is, not just what's assigned. Concretely: work is managed
    in Jira, and every pull request is linked to the story it implements —
    see [`practices/work-management.md`](../practices/work-management.md).
13. **Work in small batches.** The single highest-leverage habit in this
    whole methodology. Small batches are what make agent output reviewable,
    revertible, and safe. See [`practices/fundamentals.md`](../practices/fundamentals.md).
14. **Foster and enable team experimentation.** Spikes are allowed, timeboxed,
    and explicitly thrown away. Agents are good at cheap exploration — use
    that, then discard it deliberately rather than letting throwaway code
    become load-bearing.

## Lean Management & Monitoring

15. **Have a lightweight change approval process.** Peer review replaces
    change-advisory boards. A human checkpoint on the diff, not a committee
    on the calendar.
16. **Monitor across application and infrastructure to inform business
    decisions.** Telemetry feeds back into the next Intake step, not just an
    on-call dashboard.
17. **Check system health proactively.** Don't wait for a user ticket.
    Synthetic checks and SLO alerts catch regressions — agent-caused or
    otherwise — before customers do.
18. **Improve processes and manage work with WIP limits.** Limit how many
    agent-driven changes are in flight at once. Parallelism that outpaces
    review capacity just moves the bottleneck to the human in the loop.
19. **Visualize work to monitor quality and communicate throughout the team.**
    Dashboards and boards reflect real state — including agent-authored work
    — not a fiction maintained for status meetings. The Jira board is only
    honest if the PR-to-story linkage in #12 is actually kept up; a board
    with broken linkage is a fiction with extra steps.

## Culture

20. **Support a generative (Westrum) culture.** Information flows freely,
    messengers aren't shot, failure is treated as data. This matters even
    more with agents: someone has to feel safe saying "the agent's change
    broke this" without it becoming blame.
21. **Encourage and support learning.** Every agent-assisted incident, every
    sharp review comment, every near-miss becomes a documented lesson — not
    just a closed ticket.
22. **Support and facilitate collaboration among teams.** Agents don't
    replace the conversations between frontend, backend, security, and
    product — they still need a shared spec and a shared Definition of Done.
23. **Provide resources and tools that make work meaningful.** Give people
    the tools (and the agent access) to do the deep work, and protect their
    time to do the judgment calls agents can't make.
24. **Support or embody transformational leadership.** Leaders set the
    vision, model the discipline (trunk-based dev, small batches, honest
    retros) themselves, and make it safe to slow down when the fundamentals
    are at risk.
