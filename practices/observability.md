# Observability

Standard: every component exports OpenTelemetry (OTEL) traces, metrics, and
logs to an OpenTelemetry Collector, which forwards to a backend — Grafana
stack (Tempo/Mimir/Loki) or Observe. The Collector is the swap point: which
backend you're on is a config change, not a re-instrumentation.

- **Grafana stack** — more control, more to operate yourself (or pay Grafana
  Cloud for), full open-source stack (Tempo for traces, Mimir/Prometheus for
  metrics, Loki for logs), all viewed in Grafana.
- **Observe** — ingests OTLP natively, unified trace/metric/log correlation
  with less operational burden, vendor lock-in and cost in exchange.

Which backend wins is a per-project call — deferred like the rest of
[`practices/toolchains.md`](toolchains.md). The conventions below are
**not** deferred: they're cheap to standardize now and expensive to
retrofit once components diverge, so they're fixed at Design time, before
any component is implemented.

## Seeing all components together

Cross-component visibility only works if every component shares the same
baseline **resource attributes** — this is what correlates signals across
services in the backend, whichever backend it is:

- `service.name`, `service.namespace`, `service.version` (git SHA or
  semver), `deployment.environment` (`dev` / `qa` / `prod` — matches the
  CI/CD pipeline's own environment names).
- `cloud.provider` / `cloud.platform` (or `k8s.*` / `faas.*` as
  appropriate), depending on whether the component runs on Azure AKS or
  GCP Cloud Run.

## Standard span attributes

Follow OTel's own semantic conventions rather than inventing one:

- `http.method` / `http.route` / `http.status_code` for REST.
- `rpc.system` / `rpc.grpc.status_code` for gRPC.
- `db.system` (and a masked, never raw, `db.statement`) for persistence
  calls.
- Custom business attributes namespaced `app.<domain>.<field>` — never raw
  PII in an attribute value.

## Standard metrics

- **RED method** per endpoint, as the floor for every component: request
  rate, error rate, request duration (`http.server.request.duration` or
  the gRPC equivalent).
- **Infra utilization** (CPU, memory, saturation) comes from the platform
  (AKS, Cloud Run) — not emitted by application code.
- **Business metrics** — namespaced the same way as span attributes.

## Logs

Structured JSON, with `trace_id` and `span_id` injected into every line, so
any log line ties back to the trace that produced it. Consistent field
names (`timestamp`, `level`, `message`, `service.name`, `trace_id`,
`span_id`) across every component.
