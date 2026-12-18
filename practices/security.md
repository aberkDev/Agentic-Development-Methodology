# Security: Federated Authorization

Identity and authorization are federated through OAuth 2.0 / OpenID
Connect, decided at Design time
([Foundation Phase 2.7](../process/foundation-phase.md)), not bolted on
after components are implemented.

## Core principle: preserve user context, never mint blanket system trust

The failure mode being guarded against: a confidential client, or a
client-credentials-granted service account, that acts as "the system"
rather than "this user" collapses every downstream authorization decision
into a single blanket grant. Once a backend trusts that grant, per-user
authorization is gone — the service can do anything the blanket client can
do, on behalf of anyone, and the audit trail says "the service did it,"
not "this user did it." Avoid this by default; use it only where there is
genuinely no alternative.

## Client types, ranked by preference

1. **Public clients + Authorization Code with PKCE** — every user-facing
   frontend (web SPA, mobile app). There's no safe place to hold a client
   secret in a public client anyway, so don't pretend to have one: auth
   happens directly against the Identity Provider, and the resulting
   access token carries the user's own subject and scopes all the way
   through.
2. **Token exchange / on-behalf-of (RFC 8693)** — when one backend service
   calls another on behalf of a user's request, exchange the inbound
   token for a new, narrowly-scoped token that still carries the original
   user's identity, rather than calling downstream as the service itself.
   This is what keeps the user's context alive across a multi-service call
   chain.
3. **Confidential clients** — minimized. Used only where a client secret is
   genuinely safe to hold (a server-side web app's backend, a
   backend-for-frontend) and still scoped to the narrowest set of
   permissions that client actually needs.
4. **Client credentials grant** — reserved for the rare case where there's
   truly no user in the loop (a scheduled batch job, a system health
   check). Never used on a user-initiated request path — there's no user
   context to lose there to begin with, and any defect in how it's scoped
   risks becoming the one broad credential that grants everything to
   everyone: the exact blanket-privilege failure mode above.

## Authorization happens at every boundary, not just the edge

Validate the token's signature, audience, and scopes at each component
that receives it (per the component decomposition in
[2.1](../process/foundation-phase.md#21-component-decomposition)) — not
just once at a perimeter gateway. A gateway that validates once and trusts
everything downstream is itself a blanket-trust boundary; each component
independently checks it's being asked to act within the scopes it was
actually granted.

## Where this shows up in the spec

The [interface spec (2.4)](../process/foundation-phase.md#24-interface-spec)
decides how the token travels — `Authorization: Bearer <token>` for REST,
metadata/interceptors for gRPC. Stub endpoints (`NOT_IMPLEMENTED`) are
specced with their required scope from day one, so an endpoint's
authorization requirement is never an afterthought added after the handler
already exists.

## Deferred: which Identity Provider

Which IdP federates the OAuth/OIDC flows (Okta, Auth0, Azure Entra ID,
Keycloak, Cognito, etc.) is a toolchain decision — deferred like the rest
of [`practices/toolchains.md`](toolchains.md). The client-type and
token-propagation conventions above are not deferred; they're fixed at
Design time regardless of which IdP ends up providing it.
