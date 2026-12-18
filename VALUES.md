# Values

The beliefs underneath this methodology. When a rule in
[`practices/fundamentals.md`](practices/fundamentals.md) doesn't cover a
new situation, these are what to reason from.

1. **Trunk is sacred.** Small, reversible, always-shippable changes beat
   heroic, long-lived branches every time.

2. **Everything is automated-tested, and you know how before you build
   it.** A spec an agent can't be tested against is not yet a spec.
   Red-before-green TDD is the default, not dogma — what's non-negotiable
   is automated coverage, not the order tests and code get written.

3. **Humans own judgment; agents own typing.** Agents accelerate execution.
   Humans decide intent, acceptable risk, and what "done" means.

4. **Make work visible.** No hidden branches, no silent scope creep, no diff
   too large to actually read.

5. **Small batches beat heroics.** The smallest change that could possibly
   work — not the most impressive one.

6. **Fast feedback over big upfront plans.** Ship the next verifiable step.
   The full vision can wait for evidence that the first step was right.

7. **Reversibility over perfection.** Favor flags, canaries, and fast
   rollback over getting it exactly right on the first attempt.

8. **Shift quality and security left.** Catch it in the agent's own loop,
   not in a human's review queue or, worse, in production.

9. **Blameless and generative.** Failures are data. The retro asks what the
   process missed, never who to blame.

10. **Write down the why.** A diff shows what changed. The spec and the
    commit message are what preserve why it changed.

11. **Continuous learning.** Every incident, review comment, and retro
    feeds back into the next iteration of the process itself.

12. **Contracts before implementation.** Interfaces are specced and
    stubbed (`NOT_IMPLEMENTED`) before real logic exists, and picked for
    the shape of the problem — not out of habit.

13. **APIs document themselves.** An API hosts its own docs, generated
    from the code, never hand-maintained and left to drift from reality.

14. **Tests prove it to the stakeholder, not just the pipeline.** Test
    cases are written and published so that anyone — not just an engineer
    — can see evidence the offering works as intended.

15. **Observability is a convention, fixed early, not an afterthought.**
    Every component shares the same resource attributes, span attributes,
    and metric names from the start, so signals correlate across the whole
    system instead of needing to be reconciled after the fact.

16. **Authorization follows the user, not the system.** Prefer public
    clients and token exchange over confidential clients and
    client-credentials grants, so access stays scoped to what the actual
    person making the request is allowed to do — never a blanket grant to
    "the system" that, once trusted, can't be told apart from any user it
    claims to act for.

17. **History is a feature, not an afterthought.** For entities where it
    matters, persistence is additive-only — append events, derive state by
    replay — so the system can always answer "how did we get here," not
    just "what's true now."

18. **Own the full stack, unless the dependency has earned trust.**
    Default to owning delivery end to end. Take on an external dependency
    only when it's well-established and mature enough to set clear
    expectations — an unclear dependency doesn't just add risk, it hands
    control of the team's own delivery to someone else. This is the heart
    of empowered teams.

19. **Discipline is the method, not the ceremony.** Scrum, sprints, or
    whatever cadence is adopted aren't followed dogmatically — but once
    established, the pattern is adhered to consistently. There are many
    ways to lose weight, but you don't actually lose weight unless you
    stick to the plan.

20. **Feature flags from day one.** A flagging mechanism — any mechanism —
    exists before there's anything worth flagging. A capability you don't
    start with, you don't get to add later.

21. **Prove the walking skeleton before building on it.** Deploy the Hello
    World version of every component to DEV and PROD as fast as possible —
    but only once it already carries every cross-cutting discipline
    (flags, security, testing, observability) at Hello World scale. If a
    discipline doesn't work on nothing, it won't work under real pressure.

22. **Document the system, not just the code.** The data model, interface
    spec, and architecture diagram are first-class artifacts, written down
    and kept current — not reconstructed from memory, tribal knowledge, or
    a codebase archaeology session, by a human or an agent.
