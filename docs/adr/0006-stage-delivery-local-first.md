---
status: accepted
date: 2026-12-15
feature: 3
---

# 0006 — Stage delivery local-first

Feature: [SnagList](../features/snaglist/03-architecture.md)

## Context

The Feature #3 owner prioritised getting the first slice running locally, using synthetic reports and photos with the existing Keycloak realm. The exercise requires a disposable Compose environment, support for Codespaces, a CI/CD walking skeleton and eventual acceptance on AWS.

## Decision

Start with a personal Docker Compose project for the app, PostgreSQL, a private MinIO store and Mailpit. Connect to the laptop's existing Keycloak realm from outside the Compose project. Enable configurable app and API origins for Codespaces and the AWS lab workspace, using the relevant course Keycloak realm there. Keep SMTP unconfigured in SnagList to respect B19 and the parked email feature. Document startup, reset and synthetic seed operations in the application README. [Test environment card](https://github.com/jamiemitchellconsultants/pencils-down-training/blob/0019e5da186a511e68c2809beaa417993973e989/student/prompt-cards/06-test-environment.md)

Configure one private HTTPS front-end URL for the existing synthetic realm before seeding SnagList. Keep Keycloak bound to loopback behind a host reverse proxy. The laptop browser and local API resolve the name through a host-only route. Enable a second listener for physical-phone sessions on the private test network, restricted to the test phone. The phone resolves the same name to that listener. Both listeners present a trusted certificate for the same hostname and forward only the realm's required sign-in endpoints, assets, discovery and signing keys. Use exact app callbacks. Disable the device-facing listener after testing, keeping the local issuer and accounts in place. If the private connection or certificate trust is unavailable, run phone acceptance in deployed synthetic test. [Keycloak hostname configuration](https://www.keycloak.org/server/hostname) · [Keycloak reverse-proxy guidance](https://www.keycloak.org/server/reverseproxy)

From the first increment run GitHub Actions for build, tests and an ephemeral Compose deployment. Use a disposable Keycloak test fixture in CI and keep the developer's realm external. Include the Terraform baseline and validation in the walking skeleton. Run reviewed AWS apply and deployment workflows after the first working slice is verified locally. Deploy a short-lived synthetic AWS test environment with the shared modules and exercise deployed acceptance and rollback there. Promote the tested image digest through the live workflow when the organisation prepares for release. [ADR 0007](0007-host-the-aws-environments-with-terraform.md) · [Module 6](https://github.com/jamiemitchellconsultants/pencils-down-training/blob/0019e5da186a511e68c2809beaa417993973e989/student/06-analyst-architect-developer.md) · [Module 8](https://github.com/jamiemitchellconsultants/pencils-down-training/blob/0019e5da186a511e68c2809beaa417993973e989/student/08-user-acceptance.md)

## Consequences

Developers can exercise the first slice without AWS resources while retaining the exercise's build, test and deployment progression. Once the stable issuer is configured, the same synthetic account can open its reports on the laptop and phone. The local README needs to cover name resolution and certificate trust for the laptop, the API container and the test phone. Test seeds and credentials stay outside the live deployment.

## Alternatives considered

- Provisioning AWS before the first local slice would make a developer's first verification depend on cloud credentials and resources.
- A local-only design would omit the required deployed acceptance and cloud delivery path.
- Replacing the existing laptop realm would introduce duplicate local identity setup and discard a decision already made in the vision.
