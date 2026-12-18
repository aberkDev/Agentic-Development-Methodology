# Feature Flags

A feature-flagging mechanism exists from the very first commit — before
there's anything worth flagging yet. If it isn't there from the start, it
doesn't get retrofitted later: once trunk is full of code that assumes
nothing is ever flagged, going back and threading flags through it never
actually happens.

## Mechanism now, vendor later

**LaunchDarkly** is a strong default if a vendor's being picked, but the
mechanism matters more than the vendor. Even a deliberately primitive
mechanism — a config-driven boolean, an environment-variable flag, a
simple internal flag service — is better than none, as long as it's wired
into every component from day one. Which exact vendor/tool is deferred,
like the rest of [`practices/toolchains.md`](toolchains.md); that there
*is* a mechanism, wired everywhere, is not.

## Why this can't wait

A flag mechanism added after the fact means retrofitting every existing
code path to check it. In practice that retrofit never happens, and the
team ends up doing all-or-nothing releases no matter what the rest of this
methodology says about progressive rollout. The DEV → QA → PROD pipeline
(3.2) and the decision chart's canary/progressive production rollout
(`diagrams/decision-chart.d2`, step 11) both assume flags — or an
equivalent mechanism — actually exist to flip. Without them, "progressive"
collapses into "all at once."

## Where it shows up

- Feature flags are part of the Hello World walking skeleton
  ([3.3](../process/foundation-phase.md#33-walking-skeleton-hello-world-end-to-end))
  — the very first deploy of every component exercises at least one flag
  end to end, in DEV and PROD, before real feature work starts.
- The interface spec (2.4) and data model (2.3) don't need to know about
  flags directly — flagging is a cross-cutting, runtime concern, not part
  of the domain model.
