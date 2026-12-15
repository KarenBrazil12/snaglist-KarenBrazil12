---
feature: 3
slug: snaglist
phase: architect
sources: [01-vision.md, 02-behaviours.md]
---

# SnagList architecture

Build and test the first working slice locally with synthetic data and the existing Docker Keycloak realm. Use the same application image and Terraform modules in a short-lived synthetic AWS test environment before releasing to the organisation's live AWS environment in London. The exercise calls for two single-page apps, one API, object storage for photos, Terraform and GitHub Actions from the first increment. [Architecture constraints](https://github.com/jamiemitchellconsultants/pencils-down-training/blob/0019e5da186a511e68c2809beaa417993973e989/student/prompt-cards/05-architecture-constraints.md) · [Test environment card](https://github.com/jamiemitchellconsultants/pencils-down-training/blob/0019e5da186a511e68c2809beaa417993973e989/student/prompt-cards/06-test-environment.md)

## Components

| Component | Responsibility | Behaviours served |
| --- | --- | --- |
| Mobile reporting app | Phone form, room selection and urgency guidance, camera and attachments, submission and receipt recovery, own reports and in-app notifications. | B1–B9, B16–B17, B19, B25, B27, B29–B32, B34 |
| Desktop maintenance app | All-sites queue and filtering, saved report views, editing and lock warnings, notes, transitions and duplicate closure. | B1, B10–B15, B17, B20–B24, B26, B28–B29, B33–B34 |
| API access policies | Validate access tokens and enforce role, ownership and response boundaries on every protected request, including photo, notification and editing requests. | B1, B12, B16–B17, B19, B26–B29 |
| Reporting and photo handling | Read the site and room catalogue, validate drafts and attachments, store evidence, finalise submissions and recover receipts. | B2–B10, B12, B16–B17, B25, B30–B32 |
| Maintenance and follow-up | Read saved reports and queue entries, manage editing leases, apply maintenance changes and expose saved notes and notifications to the reporter. | B10–B17, B19–B24, B26–B27, B33–B34 |
| Persistence | PostgreSQL stores the catalogue, report data, photo references, submission outcomes, locks, notes and notifications. Private object storage holds photo bytes. | B2–B3, B5–B17, B19–B27, B30–B34 |

## Structure

The mobile and desktop apps are React and TypeScript bundles. They sign in through their own public client registrations and call a single ASP.NET Core API over HTTPS. The API owns submission, maintenance and access rules. In AWS the application image serves both bundles at distinct paths next to the API. Local and Codespaces development can forward separate ports with configured origins and an explicit API origin allowlist. [ADR 0001](../../adr/0001-two-web-apps-one-api.md)

```mermaid
flowchart LR
    Staff[Mobile reporting app] -->|Sign in| IdP[Keycloak or Entra ID]
    Engineer[Desktop maintenance app] -->|Sign in| IdP
    Staff -->|Bearer access token| API[SnagList API]
    Engineer -->|Bearer access token| API
    API -->|Verify issuer keys| IdP
    API --> DB[(PostgreSQL)]
    API --> Photos[(Private photo storage)]
```

### Identity and access

Both apps use OpenID Connect authorization code with PKCE. Keep access tokens in memory and configure the issuer, client, API audience, origins and callbacks per environment. The API validates signature, issuer, audience, expiry, delegated user identity and role claims on every protected request. It keys ownership by Keycloak issuer and subject or by the Entra tenant and object identity, independent of display name or email. Each surface loads protected views only after the API confirms access. [ADR 0002](../../adr/0002-enforce-access-in-the-api.md)

Staff functions require the `StaffMember` role and return the signed-in staff member's own `Report` items, photos, saved notes and notifications. Maintenance functions require the `MaintenanceEngineer` role and may read saved reports across all sites. A user with both roles has both sets of permissions. Staff and maintenance response models are explicit. Only the maintenance model includes the earlier report reference, and the staff notification carries the submitting staff member's report number and resulting status. Photo bytes are fetched through the API after it authorises the parent report or open draft. The API returns no data for denied requests, even when someone knows a report number or attachment identifier.

### Reporting, photos and interrupted confirmation

The staff app keeps editable input in the open tab through capture, attachment failure and submission recovery. **Take photo** opens the phone camera in the form via the browser media API, preferring the outward-facing camera and requesting video only. **Choose photo** uses the system file picker. On phones that offer it, the native camera input provides another capture path. The app stops the camera stream on capture, cancellation or exit. Capture or attachment failure identifies the affected photo and preserves the other fields and attachments. [ADR 0003](../../adr/0003-capture-photos-in-the-browser.md) · [Browser camera permissions and secure contexts](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)

The API issues an opaque draft identifier belonging to the signed-in staff member. The reporting form queries seeded sites and listed rooms and accepts a described area when needed. The API checks the `Site`, `Location`, explicit `Urgency` and evidence again on submission. The photo service bounds image size and decoded dimensions, validates and re-encodes images to strip embedded metadata, and writes an immutable object under an opaque key. A photo counts once its bytes are available and its staged reference is recorded for that draft. The form and API enforce the three-photo limit, including overlapping attachment requests. Failed, removed and abandoned attachments are eligible for cleanup. [ADR 0004](../../adr/0004-make-report-submission-recoverable.md)

Each submission attempt has a stable identifier and an immutable snapshot of the submitted fields and staged photo references. PostgreSQL serialises acceptance and recovery on the owner-bound draft. In one transaction, acceptance creates the `Report` in `Submitted`, assigns a unique `ReportNumber`, links the selected photo objects, and saves the attempt's receipt. An unchanged retry uses the original identifier and payload. If it was already accepted it receives the same receipt. A failure confirmed before acceptance keeps the form and permits a retry.

If the draft changes while an attempt is uncertain, the app blocks submission and asks the API to resolve the original attempt. Under the same lock the API returns its saved receipt, or closes that attempt without a report and permanently rejects a late submission against it. A missing response or a read that finds no receipt is insufficient to establish failure. After a recorded failure, the edited draft can submit with a fresh attempt identifier and normal validation. After acceptance, the API refuses any further acceptance for that draft. The app shows the original receipt and explains the later edits were never submitted. It keeps the edited fields and photos visible, with copyable text, disables all submission paths including keyboard submission, and provides **Discard edits** and a stay-or-leave warning.

The open tab keeps the selected photo bytes in memory even after an attachment is staged. Once an attempt is sent, its selected photo references stay fixed. While the result is uncertain, added or replacement photos stay in the tab and the app leaves every server reference used by the original attempt intact. The read-only B31 form displays the later selection using browser-local previews, independent of who can fetch the accepted report or when the cleanup task removes unlinked uploads. **Discard edits** or confirmed departure releases those local copies. In B32 the app stages the retained added photos and re-stages any expired attachments through the owner-checked API before validating and sending the fresh attempt. [ADR 0004](../../adr/0004-make-report-submission-recoverable.md)

### Maintenance, queue and follow-up

The desktop app queries committed reports from the primary database, with combined site, status and urgency filters applied by the API. Sort newest first by server-recorded `submittedAt`, with the unique report key breaking ties. The same ordering keys form the cursor for paging older results, so new arrivals do not shift the history page. Queue queries use indexed ordering and filters and omit photo bytes.

The unfiltered queue always refreshes its newest page, including while an engineer is browsing older results. On an older page, display recent report rows above the history without moving the cursor or keyboard focus. Each row shows the report number, location, urgency and status and can open the report directly. Use the same query and cursor to read further results if new arrivals exceed one page. Refreshes replace rows by report identity to avoid duplicate entries. [ADR 0005](../../adr/0005-save-maintenance-changes-atomically.md) · [PostgreSQL ordering and limits](https://www.postgresql.org/docs/current/sql-select.html)

Schedule each poll on a ten-second cadence while the connected queue is visible. Budget up to five seconds for the indexed read, network and render. Cancel a stalled request before the next tick and keep the displayed rows while retrying. With one missed or timed-out poll, the next normal render is due within 25 seconds of a successful submission. Refresh immediately after reconnect or when the tab becomes visible. Verify the 30-second target end to end. [ADR 0005](../../adr/0005-save-maintenance-changes-atomically.md)

On an open report, acquiring a `ReportEditLock` atomically claims one lease for one editing session. Distinct editor instances have distinct credentials even if the engineer identity is the same. The API uses database time and checks the session credential and unexpired lease when renewing, cancelling or saving. A field change or **Continue editing** successfully acknowledged before expiry starts a new five-minute period. The app warns with one minute left, displays the last server-confirmed expiry during connection trouble and reconciles it on reconnect. Polling and viewing never renew it. Another session can acquire an expired lease without a background job, and reads always return the last saved report.

The save transaction checks the lease before any change, validates the complete mutation and checks that a duplicate rejection refers to a different, earlier submitted report. On successful save it commits the report changes, any new note, one `StatusNotification` if the status changed, and release of the lease together. A note-only save publishes the note and preserves status. A refused save leaves the saved state and notifications intact and leaves a valid lease subject to its usual deadline. A cancelled or expired editor cannot publish a note. An expired editor can keep unsaved input in the open form and must acquire a new lease to reapply it. A duplicate closure uses the exact explanation in B27, retains both reports and their photos, and keeps the earlier reference within maintenance. [ADR 0005](../../adr/0005-save-maintenance-changes-atomically.md)

## Deployment and runtime

### Environments

| Environment | Where and how it runs | Who can reach it |
| --- | --- | --- |
| Local personal test, first delivery target | One Docker Compose command starts the API and app bundles, PostgreSQL, S3-compatible object storage and the exercise mail catcher. Keycloak is the existing Docker realm outside SnagList's Compose project. Synthetic sites, rooms, reports and photos only. | Developer or tester on their machine. For physical phones, use the temporary device-test access described below. |
| Codespaces or AWS training workspace | Run the same Compose project. The apps and API accept their own published HTTPS origins from configuration. Use the course Keycloak realm for that track when the laptop realm is unreachable. | The developer and assigned testers. Forward app and API ports only as needed for the exercise. SnagList role checks still protect every API operation. |
| Deployed test | Short-lived synthetic deployment in an approved AWS London training or non-production account. It has its own hostname, Terraform state, roles, credentials, database and bucket. Use approved private workload networking when available or provision a small dedicated VPC. | Named testers using Keycloak test identities and HTTPS. Use it for deployed acceptance and a rollback exercise. |
| Live | Organisation-managed production account boundary in AWS London (`eu-west-2`), separate from non-production. A TLS Application Load Balancer serves the ECS Fargate application in private subnets, with private RDS for PostgreSQL and a private S3 bucket. | Staff on site or mobile data and maintenance engineers on desktop via the organisation's HTTPS hostname, subject to Entra and SnagList role policies. Only the load balancer exposes a public application endpoint. |

### Environment adapters

| Concern | Local personal test | Course remote workspace | Deployed test | Live |
| --- | --- | --- | --- | --- |
| Identity and roles | Existing Docker Keycloak realm at one fixed private HTTPS issuer. Public clients `pencilsdown-mobile` and `pencilsdown-desktop`, API audience `pencilsdown-api`, `roles` claim with `staff` and `maintenance`. | Course Keycloak issuer for the track and the same clients, audience and claims. | Non-production Keycloak issuer with equivalent client and claim contracts. | Single-tenant Entra ID, two public SPA registrations and one API registration. Assign `staff` and `maintenance` app roles and grant the delegated API scope. |
| Network, HTTPS and browser camera | Host-only HTTPS for the local issuer. Enable a restricted listener on the private test network during physical-phone sessions. | Configured forwarded HTTPS origins. | AWS load balancer, ACM certificate and organisation DNS. | AWS load balancer, ACM certificate and organisation DNS. |
| Text and workflow data | PostgreSQL container and disposable volume. | Same Compose services, per workspace. | Small encrypted private RDS for PostgreSQL instance with Single-AZ capacity and short backup retention. | Encrypted private RDS for PostgreSQL, Multi-AZ with point-in-time recovery. |
| Photo bytes | Private S3-compatible container and disposable volume. | Same Compose services, per workspace. | Private, encrypted and versioned Amazon S3 bucket. | Private, encrypted and versioned Amazon S3 bucket in London. |
| Messaging and scheduled work | In-app notifications persist in PostgreSQL. Mailpit is available for the exercise with SnagList SMTP unconfigured. Run photo cleanup as a repeatable local command. | Same Compose adapters. | In-app notifications and an on-demand Fargate cleanup task. | In-app notifications and an EventBridge-scheduled Fargate cleanup task. |
| Secrets and telemetry | Local Docker configuration and generated or injected credentials. Structured logs are visible locally. | Workspace secrets and container logs. | IAM task roles, Secrets Manager and CloudWatch in the test account or environment. | IAM task roles, Secrets Manager and CloudWatch in the live environment. |
| Build and deployment | GitHub Actions builds and tests the images and boots a disposable Compose deployment from the first increment. | Same images and Compose workflow. | GitHub Actions deploys the verified image digest from ECR. Terraform plans on PRs and applies through an approved workflow. | Promote the accepted digest through an approved GitHub environment. Use GitHub OIDC for scoped AWS roles and Terraform for infrastructure. |

### Physical-phone access to the local environment

Keep the existing Keycloak container bound to loopback and configure its synthetic realm with a fixed private HTTPS front-end URL before seeding SnagList. The laptop browser and API container resolve and trust that hostname through a host-only proxy route. For a device session, enable a second listener on a private test network or laptop hotspot, restricted to the test phone. The phone resolves the same identity hostname to that listener and trusts the certificate. The proxy serves SnagList at a separate HTTPS hostname and limits identity traffic to the selected realm's sign-in and token endpoints, discovery, signing keys and sign-in assets. Keycloak administration, other realms and management endpoints stay on the host. Disable the device-facing listener after testing. [ADR 0006](../../adr/0006-stage-delivery-local-first.md) · [Keycloak reverse-proxy guidance](https://www.keycloak.org/server/reverseproxy)

Use the same exact issuer in both SPAs and the API for laptop and phone sessions, with exact app callbacks and origins. Verify that the discovery issuer matches the API configuration before signing in. Changing listener reachability preserves both the issuer and the account's subject, so the same synthetic account can open its existing reports on either device. If any local fixtures were seeded under the old loopback issuer, reset and reseed the disposable SnagList data once under the fixed issuer. If a restricted listener or trusted test certificate is unavailable, run the physical-phone cases in the deployed synthetic test environment. [ADR 0002](../../adr/0002-enforce-access-in-the-api.md) · [Keycloak hostname configuration](https://www.keycloak.org/server/hostname)

### Architect's calls

- The first increment delivers the local walking skeleton: sign-in, the build and test pipeline, a Compose deployment and the infrastructure baseline. Use GitHub Actions to exercise build, test and local deployment from that increment and validate Terraform. Verify the first working slice locally before deploying to AWS test. The README will cover startup, resetting and seeding disposable test data. [ADR 0006](../../adr/0006-stage-delivery-local-first.md) · [Module 6](https://github.com/jamiemitchellconsultants/pencils-down-training/blob/0019e5da186a511e68c2809beaa417993973e989/student/06-analyst-architect-developer.md)
- Use a responsive mobile web app and browser camera, so staff can report from supported phones without an installation. Keep the two clients' URLs and the API URL configurable for the course. Require a connected session for submission and maintenance changes. The first slice has no facilities system integration. [ADR 0001](../../adr/0001-two-web-apps-one-api.md) · [ADR 0003](../../adr/0003-capture-photos-in-the-browser.md)
- Use the same Terraform modules in test and live, with separate root configurations, state and deployment roles. The short-lived test uses one small Fargate task, Single-AZ RDS, short retention and the same security boundaries as live. Reuse approved network services when available and tear down the test workload after the exercise. [ADR 0007](../../adr/0007-host-the-aws-environments-with-terraform.md)
- Run at least two live application tasks across two Availability Zones and a Multi-AZ database. Scale tasks on sustained load, and watch availability, latency, queue query performance and database connections. Keep logs free of photos, notes, report content and identity tokens. Report detail and photo responses use private, non-cacheable delivery. [ADR 0007](../../adr/0007-host-the-aws-environments-with-terraform.md)
- Start live with 14 days of database point-in-time recovery and keep recoverable photo versions for at least the same window. Test restoration of both stores together before live release. The backup window applies to recovery copies. [ADR 0004](../../adr/0004-make-report-submission-recoverable.md) · [ADR 0007](../../adr/0007-host-the-aws-environments-with-terraform.md)
- Use an idempotent maintenance task to remove abandoned photo uploads. It fences a staged reference in PostgreSQL before deletion and retries incomplete deletes. The task cannot reach committed photo references through its deletion workflow. Queue refresh, edit-lock expiry and in-app notification delivery work independently of this task. [ADR 0004](../../adr/0004-make-report-submission-recoverable.md) · [ADR 0005](../../adr/0005-save-maintenance-changes-atomically.md)

## Traceability

| ID | Components or mechanisms |
| --- | --- |
| B1 | Both apps and the API use external identity accounts and enforce role access. |
| B2 | Mobile form and reporting API validate the selected room, description and chosen urgency. |
| B3 | Mobile form and reporting API persist a described location, photo and `Unsure`. |
| B4 | Mobile form starts with all four urgency choices unselected and displays the agreed help. |
| B5 | Mobile attachment controls and API draft ownership and count checks preserve accepted photos. |
| B6 | Mobile form and reporting API validate location, explicit urgency and evidence with field-level errors. |
| B7 | Reporting stores one report and number in a transaction. The mobile receipt and own-report view show the number. |
| B8 | The mobile form preserves the draft while the reporting API resolves whether the attempt failed. |
| B9 | Reporting returns the saved receipt for the original attempt. The queue reads one committed row. |
| B10 | Maintenance queue automatically refreshes the committed all-sites view. |
| B11 | Maintenance queue and API apply combined filters and restore the unfiltered view. |
| B12 | Maintenance detail reads the saved snapshot, attached objects and any maintenance-only reference. |
| B13 | Maintenance save validates assessed urgency and commits `Triaged` under the active lease. |
| B14 | Maintenance transaction enforces the transition table and closure explanation rules. |
| B15 | Save validation refuses the whole mutation. The editor keeps its input and the valid lease. |
| B16 | Staff detail returns the owned report's saved status, notes and closure explanation. |
| B17 | API policies bind staff reads to ownership and authorise maintenance across all sites. |
| B19 | Maintenance save persists one recipient-bound notification per committed status change. The staff app links to the report. |
| B20 | A single database claim grants one active maintenance edit while other readers see the saved report. |
| B21 | Save and cancel both release the lease. Only a successful save publishes a note. |
| B22 | Server lease deadline and client renewal and reconnect handling implement the five-minute period. |
| B23 | Save rejects an expired lease independently of later activity. The editor keeps recoverable input. |
| B24 | Editor uses server expiry to warn at one minute and offer keyboard-operable renewal. |
| B25 | Mobile and photo API report the affected attachment and preserve other input and attachments. |
| B26 | Maintenance save validates earlier-report linkage and writes the duplicate closure atomically. |
| B27 | Staff receive one notification and see the standard explanation in the report detail. Only maintenance sees the reference. |
| B28 | The desktop entry guard and server policies deny staff-only access to the maintenance app and its protected functions. |
| B29 | Both app entry checks and API policies deny protected reads and writes to accounts with neither role. |
| B30 | Phone camera returns a new attachment to the still-open mobile form. |
| B31 | The API returns the original receipt and blocks another acceptance. The mobile form shows later edits read-only. |
| B32 | The API closes the failed attempt. The mobile form validates the retained edited draft for a fresh attempt. |
| B33 | Editing lease credentials identify one editor instance, including among sessions of the same engineer. |
| B34 | Maintenance save publishes a note atomically. A note-only save keeps the same status and creates zero notifications. |

### Quality attributes and acceptance observations

| ID | Mechanism and observation |
| --- | --- |
| Q1 | Use a signed-in physical phone at the local HTTPS endpoint or in deployed test, with a seeded site and room and a synthetic printed scene for the camera. Use current iOS Safari and Android Chrome, with the same fixture and a recorded Wi-Fi profile. On each device time form opening through visible receipt, once with description only and once taking and attaching a new photo inside the timed run. Choose urgency explicitly in both, including `Unsure` in one. Record device, browser, connection and elapsed time for each run. Each must be under 60 seconds. Record camera permission state and allow it during the timed run if the browser asks. |
| Q2 | With the unfiltered desktop queue open, submit from each of two synthetic sites and time from successful receipt to the visible row without a manual refresh. Exercise the newest page and an older history page, with a submission just after a poll. In a separate run, force one queue poll to time out and verify the next tick recovers. Record the response and render times, check each row appears within 30 seconds and verify both sites remain visible in the same queue. |
| Q3 | Test the two staff-only identities, maintenance identity, account with neither role, and signed-out session in both UIs and by direct requests. Include queue, detail, photo, notification and maintenance write routes. Verify ownership, maintenance access across sites, the active lease requirement and the redaction of duplicate references. For local device testing, submit a synthetic report on the laptop and open it on the phone as the same Keycloak user. Confirm the API requires the configured issuer in both cases. |
| Q4 | Use keyboard-only reporting, staff follow-up and desktop status update, including **Continue editing**. Use a screen reader for accessible names, validation, confirmation, status and expiry announcements. Preserve focus and use live announcements for dynamic feedback. |
| Q5 | Interrupt receipt delivery after commit and retry unchanged. Verify one report and number. Refuse a status change with a new note in the editor and compare saved data and notifications before and after. Exercise recovery by correcting the blocker and by choosing a permitted transition in separate runs, then verify one notification per successful transition. |
| Q6 | Race independent sessions of different engineers, then two sessions for one engineer. Verify one writer and saved reads, release on save and cancel, field-change renewal, warning timing and keyboard renewal. Attempt stale saves after expiry in four runs where the second engineer leaves the report alone, views it, opens it for editing, or saves a change. In every run verify refusal, the expiry message, preserved saved state and no notification from the expired editor. Use a controlled clock for deterministic service tests and a real five-minute expiry in the deployed walkthrough. |
| Q7 | Force one attachment to fail with other attachments and valid input present. Check recovery and successful submission of the valid remainder. Exercise failure of the only evidence and recovery by photo or description. Retry a photo successfully with location still missing and verify validation blocks submission. |
| Q8 | Submit two reports with distinct staff and evidence. Close the later one as a duplicate by referencing the earlier one. Verify both sets of evidence, unchanged earlier report, one notification to the later reporter, the B27 explanation and maintenance-only reference. |
| Q9 | Interrupt confirmation after commit and before acceptance in separate runs. Add a new photo, edit fields and try to submit while the outcome is uncertain. Verify no new report. In B31 verify the new photo stays visible in read-only review even when its draft photo endpoint is unavailable. Check the original receipt and evidence, copyable text, ineffective keyboard submit, stay, **Discard edits** and confirmed departure. In B32 verify that the added photo can be uploaded with the edited draft and that the new report and receipt appear only after the earlier failure is definitive. |

## Decisions

- [ADR 0001 — Two web apps, one API](../../adr/0001-two-web-apps-one-api.md)
- [ADR 0002 — Enforce access in the API](../../adr/0002-enforce-access-in-the-api.md)
- [ADR 0003 — Capture photos in the browser](../../adr/0003-capture-photos-in-the-browser.md)
- [ADR 0004 — Make report submission recoverable](../../adr/0004-make-report-submission-recoverable.md)
- [ADR 0005 — Save maintenance changes atomically](../../adr/0005-save-maintenance-changes-atomically.md)
- [ADR 0006 — Stage delivery local-first](../../adr/0006-stage-delivery-local-first.md)
- [ADR 0007 — Host the AWS environments with Terraform](../../adr/0007-host-the-aws-environments-with-terraform.md)
