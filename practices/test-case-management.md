# Test Case Management

Test cases are a stakeholder-facing artifact, not just a CI gate. The goal
is that anyone — not just an engineer — can look at the test suite and its
results and be convinced the offering works as intended.

## The three tiers

"Functional" and "integration" are only useful terms if they're defined by
**what's real vs. faked at each boundary**, not by which tool happens to
run them. Defined that way, each tier answers a genuinely different
question, which is the whole justification for keeping them separate
suites instead of collapsing them into one:

| Tier | Scope | What's real | What's faked |
|---|---|---|---|
| **Unit** | One function/class/component | Nothing outside it | Everything it calls |
| **Functional** | One deployable component, through its real public interface (UI or API) | The component itself, in-process; its own persistence (ephemeral/local) | Every *other* component and third-party dependency |
| **Full integration** | Two or more real, deployed components | Everything — real network calls, real DEV persistence, real IdP, real queues | Nothing (or only an external third party's sandbox) |

- **Functional** answers "does this component do what it claims?" — fast,
  deterministic, runs on every PR, independent of any other component's
  deploy status.
- **Full integration** answers "do the real, deployed pieces actually agree
  with each other?" — it catches contract drift, bad config, and
  auth/network wiring problems that mocks hide by construction, precisely
  because nothing is mocked.

Shape the suite sizes on purpose: many functional tests (cheap, run
pre-merge), a deliberately small set of integration tests (expensive and
inherently a little flaky — reserve them for what only a real environment
can prove, run post-merge against DEV).

### Frontend functional testing (React + TypeScript)

- **React Testing Library + Jest/Vitest** — render the real component tree
  and interact with it the way a user would (`getByRole`, `getByLabelText`),
  asserting on rendered output, not internals.
- **MSW (Mock Service Worker)** to fake the backend at the network layer —
  it intercepts real `fetch`/`axios` calls with realistic fixtures. The
  component's own networking code runs for real; only what's on the other
  end of the wire is faked.
- **jest-axe** piggybacked on the same renders for accessibility assertions
  — shifts a11y left for free.
- For flows spanning multiple components/routes without a real backend:
  **Playwright or Cypress** against a locally-served build, still backed by
  MSW. Still "functional," not "integration" — nothing crosses a real
  network boundary to another deployed component.

### Backend functional testing

- Boot the **real server process** (HTTP or gRPC) in-process or in a
  throwaway container and call it through its actual public interface —
  **supertest** for HTTP, a generated client against an in-process server
  for gRPC.
- Use **Testcontainers** for persistence (a real, ephemeral MongoDB), not a
  mocked DB layer — mocking the database hides exactly the bugs (bad
  queries, wrong index assumptions) this tier exists to catch.
- Fake only genuine external dependencies (a payment gateway, another
  team's service) with a stub server — **WireMock**, or **Prism** generated
  straight from that dependency's OpenAPI spec.
- Layer **contract tests** here too (Pact, or schema-validating responses
  against the component's own OpenAPI/proto spec) — the natural place to
  confirm a `NOT_IMPLEMENTED` stub (see
  [`process/foundation-phase.md#24-interface-spec`](../process/foundation-phase.md#24-interface-spec))
  graduated correctly and still matches its published contract.

### Full integration testing

Run **post-merge, against DEV**, after a real deploy — never in the PR
pipeline. Scope it to what only a real environment can prove:

- An auth token actually issued by the real IdP propagates through the
  real gateway into the real backend.
- A feature flag actually gates behavior at runtime, not just in a mocked
  SDK.
- An event written by one service is actually consumed by another
  service's real queue/projection.
- A handful of critical end-user journeys, end to end —
  **Playwright/Cypress** against the live DEV frontend and backend, or a
  thin **Postman/Newman** (or TypeScript) suite for cross-service API
  journeys.

Tag these distinctly (e.g. `@integration`) so CI only runs them
post-merge-to-DEV, keeping the PR loop fast. Because these tests exercise
the real system end to end, they're also the strongest candidate for the
published, stakeholder-facing artifact described below.

## Traceability

Every test case traces back to an acceptance criterion from the spec
written in the [Foundation Phase's Define step](../process/foundation-phase.md).
If a test case can't be traced to a stated requirement, either the
requirement was missed in Define, or the test case is testing something
nobody asked for.

## Written for a stakeholder, not just a machine

Prefer a form a non-engineer can read without reading code:

- **Given / When / This** (Gherkin/BDD style) for behavior that a product
  owner or customer needs to confirm.
- A plain structured test case (ID, title, preconditions, steps, expected
  result) where a BDD framework is overkill.

Unit tests stay code-only — they're for engineers, refactoring safely. The
stakeholder-facing bar applies to **functional and integration** test
cases, since those are the ones that demonstrate the offering, not just the
function.

## Published results

Test runs produce a living report — generated HTML/JSON output, BDD living
documentation, or an equivalent — that can be handed to a stakeholder
directly as evidence, not just surfaced as a green checkmark in CI. This is
the testing equivalent of [the self-documenting API value](../VALUES.md):
the proof should be generated from the real run, never hand-written
separately from it and left to drift.

## Per component

Each component (monorepo app) publishes its own test report and coverage
number — same boundary as the per-component Sonar scan in
[`practices/toolchains.md`](toolchains.md). Pipeline-level status rolls
these up; it doesn't replace them.
