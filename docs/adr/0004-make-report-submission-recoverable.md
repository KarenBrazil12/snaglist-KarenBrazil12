---
status: accepted
date: 2026-12-15
feature: 3
---

# 0004 — Make report submission recoverable

Feature: [SnagList](../features/snaglist/03-architecture.md)

## Context

B7–B9, B31, B32 and Q5 and Q9 require a single report and stable receipt when confirmation is interrupted. The edited retry also needs a definitive failure result before it may create a new report. The exercise places photo bytes in object storage, while the report and receipt must commit together.

## Decision

Use private immutable objects for validated photo bytes and PostgreSQL for their references, the owner-bound draft and its attempts. Reserve an object key in PostgreSQL before uploading, then record upload completion and the object version where supported. Commit a report, its references and its receipt in one transaction after verifying the selected objects were successfully staged and still belong to the draft. A draft has at most one accepted report and each attempt identifies one immutable payload. Keep the accepted draft-to-receipt link for as long as the report exists.

Resolve an uncertain attempt using the same database lock as submission. The API either returns the committed receipt or records a terminal no-report outcome that also fences any late request for that attempt. A same-details resend can complete the existing attempt or recover its receipt. A fresh attempt is allowed only for an unaccepted draft after its earlier uncertain attempt has been closed. Limit retention of abandoned drafts and their unlinked staged photos. After cleanup an expired server-issued draft ID stays invalid.

Keep the current attachment selection and its preview bytes in the open staff tab. An unresolved attempt keeps its original manifest. Added or replaced photos in the edited form remain local while resolution is pending. On B31 recovery the form renders read-only previews from those local bytes, even after draft access closes or unlinked objects are cleaned up. Discarding the edits or leaving releases the previews and bytes. On B32 recovery the app uploads new photos and re-stages any expired attachments from the retained bytes before retrying through the usual owner checks.

Use the same immutable object key on promotion from staged to committed. Coordinate cleanup and submission using the database reference state. Only a staged, unlinked reference that has passed its grace period can be marked for deletion. Fence it before deleting so new submissions cannot link it, then retry incomplete deletes. Include incomplete uploads in reconciliation and expire abandoned multipart uploads. Commit a photo reference only after storage confirms the bytes. Use versioning and a recovery window covering the database backup window in AWS.

## Consequences

The queue reads accepted reports directly. A dropped response can recover the original receipt and the edited form can stay available without creating another report. A storage write can outlive a failed database operation, so the cleanup task and restore exercise must cover both stores. Querying for a missing receipt alone gives no assurance that an earlier request cannot still commit.

## Alternatives considered

- Retrying on timeout with a new identifier can create two reports.
- Matching by description or photo could collapse two independent submissions that maintenance needs to keep distinct.
- Storing bytes with each report would simplify backup alignment but depart from the object storage requirement.
- Moving photos between staging and final buckets during submission would introduce another storage operation into confirmation and require repair after partial failure.
