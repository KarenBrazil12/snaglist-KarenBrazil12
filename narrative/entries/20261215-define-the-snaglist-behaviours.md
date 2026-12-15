---
date: 2026-12-15
slug: define-the-snaglist-behaviours
title: "Define the SnagList behaviours"
summary: "Require a deliberate urgency choice, allow submission with a location and a description or successfully attached photo, and give maintenance one active editing session per report. Expired sessions cannot save."
kind: product
status: accepted
sequence: 2026-12-15T11:22:42.000Z
evidence: "https://github.com/KarenBrazil12/snaglist-KarenBrazil12/pull/14; merge commit cb0c63174f64c1f27314d597de96cacbd9de9805"
---

## Context

The product vision calls for fast phone reporting, an all-sites maintenance queue and visible follow-up. The Analyst review clarified how the first slice should handle missing information, failed attachments and submissions, concurrent edits and separately submitted duplicate reports.

## Decision

Require a deliberate urgency choice, allow submission with a location and a description or successfully attached photo, and give maintenance one active editing session per report. Expired sessions cannot save. The desktop maintenance application and its functions require the maintenance role, and protected SnagList functions require a permitted role. Keep the existing status model. A later duplicate is rejected with a maintenance-only reference to the earlier report, and reporters receive status updates in SnagList.

## Consequences

Acceptance can verify the under-one-minute reporting and 30-second queue targets, the report access rules, recovery after failures, and the five-minute editing inactivity window. Both reports retain their evidence after a duplicate closure. Individual engineer assignment and email notifications are parked for a future slice.
