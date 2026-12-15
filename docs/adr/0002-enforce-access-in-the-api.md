---
status: accepted
date: 2026-12-15
feature: 3
---

# 0002 — Enforce access in the API

Feature: [SnagList](../features/snaglist/03-architecture.md)

## Context

B1, B17, B26–B29 and Q3 require provider-managed accounts, ownership, maintenance-only operations and a restricted earlier report reference. The exercise requires issuer, audience and role validation on every API request. The existing laptop Keycloak realm serves local development. Entra ID serves live users.

## Decision

Register a public authorization-code-with-PKCE client for each SPA. Use the Keycloak browser adapter in Keycloak environments and MSAL Browser in Entra environments behind the same frontend sign-in interface. The API validates signature, issuer, exact configured audience membership, expiry and the delegated user contract before applying the role policy for the operation. Map `staff` and `maintenance` to `StaffMember` and `MaintenanceEngineer`. Derive the identity from verified, stable provider claims. Use the Keycloak issuer and subject across both clients and the Entra tenant and object ID across both live clients. [Course sign-in card](https://github.com/jamiemitchellconsultants/pencils-down-training/blob/0019e5da186a511e68c2809beaa417993973e989/student/prompt-cards/04-keycloak-sign-in.md) · [Keycloak JavaScript adapter](https://www.keycloak.org/securing-apps/javascript-adapter) · [Microsoft Entra API authorization](https://learn.microsoft.com/en-us/entra/msidweb/authentication/authorization)

Require the appropriate role at each API operation and report ownership on staff reads and draft writes. Use separate response shapes for staff and maintenance. The photo handler applies the same access policy as its saved report or open draft. Store browser tokens in memory and hold only short-lived sign-in transaction state for the redirect. Request an API access token for the configured audience and allow only known origins for cross-origin requests. Keep account maintenance with the identity provider.

Use one fixed HTTPS issuer for the existing local Keycloak realm. The API checks that exact issuer whether the same account signs in from the laptop or a phone. ADR 0006 changes network reachability for the phone session while keeping the realm URL and accounts stable. A previous loopback issuer identifies a different ownership namespace even for the same subject. If local fixtures were created under that issuer, reset and reseed the disposable SnagList data once under the fixed issuer. [OpenID Connect claim stability](https://openid.net/specs/openid-connect-core-1_0.html#ClaimStability) · [ADR 0006](0006-stage-delivery-local-first.md)

## Consequences

Both applications can show useful sign-in and denial screens without exposing protected data or maintenance functions. Permission checks cover direct API requests as well as browser navigation. Tests need role-free and signed-out sessions, two staff identities and at least one maintenance identity. Client, tenant, issuer and callback values are deployment configuration.

## Alternatives considered

- UI-only gates cannot enforce report ownership or protect direct API operations.
- Application passwords and accounts would duplicate provider account administration.
- Browser cookies via a new identity gateway would add a separate session layer and depart from the exercise's existing public clients and API token contract.
