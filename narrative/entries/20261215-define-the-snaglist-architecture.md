---
date: 2026-12-15
slug: define-the-snaglist-architecture
title: "Define the SnagList architecture"
summary: "- Use two browser apps over one .NET API and PostgreSQL. Capture photos in the browser and retain phone drafts through capture and attachment failures."
kind: product
status: accepted
sequence: 2026-12-15T16:43:54.000Z
evidence: "https://github.com/KarenBrazil12/snaglist-KarenBrazil12/pull/18; merge commit 9dcf94cc6ffe0ef75d195853d7ccbc448f61ecf3"
---

## Context

Staff need a fast reporting workflow from their phones, and maintenance engineers need an all-sites queue and exclusive editing. The training exercise calls for two web apps, one API, private object storage for photos and a tested Terraform and GitHub Actions delivery path. The feature owner wants the first working slice to run locally with synthetic data and the existing Keycloak realm before cloud deployment.

## Decision

- Use two browser apps over one .NET API and PostgreSQL. Capture photos in the browser and retain phone drafts through capture and attachment failures. [ADR 0001](https://github.com/KarenBrazil12/snaglist-KarenBrazil12/blob/feature/snaglist/architect/docs/adr/0001-two-web-apps-one-api.md) · [ADR 0003](https://github.com/KarenBrazil12/snaglist-KarenBrazil12/blob/feature/snaglist/architect/docs/adr/0003-capture-photos-in-the-browser.md)
- Enforce roles and report ownership at the API. Use a fixed local Keycloak issuer for laptop and phone tests. [ADR 0002](https://github.com/KarenBrazil12/snaglist-KarenBrazil12/blob/feature/snaglist/architect/docs/adr/0002-enforce-access-in-the-api.md) · [ADR 0006](https://github.com/KarenBrazil12/snaglist-KarenBrazil12/blob/feature/snaglist/architect/docs/adr/0006-stage-delivery-local-first.md)
- Commit receipts and accepted report details together. Preserve later edits and local photo previews when recovering an accepted submission. Use one expiring maintenance edit lease per report and commit notes and notifications with successful saves. [ADR 0004](https://github.com/KarenBrazil12/snaglist-KarenBrazil12/blob/feature/snaglist/architect/docs/adr/0004-make-report-submission-recoverable.md) · [ADR 0005](https://github.com/KarenBrazil12/snaglist-KarenBrazil12/blob/feature/snaglist/architect/docs/adr/0005-save-maintenance-changes-atomically.md)
- Start with Compose and CI, then use shared Terraform modules to deploy a short-lived synthetic environment in AWS London and later an isolated live environment sized for enterprise operation. [ADR 0006](https://github.com/KarenBrazil12/snaglist-KarenBrazil12/blob/feature/snaglist/architect/docs/adr/0006-stage-delivery-local-first.md) · [ADR 0007](https://github.com/KarenBrazil12/snaglist-KarenBrazil12/blob/feature/snaglist/architect/docs/adr/0007-host-the-aws-environments-with-terraform.md)

## Consequences

The Developer can plan a local walking skeleton before any AWS workload is needed. The deployed exercise verifies Terraform, delivery, access and acceptance at training scale. Live deployment adds resilient capacity, recovery and operational ownership. Phone sign-in continuity, submission recovery and queue timing have explicit acceptance observations.

---

AI-Fingerprint: sha256:0d64ef94a4a2
