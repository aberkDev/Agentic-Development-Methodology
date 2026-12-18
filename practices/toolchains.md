# Toolchains

The concrete tools used for each component identified in step 2 of the
[Foundation Phase](../process/foundation-phase.md). Filled in as decisions
are actually made, rather than guessed at here — most of this is still a
placeholder.

## Frontend

**React + TypeScript.** Not deferred — this is the fixed starting point for
every frontend component. Build tool, styling approach, state management,
and testing library are still *(TBD)*, to be decided per project against
the Foundation Phase's
[component decomposition](../process/foundation-phase.md#21-component-decomposition)
and [test strategy](../process/foundation-phase.md#22-test-strategy-per-component).

## Backend

**Java + Spring Boot, or TypeScript + Node.js (Express or equivalent).**
Not deferred — pick whichever fits the component's workload (see
[interface spec](../process/foundation-phase.md#24-interface-spec) for the
REST-vs-gRPC decision). Either option is acceptable; the non-negotiable
part is that the API **self-documents and self-hosts its own
documentation** — never a hand-maintained doc that drifts from the code.

- **Java + Spring Boot**
  - REST: **SpringDoc OpenAPI**, which generates the OpenAPI spec from the
    controllers themselves and serves Swagger UI directly from the running
    service.
  - gRPC: `grpc-spring-boot-starter` with server reflection enabled, plus
    generated docs (e.g. `protoc-gen-doc`, or Buf's generated docs) served
    alongside the service — the gRPC equivalent of SpringDoc's self-hosted
    Swagger UI.
- **TypeScript + Node.js (Express or equivalent)**
  - REST: **tsoa** or **swagger-jsdoc** generating OpenAPI from the route
    handlers/decorators, served via Swagger UI from the same process.
  - gRPC: `@grpc/grpc-js` / `ts-proto` with server reflection enabled, docs
    generated the same way as the Java path (`protoc-gen-doc`/Buf) and
    hosted alongside the service.

Specific build tooling, linting, and test framework per language are
*(TBD)*; see [test strategy](../process/foundation-phase.md#22-test-strategy-per-component)
and [`test-case-management.md`](test-case-management.md) for the backend
functional-testing suggestions (supertest, Testcontainers, Pact, etc.),
which apply to either language choice.

## Persistence

Default: **MongoDB**. See
[`process/foundation-phase.md#25-persistence-selection`](../process/foundation-phase.md#25-persistence-selection)
for the decision criteria. Specific driver/ODM, hosting, and tooling choices
TBD.

For entities where history/audit/replay matters, layer event sourcing
(additive-only, event stream + projection) on top of the chosen store
rather than mutating in place. See [`event-sourcing.md`](event-sourcing.md).

## Integration platforms

Which specific platforms: *(TBD)*. The bar for taking one on is not —
default to owning the full stack (frontend, backend, persistence); accept
an external integration only when it's mature and well-established enough
to set clear expectations (documented contract, real SLA, track record).
See
[`process/foundation-phase.md#21-component-decomposition`](../process/foundation-phase.md#21-component-decomposition).

## Repo organization

**Monorepo.** Every application is its own distinct component — built,
tested, scanned, and deployed independently. The monorepo is for shared
visibility and atomic cross-component changes, not coupled deployment.

## CI/CD

- **GitHub Actions** — one pipeline definition, reused per component.
- **Build** — package each component as a Docker image.
- **Static analysis & coverage** — Sonar, scoped per component; a failed
  quality gate blocks the push. See
  [`test-case-management.md`](test-case-management.md).
- **Registry** — a private container registry (specific provider TBD).
- **Deploy target** — Azure AKS or GCP Cloud Run, decided per component
  against its workload shape.
- **Environments, same pipeline** — DEV (automatic on every merge) → QA
  (manual or scheduled promotion) → PROD (progressive rollout). Full
  integration tests run against DEV before promotion to QA.

See [`process/foundation-phase.md`](../process/foundation-phase.md#32-cicd-pipeline-per-component)
for the full pipeline walkthrough.

## Observability

OTEL per component → Collector → Grafana stack or Observe (backend TBD;
the attribute/metric/log conventions are not — see
[`observability.md`](observability.md)).

## Test case management

See [`test-case-management.md`](test-case-management.md).

## Security

Identity Provider (Okta, Auth0, Azure Entra ID, Keycloak, Cognito, etc.) is
TBD — the OAuth/OIDC client-type and token-propagation conventions are not.
See [`security.md`](security.md).

## Work management

**Jira.** Not deferred — every pull request is associated with the Jira
story it implements. See [`work-management.md`](work-management.md).

## Feature flags

Vendor TBD (LaunchDarkly is a strong default) — the mechanism itself is
not: it exists from the first commit, before there's anything worth
flagging. See [`feature-flags.md`](feature-flags.md).
