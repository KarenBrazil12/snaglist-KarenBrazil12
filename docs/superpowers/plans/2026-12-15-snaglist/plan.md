# SnagList Implementation Plan

> **For agentic workers:** Use superpowers:executing-plans or, when requested, superpowers:subagent-driven-development for the approved detailed plan. Plan checkboxes correspond to one test-first commit and push each.

## Increments

| Increment | Behaviour IDs | Quality IDs | Tasks |
| --- | --- | --- | --- |
| 01 Local walking skeleton | B1, B28, B29 | Q3, Q4 | 1–3 |
| 02 Report and see a snag | B2, B4, B6, B7, B10, B11, B12, B17 | Q1, Q2, Q3, Q4, Q5 | 4–6 |
| 03 Capture evidence and recover submissions | B3, B5, B8, B9, B25, B30, B31, B32 | Q1, Q3, Q4, Q5, Q7, Q9 | 7–10 |
| 04 Maintain reports and follow their progress | B13, B14, B15, B16, B19, B20, B21, B22, B23, B24, B26, B27, B33, B34 | Q3, Q4, Q5, Q6, Q8 | 11–14 |

All 33 active behaviours have priority P1. Delivery order follows dependencies from access through reporting and maintenance. The three walking-skeleton behaviours establish authorised entry, and later tasks extend that boundary to their new routes. B18 was retired by the Analyst. Q1–Q9 are assigned as verification obligations.

**Goal**

Enable staff to report and follow snags from a phone and maintenance engineers to triage, update and close reports across sites.

**Architecture**

Two independently signed-in React SPAs call one modular API. PostgreSQL coordinates reports, immutable submission attempts and maintenance edits, and private object storage holds photos. Compose is the first deployment target, followed by short-lived synthetic AWS test and approved live promotion.

**Tech stack**

Node 22, React, TypeScript, Vite, ASP.NET Core 10, Npgsql, PostgreSQL, MinIO or S3, Keycloak JS or MSAL Browser, Playwright, Docker Compose, Terraform and GitHub Actions.

**Spec and executable plan**

[Vision](../../../features/snaglist/01-vision.md) · [Behaviours](../../../features/snaglist/02-behaviours.md) · [Architecture](../../../features/snaglist/03-architecture.md) · [Ontology](../../../ontology.md) · [Detailed implementation overview](../../../detailed-implementations/2026-12-15-snaglist/00-overview.md)

## Global constraints

- Build two React and TypeScript SPAs with Vite, one ASP.NET Core 10 API, PostgreSQL and private photo object storage. Serve both bundles from one image in AWS. Keep workspace origins configurable.
- Use the existing Docker Keycloak realm for local work, the course realm where assigned, and single-tenant Entra ID in live. Use authorization code with PKCE and in-memory access tokens. Enforce role and ownership at each API operation.
- Use English, synthetic data outside live, a connected session and up to three successfully attached photos. Leave email notifications and engineer assignment to their parked features.
- Keep PostgreSQL authoritative for report numbers, receipt outcomes, saved state, editing leases and notification publication. Use private, non-cacheable delivery for report details and photos.
- Verify the walking skeleton in Compose and GitHub Actions. Keep AWS London test and live in separate account boundaries with shared Terraform modules, separate state and roles, and approved environment deployments that promote the verified digest.
- Meet the accepted limits of under 60 seconds from opening the phone form to visible receipt, at most 30 seconds from receipt to an already-open queue, five minutes of editing inactivity and a warning with one minute remaining. Trace each observation to the architecture's Q1–Q9 table.

## Review focus

- A fourth overlapping upload can race the third successful attachment. Task 7 checks that reservations and successful attachments together respect the limit.
- A confirmation can disappear after commit while a later photo is still only in the open tab. Tasks 8–10 check both outcomes, readable local evidence after closure and safe restaging.
- A new report can arrive while the queue shows history and one poll stalls. Task 5 checks arrival within the agreed limit with the history cursor and focus preserved.
- A reopened browser can present the same engineer identity as an existing editor. Tasks 11–12 exercise both identity combinations and the stale save paths.
- A duplicate link can leak through a notification or a direct photo read. Task 13 reads both response shapes and attempts the denied photo request.

## 01 Local walking skeleton

### Task 1: Serve both applications and the API

- Create: `src/SnagList.Api/SnagList.Api.csproj`
- Create: `src/SnagList.Api/Program.cs`
- Create: `src/SnagList.Api/Hosting.cs`
- Create: `package.json`
- Create: `package-lock.json`
- Create: `web/mobile/index.html`
- Create: `web/mobile/vite.config.ts`
- Create: `web/mobile/src/main.tsx`
- Create: `web/maintenance/index.html`
- Create: `web/maintenance/vite.config.ts`
- Create: `web/maintenance/src/main.tsx`
- Create: `web/shared/runtime-config.ts`
- Create: `tests/e2e/playwright.config.ts`
- Create: `SnagList.sln`
- Create: `web/mobile/tsconfig.json`
- Create: `web/maintenance/tsconfig.json`
- Test: `tests/e2e/01-hosting.spec.ts`

**Interfaces**

Existing .NET 10 and Node 22 workspace. Public runtime configuration is consumed by tasks 2 and 3. See the matching detailed task for the route and public type contracts.

- [ ] Write the failing tests for sPA fallbacks, runtime configuration and API 404s.
- [ ] Deliver B1 delivery prerequisite.
- [ ] Run the targeted tests and the increment's previously completed tests.
- [ ] Commit and push with message “feat(scaffold): serve both applications and the API”.

### Task 2: Sign in and enforce role boundaries

- Create: `src/SnagList.Api/Identity/IdentityPolicies.cs`
- Modify: `src/SnagList.Api/Program.cs`
- Modify: `package.json`
- Modify: `package-lock.json`
- Create: `web/shared/auth.ts`
- Create: `web/shared/api.ts`
- Modify: `web/mobile/src/main.tsx`
- Modify: `web/maintenance/src/main.tsx`
- Create: `tests/e2e/fixtures.ts`
- Create: `tests/e2e/realm.json`
- Test: `tests/e2e/02-identity.spec.ts`

**Interfaces**

RuntimeConfig and SPA hosts from task 1. Later routes use the staff and maintenance policies and GetUserIdentity. See the matching detailed task for the route and public type contracts.

- [ ] Write the failing tests for signed-out, staff, maintenance, dual-role and no-role sessions and token claim validation.
- [ ] Deliver B1, B28, B29.
- [ ] Run the targeted tests and the increment's previously completed tests.
- [ ] Commit and push with message “feat(identity): sign in and enforce role boundaries”.

### Task 3: Boot the local stack in CI and validate Terraform

- Create: Dockerfile
- Create: `compose.yaml`
- Create: `compose.ci.yaml`
- Modify: `README.md`
- Create: `.github/workflows/application-ci.yml`
- Create: `infra/modules/workload/versions.tf`
- Create: `infra/environments/test/main.tf`
- Create: `infra/environments/live/main.tf`
- Modify: `tests/e2e/playwright.config.ts`
- Modify: `tests/e2e/fixtures.ts`
- Create: `compose.ci/keycloak-proxy.conf`
- Create: `compose.ci/init-storage.sh`
- Create: `compose.ci/generate-tls.sh`
- Test: `tests/e2e/03-compose.spec.ts`

**Interfaces**

Public health and runtime configuration from task 1, plus routes, roles and realm fixture from task 2. Later AWS roots consume the infrastructure skeleton. See the matching detailed task for the route and public type contracts.

- [ ] Write the failing tests for compose images and actual OIDC discovery establish a reproducible local baseline.
- [ ] Deliver B1, B28, B29.
- [ ] Run the targeted tests and the increment's previously completed tests.
- [ ] Commit and push with message “ci(local-delivery): boot the local stack in CI and validate Terraform”.

## 02 Report and see a snag

### Task 4: Submit described reports and read owned receipts

- Create: `src/SnagList.Api/Reporting/ReportingRoutes.cs`
- Create: `src/SnagList.Api/Reporting/ReportStore.cs`
- Create: `src/SnagList.Api/Reporting/Contracts.cs`
- Modify: `src/SnagList.Api/Program.cs`
- Create: `src/SnagList.Api/Database/001_reporting.sql`
- Create: `src/SnagList.Api/Database/seed.sql`
- Create: `web/mobile/src/ReportForm.tsx`
- Create: `web/mobile/src/OwnReports.tsx`
- Modify: `web/mobile/src/main.tsx`
- Modify: `tests/e2e/fixtures.ts`
- Modify: `README.md`
- Create: `src/SnagList.Api/Database/DatabaseMigrations.cs`
- Modify: `compose.yaml`
- Modify: `compose.ci.yaml`
- Test: `tests/e2e/04-reporting.spec.ts`

**Interfaces**

UserIdentity and role policies from task 2, Compose database from task 3. Returns stable receipt and staff/maintenance read shapes used in tasks 5–13. See the matching detailed task for the route and public type contracts.

- [ ] Write the failing tests for exact urgency help, field-level validation, receipt persistence and owner checks.
- [ ] Deliver B2, B4, B6, B7, B17.
- [ ] Run the targeted tests and the increment's previously completed tests.
- [ ] Commit and push with message “feat(reporting): submit described reports and read owned receipts”.

### Task 5: Refresh and filter the all-sites maintenance queue

- Create: `src/SnagList.Api/Maintenance/QueueRoutes.cs`
- Create: `src/SnagList.Api/Database/002_queue_indexes.sql`
- Modify: `src/SnagList.Api/Program.cs`
- Create: `web/maintenance/src/Queue.tsx`
- Create: `web/maintenance/src/ReportDetail.tsx`
- Modify: `web/maintenance/src/main.tsx`
- Test: `tests/e2e/05-queue.spec.ts`

**Interfaces**

Report tables and saved detail from task 4. Queue cursor and browser route serve through task 14. See the matching detailed task for the route and public type contracts.

- [ ] Write the failing tests for combined filters, saved detail, missed poll, first and history pages, stable cursor and focus.
- [ ] Deliver B10, B11, B12.
- [ ] Run the targeted tests and the increment's previously completed tests.
- [ ] Commit and push with message “feat(queue): refresh and filter the all-sites maintenance queue”.

### Task 6: Add the shared AWS deployment path

- Create: `infra/modules/workload/network.tf`
- Create: `infra/modules/workload/application.tf`
- Create: `infra/modules/workload/data.tf`
- Create: `infra/modules/workload/identity.tf`
- Create: `infra/modules/workload/operations.tf`
- Create: `infra/modules/workload/variables.tf`
- Create: `infra/modules/workload/outputs.tf`
- Modify: `infra/environments/test/main.tf`
- Create: `infra/environments/test/versions.tf`
- Create: `infra/environments/test/variables.tf`
- Create: `infra/environments/test/backend.tf`
- Modify: `infra/environments/live/main.tf`
- Create: `infra/environments/live/versions.tf`
- Create: `infra/environments/live/variables.tf`
- Create: `infra/environments/live/backend.tf`
- Modify: `.github/workflows/application-ci.yml`
- Create: `.github/workflows/terraform-plan.yml`
- Create: `.github/workflows/aws-deploy.yml`
- Create: `infra/scripts/deploy.sh`
- Modify: `src/SnagList.Api/Hosting.cs`
- Modify: Dockerfile
- Create: `infra/environments/test/.terraform.lock.hcl`
- Create: `infra/environments/live/.terraform.lock.hcl`
- Test: `infra/modules/workload/tests/training.tftest.hcl`

**Interfaces**

Shared roots and CI workflow from task 3, image health and first working slice from tasks 4–5. Task 14 consumes the digest deployment and module contract. Use the module's documented deployment outputs.

- [ ] Write the failing tests for training defaults and private network and storage invariants.
- [ ] Deliver Local slice verified.
- [ ] Run the targeted tests and the increment's previously completed tests.
- [ ] Commit and push with message “ci(aws-test): add the shared AWS deployment path”.

## 03 Capture evidence and recover submissions

### Task 7: Stage private evidence and capture photos in the form

- Create: `src/SnagList.Api/Reporting/PhotoRoutes.cs`
- Create: `src/SnagList.Api/Reporting/PhotoStore.cs`
- Modify: `src/SnagList.Api/Reporting/ReportingRoutes.cs`
- Modify: `src/SnagList.Api/Reporting/ReportStore.cs`
- Modify: `src/SnagList.Api/Reporting/Contracts.cs`
- Create: `src/SnagList.Api/Database/003_photos.sql`
- Modify: `src/SnagList.Api/Program.cs`
- Modify: `web/mobile/src/ReportForm.tsx`
- Modify: `web/mobile/src/OwnReports.tsx`
- Create: `web/mobile/src/PhotoCapture.tsx`
- Modify: `web/maintenance/src/ReportDetail.tsx`
- Modify: `web/shared/api.ts`
- Modify: `tests/e2e/fixtures.ts`
- Modify: `tests/e2e/playwright.config.ts`
- Modify: `src/SnagList.Api/SnagList.Api.csproj`
- Test: `tests/e2e/07-photos.spec.ts`

**Interfaces**

Draft ownership and report contracts from task 4, maintenance detail from task 5 and private storage from task 3. Later retries and cleanup consume the staging reference contract. See the matching detailed task for the route and public type contracts.

- [ ] Write the failing tests for overlapping attachments, ownership, capture/cancel/permission denial and the only-evidence case.
- [ ] Deliver B3, B5, B25, B30.
- [ ] Run the targeted tests and the increment's previously completed tests.
- [ ] Commit and push with message “feat(photo-evidence): stage private evidence and capture photos in the form”.

### Task 8: Recover a failed or interrupted unchanged submission

- Modify: `src/SnagList.Api/Reporting/ReportingRoutes.cs`
- Modify: `src/SnagList.Api/Reporting/ReportStore.cs`
- Modify: `src/SnagList.Api/Reporting/Contracts.cs`
- Create: `src/SnagList.Api/Database/004_attempt_outcomes.sql`
- Modify: `web/mobile/src/ReportForm.tsx`
- Create: `web/mobile/src/Submission.ts`
- Modify: `tests/e2e/fixtures.ts`
- Test: `tests/e2e/08-retry.spec.ts`

**Interfaces**

Owner-bound immutable submit from task 4 and saved photo manifest from task 7. Task 9 reuses the two terminal outcomes and the browser snapshot. See the matching detailed task for the route and public type contracts.

- [ ] Write the failing tests for accepted response lost after commit, definitive pre-acceptance failure and idempotent unchanged retry.
- [ ] Deliver B8, B9.
- [ ] Run the targeted tests and the increment's previously completed tests.
- [ ] Commit and push with message “feat(submission-recovery): recover a failed or interrupted unchanged submission”.

### Task 9: Resolve edited retries and preserve local evidence

- Modify: `src/SnagList.Api/Reporting/ReportingRoutes.cs`
- Modify: `src/SnagList.Api/Reporting/ReportStore.cs`
- Modify: `src/SnagList.Api/Reporting/Contracts.cs`
- Modify: `web/mobile/src/Submission.ts`
- Modify: `web/mobile/src/ReportForm.tsx`
- Create: `web/mobile/src/RecoveredReport.tsx`
- Test: `tests/e2e/09-edited-retry.spec.ts`

**Interfaces**

Stable attempt state from task 8 and local photo files plus ownership checks from task 7. Task 10 preserves the staged/committed deletion boundary. See the matching detailed task for the route and public type contracts.

- [ ] Write the failing tests for both original outcomes, expired attachments, stale requests, read-only review and keyboard submit.
- [ ] Deliver B31, B32.
- [ ] Run the targeted tests and the increment's previously completed tests.
- [ ] Commit and push with message “feat(edited-recovery): resolve edited retries and preserve local evidence”.

### Task 10: Fence and remove abandoned staged photo objects

- Modify: `src/SnagList.Api/Reporting/PhotoStore.cs`
- Modify: `src/SnagList.Api/Reporting/ReportStore.cs`
- Create: `src/SnagList.Api/Reporting/PhotoCleanup.cs`
- Modify: `src/SnagList.Api/Program.cs`
- Create: `src/SnagList.Api/Database/005_photo_cleanup.sql`
- Modify: `infra/modules/workload/data.tf`
- Modify: `infra/modules/workload/operations.tf`
- Modify: `README.md`
- Modify: `tests/e2e/fixtures.ts`
- Test: `tests/e2e/10-photo-cleanup.spec.ts`

**Interfaces**

Uses draft state from tasks 4, 8 and 9 and object reference state from task 7. Task 14 uses the idempotent cleanup command. See the matching detailed task for the route and public type contracts.

- [ ] Write the failing tests for abandoned references, committed references, idempotent retry and closed draft access.
- [ ] Deliver B5, B31, B32 durability.
- [ ] Run the targeted tests and the increment's previously completed tests.
- [ ] Commit and push with message “feat(photo-cleanup): fence and remove abandoned staged photo objects”.

## 04 Maintain reports and follow their progress

### Task 11: Grant one server-timed editor lease

- Create: `src/SnagList.Api/Maintenance/EditRoutes.cs`
- Create: `src/SnagList.Api/Maintenance/EditStore.cs`
- Create: `src/SnagList.Api/Maintenance/EditContracts.cs`
- Create: `src/SnagList.Api/Database/006_edit_locks.sql`
- Modify: `src/SnagList.Api/Program.cs`
- Modify: `web/maintenance/src/ReportDetail.tsx`
- Create: `web/maintenance/src/ReportEditor.tsx`
- Create: `web/maintenance/src/EditLease.tsx`
- Modify: `tests/e2e/fixtures.ts`
- Test: `tests/e2e/11-lease.spec.ts`

**Interfaces**

Saved maintenance detail from task 5 and maintenance role policy from task 2. Task 12 validates the same server-issued credential on save. See the matching detailed task for the route and public type contracts.

- [ ] Write the failing tests for different engineers and same-engineer sessions competing for a lease, server-timed warnings, renewal, saved reads and cancellation.
- [ ] Deliver B20, B22, B24, B33.
- [ ] Run the targeted tests and the increment's previously completed tests.
- [ ] Commit and push with message “feat(edit-lease): grant one server-timed editor lease”.

### Task 12: Save status and notes atomically and notify reporters

- Modify: `src/SnagList.Api/Maintenance/EditStore.cs`
- Modify: `src/SnagList.Api/Maintenance/EditRoutes.cs`
- Modify: `src/SnagList.Api/Maintenance/EditContracts.cs`
- Modify: `src/SnagList.Api/Reporting/ReportingRoutes.cs`
- Modify: `src/SnagList.Api/Reporting/ReportStore.cs`
- Modify: `src/SnagList.Api/Reporting/Contracts.cs`
- Create: `src/SnagList.Api/Database/007_notes_notifications.sql`
- Modify: `web/maintenance/src/ReportDetail.tsx`
- Modify: `web/maintenance/src/ReportEditor.tsx`
- Modify: `web/mobile/src/OwnReports.tsx`
- Create: `web/mobile/src/Notifications.tsx`
- Modify: `web/mobile/src/main.tsx`
- Test: `tests/e2e/12-maintenance-save.spec.ts`

**Interfaces**

Lease row and credential from task 11 and staff detail from task 4. Task 13 adds a closure reason to this save transaction. See the matching detailed task for the route and public type contracts.

- [ ] Write the failing tests for transition matrix, blocker correction paths, expiry in all four reader/editor scenarios, note-only publication.
- [ ] Deliver B13, B14, B15, B16, B19, B21, B23, B34.
- [ ] Run the targeted tests and the increment's previously completed tests.
- [ ] Commit and push with message “feat(maintenance-save): save status and notes atomically and notify reporters”.

### Task 13: Reject a later report as a duplicate

- Modify: `src/SnagList.Api/Maintenance/EditStore.cs`
- Modify: `src/SnagList.Api/Maintenance/EditRoutes.cs`
- Modify: `src/SnagList.Api/Maintenance/EditContracts.cs`
- Modify: `src/SnagList.Api/Maintenance/QueueRoutes.cs`
- Modify: `src/SnagList.Api/Reporting/ReportStore.cs`
- Modify: `src/SnagList.Api/Reporting/Contracts.cs`
- Create: `src/SnagList.Api/Database/008_duplicate_reference.sql`
- Modify: `web/maintenance/src/ReportEditor.tsx`
- Modify: `web/maintenance/src/ReportDetail.tsx`
- Test: `tests/e2e/13-duplicate.spec.ts`

**Interfaces**

Maintenance save transaction and separate DTOs from task 12, private photo reads from task 7. Task 14 exercises reporter redaction in a deployed environment. See the matching detailed task for the route and public type contracts.

- [ ] Write the failing tests for later vs earlier, all invalid references, saved evidence and notification privacy.
- [ ] Deliver B26, B27.
- [ ] Run the targeted tests and the increment's previously completed tests.
- [ ] Commit and push with message “feat(duplicate-closure): reject a later report as a duplicate”.

### Task 14: Verify the deployed candidate and define live promotion

- Modify: `infra/modules/workload/operations.tf`
- Modify: `infra/modules/workload/application.tf`
- Modify: `infra/modules/workload/data.tf`
- Modify: `infra/environments/live/main.tf`
- Modify: `infra/environments/live/variables.tf`
- Modify: `.github/workflows/aws-deploy.yml`
- Modify: `infra/scripts/deploy.sh`
- Create: `infra/scripts/verify-release.sh`
- Modify: `README.md`
- Modify: `infra/modules/workload/outputs.tf`
- Test: `infra/modules/workload/tests/live.tftest.hcl`

**Interfaces**

Uses the digest and shared AWS deployment from task 6, cleanup from task 10 and application paths from tasks 4–13. Use the module's documented deployment outputs.

- [ ] Write the failing tests for live isolation and resilient settings, synthetic deployment, rollback, paired restore and evidence.
- [ ] Deliver Release checks for Q1–Q9, with no additional behaviour IDs.
- [ ] Run the targeted tests and the increment's previously completed tests.
- [ ] Commit and push with message “ci(release-path): verify the deployed candidate and define live promotion”.
