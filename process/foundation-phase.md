# The Foundation Phase

Run once per new service, before the recurring
[delivery process](delivery-process.md). The goal is to make incremental,
rapid implementation safe by nailing down the things that are expensive to
change later, before the first real line of business logic is written.

Organized into four phases: **Define → Design → Implement → Iterate**.
Define and Design happen on paper (specs, diagrams, decisions — no running
code). Implement makes the foundation real and deployable. Iterate hands
off into the recurring [delivery process](delivery-process.md), which
eventually feeds back into Define for the next slice of scope.

---

## 1. Define

### 1.1 High-level goal & requirements

State plainly, before anything else:

- **What** you want to build.
- **Who** the target audience is.
- **What platform** it's built on (web, mobile, CLI, embedded, etc.).

If any of these three is fuzzy, stop here — everything downstream inherits
that fuzziness.

---

## 2. Design

Everything in this phase is a decision made on paper, checked against the
others, before any component is actually built.

### 2.1 Component decomposition

Identify which of the following this service actually needs. Not every
service needs all four:

- **Frontend** — the user-facing surface.
- **Backend** — the service logic and orchestration.
- **Persistence** — where state lives (see 2.5).
- **Integration platforms** — third-party or internal systems this service
  must talk to.

Each component gets its own toolchain. **That toolchain selection is
deferred** — captured separately once discussed, in
[`practices/toolchains.md`](../practices/toolchains.md). Don't let an
undecided toolchain block the rest of this phase.

**Default to owning the full stack.** Frontend, backend, and persistence
are owned by default. Integration platforms are the one component type
that introduces someone else's dependency — take one on only when it's
mature and well-established enough to set clear expectations (a documented
contract, a real SLA, a track record). An integration without clear
expectations doesn't just add risk, it hands control of this service's own
delivery to someone else's roadmap — exactly what empowered teams (24
capabilities, #10) are supposed to avoid. Justify each integration
platform against this bar explicitly; don't reach for one out of
convenience.

**Document the components: an architecture diagram.** Once this
decomposition is settled, lay the components out in a D2 diagram — one box
per component, one line per real dependency between them, labeled with the
protocol (REST / gRPC / event stream). This is a strong D2 use case (just
boxes and connections, no branching or cycles) and it's kept current
alongside the data model and interface spec, not written once and
forgotten. See [`practices/documentation.md`](../practices/documentation.md).

**Repo organization: monorepo.** Treat every application in the monorepo
as its own distinct component, built, tested, scanned, and deployed
separately. The monorepo buys shared visibility and atomic cross-component
changes — it does not imply coupled deployment. See 3.2 for how this plays
out in CI/CD.

### 2.2 Test strategy per component

Before writing implementation code, decide — per component — how it will
be tested. Full detail (concrete tooling per layer, frontend and backend)
in [`practices/test-case-management.md`](../practices/test-case-management.md);
in short, three tiers, defined by what's real vs. faked at each boundary,
not by which tool runs them:

- **Unit** — one function/class/component; everything it calls is faked.
  Fast, deterministic, no I/O.
- **Functional** — one deployable component in full, through its own real
  public interface, with its own real local persistence; every *other*
  component and third-party dependency is faked. Proves the component does
  what it claims, independent of any neighbor's deploy status.
- **Full integration** — two or more real, deployed components, exercised
  together against the real **DEV environment** (see 3.2), with nothing
  faked. Proves the real, deployed pieces actually agree with each other —
  catches contract drift, bad config, and auth wiring that mocks hide by
  construction.

Shape the suite sizes on purpose: many functional tests (cheap, run on
every PR), a deliberately small set of integration tests (expensive,
inherently a little flaky — run post-merge against DEV, never in the PR
pipeline).

This decision feeds directly into the test-first implementation loop in
[`diagrams/agentic-loop.d2`](../diagrams/agentic-loop.d2). It also sets up
[test case management](../practices/test-case-management.md): functional
and integration test cases are written to be read and trusted by a
stakeholder, not just by CI.

### 2.3 Data model (D2Lang)

Model the entities someone actually interacts with — before any schema,
any endpoint, any storage decision. Pick the notation that fits the domain:

- **ERD** — the data is relational and largely CRUD-shaped.
- **Bounded Context** (DDD) — the system spans multiple services or
  subdomains with their own internal models.
- **Ontology** — the domain is more about relationships and meaning than
  rows and columns (knowledge graphs, highly relational concepts).

This diagram is the thing the interface spec and the persistence choice
both get checked against — it should exist before either.

For entities where history, audit, or replay matters, model them as an
event stream plus a projection rather than a single mutable box — see
[event sourcing](../practices/event-sourcing.md).

### 2.4 Interface spec

Spec the application's interfaces — primarily an API spec — before writing
real logic. Every endpoint starts by returning `NOT_IMPLEMENTED`. The
contract exists first; the implementation fills it in afterward, one slice
at a time, through the normal implementation loop.

Two things are non-negotiable here:

- **Self-documenting.** The API hosts its own documentation, and that
  documentation is autogenerated from the code (or the code from the spec)
  — never a hand-maintained doc that drifts from reality.
- **The API type decision happens here**, driven by the shape of the
  problem, not by habit:
  - **REST** when the domain is CRUD-shaped and a resource-oriented API is
    instantly recognizable to any consumer.
  - **gRPC** when the system is complex and handles real-world workloads at
    scale — the kind of system where a REST veneer would hide more than it
    reveals (Slack's own API is a good example of this shape done well).
    An event-sourced entity from 2.3 is a second signal pointing the same
    way: gRPC's streaming RPCs model a continuous event feed far better
    than REST's request/response shape.

### 2.5 Persistence selection

Choose the datastore against the data model from 2.3, not the other way
around.

- **MongoDB is the default.** Best developer experience of the common
  options, and very few workloads genuinely can't be adapted to it.
- **Neo4j** is worth reaching for when the workload is experimental or
  genuinely, heavily relational — but go in aware it's harder to
  operationalize (ops tooling, scaling, hiring, backups) than MongoDB.
- **Anything else** needs to be justified explicitly against the data
  model.

For entities modeled as an event stream in 2.3, persistence is
additive-only — append, never mutate or delete — typically as an
append-only collection in whichever store was chosen above. See
[event sourcing](../practices/event-sourcing.md).

### 2.6 Observability conventions

Fixed now, not deferred — unlike the toolchains in 2.1, observability
*conventions* are cheap to standardize before any component exists and
expensive to retrofit once components diverge. Full detail in
[`practices/observability.md`](../practices/observability.md); in short:

- Every component exports OTEL traces, metrics, and logs to a Collector.
- Every component shares the same resource attributes (`service.name`,
  `service.namespace`, `service.version`, `deployment.environment`,
  `cloud.provider`/`cloud.platform`) so signals correlate across the system.
- Span attributes and metrics follow OTel semantic conventions (RED method
  as the metrics floor); logs are structured and trace-correlated.
- Which backend renders this (Grafana stack vs. Observe) is a toolchain
  decision, deferred like the rest of 2.1 — the conventions above are not.

### 2.7 Security & authorization (OAuth / OIDC federation)

Also fixed now, not deferred. Full detail in
[`practices/security.md`](../practices/security.md); in short:

- Federate identity through OAuth 2.0 / OpenID Connect against an Identity
  Provider — never home-grown auth.
- Prefer public clients (Authorization Code + PKCE) for user-facing
  frontends, so there's no confidential secret to protect, and the user's
  own context flows through end to end.
- When one backend service calls another on the user's behalf, use token
  exchange (on-behalf-of) to carry the user's identity and scopes forward
  — never re-authenticate as "the system."
- Minimize confidential clients and the client-credentials grant; reserve
  the latter strictly for jobs with no user in the loop. A blanket
  system-wide grant is exactly the failure mode this avoids — it collapses
  every downstream authorization decision into "the service can do
  anything."
- Every component validates the token itself (signature, audience, scope)
  rather than trusting a perimeter gateway alone.
- The interface spec (2.4) specs each endpoint's required scope from day
  one, alongside its `NOT_IMPLEMENTED` stub.
- Which Identity Provider federates this is a toolchain decision, deferred
  like the rest of 2.1 — these conventions are not.

---

## 3. Implement

Where the foundation becomes real and deployable.

### 3.1 Toolchain selection

The frontend, backend, persistence, and integration toolchains deferred in
2.1 get decided here, once discussed. Recorded in
[`practices/toolchains.md`](../practices/toolchains.md).

### 3.2 CI/CD pipeline (per component)

One GitHub Actions pipeline definition, reused per component in the
monorepo — each component builds, is scanned, and deploys on its own:

1. **Build** — package the component as a Docker image.
2. **Static analysis & coverage** — Sonar scans the component, scoped to
   just that component's code; the pipeline fails the quality gate before
   anything is pushed. See
   [`practices/test-case-management.md`](../practices/test-case-management.md)
   for how coverage ties back to published, stakeholder-facing test
   results.
3. **Push** — to a private container registry.
4. **Deploy target** — Azure AKS or GCP Cloud Run, decided per component
   against its workload shape.
5. **Environments, same pipeline**: deploy to **DEV** automatically on
   every merge → run **full integration tests against DEV** (2.2) → on
   pass, promote to **QA** (manual or scheduled) → verify QA health → on
   pass, progressive rollout to **PROD**.
6. **Observability wiring** — each component's OTEL export points at the
   shared Collector from 2.6, tagged with its `deployment.environment` at
   each stage, so the same dashboards work in DEV, QA, and PROD.
7. **Security wiring** — each component validates inbound tokens against
   the Identity Provider decided in 3.1, enforcing the scopes specced in
   2.4/2.7 at every stage, not just in PROD.

Full detail of the CI/security/rollout steps within a single change is in
[`diagrams/decision-chart.d2`](../diagrams/decision-chart.d2), steps 7–13
— this section is the one-time pipeline setup those steps run inside.

### 3.3 Walking skeleton (Hello World end to end)

Get the Hello World version of every component deployed to **DEV and
PROD** as fast as possible — but only once it already carries the Hello
World level of every cross-cutting discipline established in Design and
Implement. Deploying fast and deploying disciplined aren't in tension;
this step is what proves they aren't, before anything real is built on
top:

- **Feature flags** — at least one flag, wired and flippable in both DEV
  and PROD. See [`practices/feature-flags.md`](../practices/feature-flags.md).
  A capability not started here doesn't get retrofitted later.
- **Security** — the OAuth/OIDC flow from 2.7 actually authenticates a
  real (if trivial) request end to end.
- **Testing** — the unit/functional/integration test strategy from 2.2
  runs for real, against real DEV, however trivial the thing under test.
- **Observability** — a real trace/metric/log from the Hello World request
  shows up with the conventions from 2.6, correlated end to end.
- **CI/CD** — the pipeline from 3.2 actually builds, scans, pushes, and
  promotes this component through DEV → QA → PROD, not just in theory.
- **Work management** — the walking skeleton is itself a Jira story,
  closed by a linked PR, per
  [`practices/work-management.md`](../practices/work-management.md).

This is the gate before real feature work starts. If a discipline doesn't
work at Hello World scale, it won't magically start working once real
logic and real pressure are added — prove it now, cheaply, while there's
nothing real at stake yet.

---

## 4. Iterate

Once Define, Design, and Implement are settled — including a walking
skeleton proven in both DEV and PROD — the service has a foundation: a
stated goal, known components (and repo organization), a test strategy, a
data model, a stubbed and self-documenting interface, a persistence
decision, a federated OAuth-based authorization scheme, a feature-flagging
mechanism, and a working, observable CI/CD pipeline with DEV/QA/PROD
environments.

From here, implementation proceeds through the normal
[delivery process](delivery-process.md) and
[agentic loop](../diagrams/agentic-loop.d2) — branch, implement the
smallest slice against a `NOT_IMPLEMENTED` stub, test-first, review, ship.
Feedback from that loop (customer signal, telemetry, retros) feeds back
into **Define** for the next slice of scope — the methodology is a loop,
not a one-way pipeline.
