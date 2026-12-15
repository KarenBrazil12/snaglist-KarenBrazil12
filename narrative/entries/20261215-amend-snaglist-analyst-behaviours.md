---
date: 2026-12-15
slug: amend-snaglist-analyst-behaviours
title: "Amend SnagList Analyst behaviours"
summary: "Publish notes only after a successful save. Enforce one editing session per report, even when two sessions belong to the same engineer. Let staff take and attach a photo during reporting, and include that work in the timed phone run."
kind: product
status: accepted
sequence: 2026-12-15T12:36:15.000Z
evidence: "https://github.com/KarenBrazil12/snaglist-KarenBrazil12/pull/16; merge commit cde4c581595b9e5a9df7a9f7cb09c7e67615c498"
---

## Context

The Architect needed testable outcomes for five cases left ambiguous in the merged Analyst specification. The Product Owner resolved those cases before architecture work began. [Architect pushback on Feature #3](https://github.com/KarenBrazil12/snaglist-KarenBrazil12/issues/5#issuecomment-7734053929)

## Decision

Publish notes only after a successful save. Enforce one editing session per report, even when two sessions belong to the same engineer. Let staff take and attach a photo during reporting, and include that work in the timed phone run. Use a standard reporter-facing explanation when maintenance rejects a duplicate and restrict the earlier report reference to maintenance. Check the original outcome before accepting an edited retry after interrupted confirmation.

## Consequences

The Architect can design and test these cases against explicit behaviours and the updated ontology. Recovering a successful original attempt returns its original receipt and keeps later edits in the recovered form for review and copying. Submission is disabled from that form, and staff can discard the edits or confirm leaving. When the original attempt failed, the edited draft can proceed through normal submission validation. The Architect owns camera integration and the repeatable acceptance setup for the under-60-second reporting target.
