---
status: accepted
date: 2026-12-15
feature: 3
---

# 0001 — Two web apps, one API

Feature: [SnagList](../features/snaglist/03-architecture.md)

## Context

Staff need a fast phone workflow and engineers need a desktop queue with independent editing. The exercise specifies two SPAs over one API. The repository's development container already includes Node and .NET 10.

## Decision

Use two React and TypeScript SPAs built with Vite, with a small shared API client and accessible form controls. Use a modular ASP.NET Core 10 API and PostgreSQL. Run one application image that serves both bundles and the API in AWS. Support separate origins in local development and Codespaces via runtime configuration. PostgreSQL supplies transactions, constraints and row-level coordination for receipts and editing. Photo bytes remain in object storage. [Course architecture card](https://github.com/jamiemitchellconsultants/pencils-down-training/blob/0019e5da186a511e68c2809beaa417993973e989/student/prompt-cards/05-architecture-constraints.md)

## Consequences

The apps can evolve their workflows separately while the API enforces one set of rules. One application deployment keeps client and API versions aligned. API changes still need to accommodate earlier tabs that remain open during a deployment. Keep photo content out of queue queries and exercise indexed filters with synthetic data before release.

## Alternatives considered

- Separate API services per app would duplicate shared report and access rules.
- A single SPA with role modes would couple the two workflows and depart from the exercise.
- A document database would move more of the cross-record consistency rules for submission, editing and notifications into application code.
