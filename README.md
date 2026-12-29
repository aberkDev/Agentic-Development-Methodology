# Methodology

A methodology for agentic software development — disciplined fundamentals
first, AI coding agents second. Built around the 24 Key Capabilities from
*Accelerate: The Science of Lean Software and DevOps* (Forsgren, Humble,
Kim), re-read for teams where an agent does a large share of the
implementation work and a human retains ownership of intent, risk, and
"done."

The core claim: agents change who types the code. They do not change which
habits produce reliable, sustainable software delivery. Everything here
exists to keep those habits in place.

## Start here

- [`VALUES.md`](VALUES.md) — the beliefs underneath everything else.
- [`practices/fundamentals.md`](practices/fundamentals.md) — the
  non-negotiable habits (automated test coverage, small batches,
  trunk-based dev, reversibility) that make agent-assisted delivery safe.
- [`process/foundation-phase.md`](process/foundation-phase.md) — run once
  per new service, before the delivery process. Organized as
  **Define → Design → Implement → Iterate**.
- [`process/delivery-process.md`](process/delivery-process.md) — the
  step-by-step delivery process, narrated, for both frontend and backend
  changes.
- [`capabilities/24-capabilities.md`](capabilities/24-capabilities.md) —
  the full 24 capabilities, adapted for agentic development.
- [`practices/toolchains.md`](practices/toolchains.md) — per-component
  toolchains, CI/CD, repo organization, observability, test case
  management.
- [`practices/observability.md`](practices/observability.md) — the OTEL →
  Collector → Grafana/Observe standard: shared resource attributes, span
  attributes, and metrics across every component.
- [`practices/test-case-management.md`](practices/test-case-management.md)
  — test cases as a stakeholder-facing, published artifact, not just a CI
  gate.
- [`practices/security.md`](practices/security.md) — federated OAuth/OIDC
  authorization: prefer public clients and token exchange over confidential
  clients and blanket system-wide grants.
- [`practices/event-sourcing.md`](practices/event-sourcing.md) — additive-only
  persistence (event stream + projection) for entities where history and
  audit matter; pairs with gRPC's streaming RPCs.
- [`practices/work-management.md`](practices/work-management.md) — work is
  managed in Jira, every PR links to the story it implements; cadence
  (Scrum/sprints) adhered to consistently, not dogmatically.
- [`practices/feature-flags.md`](practices/feature-flags.md) — a flagging
  mechanism from the first commit (LaunchDarkly is a strong default vendor)
  — a capability not started early never gets retrofitted later.
- [`practices/documentation.md`](practices/documentation.md) — data model,
  interface spec, and architecture diagram as first-class, kept-current
  artifacts; the architecture diagram is a strong D2 use case (just boxes
  and connections, unlike the flowchart that caused trouble).
- [`RESOURCES.md`](RESOURCES.md) — favorite books, reports, and tools.
- [`Agentic-Software-Development-Methodology.pptx`](Agentic-Software-Development-Methodology.pptx)
  — a 24-slide deck covering the whole program, for sharing with people who
  won't read the markdown.
- [`agents/`](agents/README.md) — Claude Code subagents that operationalize
  this methodology; [`agents/initializer.md`](agents/initializer.md) runs
  the entire Foundation Phase for a brand-new service, interview through
  walking skeleton.

## Set up the skills in a new repo

To stand up a new repo on this methodology, pull just the
[`agents/`](agents/README.md) skill definitions into its
`.claude/agents/` directory (this gives you `initializer.md`, which drives
the Foundation Phase end to end). Run from the root of the new repo.

**Linux/macOS:**

```bash
tmp=$(mktemp -d) && git clone --depth 1 https://github.com/aberkDev/Agentic-Development-Methodology.git "$tmp" && mkdir -p .claude/agents && find "$tmp/agents" -maxdepth 1 -name '*.md' ! -name 'README.md' -exec cp {} .claude/agents/ \; && rm -rf "$tmp"
```

**Windows (PowerShell):**

```powershell
$tmp = New-Item -ItemType Directory -Path (Join-Path $env:TEMP ([System.IO.Path]::GetRandomFileName())); git clone --depth 1 https://github.com/aberkDev/Agentic-Development-Methodology.git $tmp; New-Item -ItemType Directory -Force .claude/agents | Out-Null; Get-ChildItem (Join-Path $tmp "agents") -Filter *.md | Where-Object { $_.Name -ne "README.md" } | Copy-Item -Destination .claude/agents; Remove-Item -Recurse -Force $tmp
```

Then in the new repo, invoke the initializer with Claude Code (`claude`
→ `@initializer` or `/agents`) to run the interview and scaffold.

## Diagrams

Written in [D2](https://d2lang.com). Render any of them with:

```
d2 diagrams/<name>.d2 diagrams/<name>.svg
```

(Install D2: `curl -fsSL https://d2lang.com/install.sh | sh -s --` on
macOS/Linux, or see the D2 install docs for Windows — `go install
oss.terrastruct.com/d2@latest`, winget, or Scoop.)

- [`diagrams/foundation-phase.d2`](diagrams/foundation-phase.d2) — **under
  revision.** The foundation phase's hierarchy (Define/Design/Implement/
  Iterate) is currently the narrated walkthrough in
  [`process/foundation-phase.md`](process/foundation-phase.md), which is
  authoritative for now; we're deciding whether a flowchart is the right
  visualization for this content at all, versus a containment-only diagram
  or no diagram here.
- [`diagrams/decision-chart.d2`](diagrams/decision-chart.d2) — the main
  decision chart: the full step-by-step path a change takes from intake to
  full rollout, with explicit branches for frontend and backend work.
- [`diagrams/agentic-loop.d2`](diagrams/agentic-loop.d2) — the inner
  implementation loop (plan → test-first → implement → local verify →
  human checkpoint → commit) that runs inside every step of the decision
  chart.
- [`diagrams/capability-map.d2`](diagrams/capability-map.d2) — a taxonomy
  board of all 24 capabilities, grouped into the original five categories.

## Repo layout

```
methodology/
  README.md                       this file
  VALUES.md                       core values
  RESOURCES.md                    favorite books, reports, tools
  Agentic-Software-Development-Methodology.pptx   24-slide deck of the whole program
  agents/
    README.md                      purpose and convention for this directory
    initializer.md                 runs the Foundation Phase for a new service
  capabilities/
    24-capabilities.md            the 24 capabilities, adapted
  process/
    foundation-phase.md           narrated walk through the foundation phase
    delivery-process.md           narrated walk through the decision chart
  practices/
    fundamentals.md               the non-negotiable habits
    toolchains.md                 per-component toolchain, CI/CD, repo org
    observability.md              OTEL conventions (resource/span/metric)
    test-case-management.md       test cases as published, stakeholder proof
    security.md                   OAuth/OIDC federation, public-client-first
    event-sourcing.md             additive-only persistence, pairs with gRPC
    work-management.md            Jira + PR-to-story linkage, cadence discipline
    feature-flags.md              mechanism from day one, vendor deferred
    documentation.md              data model + interface spec + architecture diagram
  diagrams/
    foundation-phase.d2           under revision — see note above
    decision-chart.d2             main step-by-step decision chart
    agentic-loop.d2               the inner implementation loop
    capability-map.d2             taxonomy of the 24 capabilities
```

## Status

Living document. Add a diagram or a page the same way the existing ones are
built: small, reversible, and reviewed — the methodology applies to its own
repo.
