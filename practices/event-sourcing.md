# Event Sourcing

For entities where history, audit, or replay matters, prefer an
**additive-only** persistence model: never mutate or delete a record in
place — append an immutable event, and derive current state by folding the
event stream into a read-model projection.

## Which entities earn this

Not every entity needs it. Reach for event sourcing when an entity's
history is itself valuable — financial transactions, order lifecycles,
anything with audit, compliance, or dispute-resolution requirements. A
simple CRUD-shaped entity with no real need for "how did we get here"
doesn't need the extra layer; keep it a plain mutable document.

## It's a pattern, not a product

Event sourcing layers on top of whatever persistence was selected in
[2.5](../process/foundation-phase.md#25-persistence-selection) — it isn't
a separate datastore decision. The MongoDB default works fine as an
append-only event log (a collection that's only ever inserted into, never
updated or deleted in place). Reach for a dedicated event store only when
that genuinely isn't enough.

## Model it explicitly in the data model

An event-sourced entity isn't one box in the
[data model (2.3)](../process/foundation-phase.md#23-data-model-d2lang) —
it's two: the event stream (the facts, in order) and at least one
projection (the current-state read model folded from that stream). Show
both, and show which events produce which projection, rather than drawing
it like an ordinary mutable entity.

## Pairs naturally with gRPC

A continuous event stream is exactly the shape gRPC's server-streaming
(and bidirectional-streaming) RPCs model well —
`rpc Subscribe(...) returns (stream Event)` — where REST's request/response
shape would need polling or a bolted-on webhook/SSE mechanism instead. This
reinforces the
[interface spec's API-type decision (2.4)](../process/foundation-phase.md#24-interface-spec):
an event-sourced domain is usually already complex enough to favor gRPC on
its own merits; event sourcing is a second signal pointing the same way,
not a separate decision to make from scratch.

## Schema discipline

Because events are never edited once published, event schemas must evolve
backward-compatibly — add optional fields or new event types, never change
the meaning of an existing one. A replay of the full stream has to keep
working against every version of every event it ever produced.
