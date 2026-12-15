---
status: accepted
date: 2026-12-15
feature: 3
---

# 0005 — Save maintenance changes atomically

Feature: [SnagList](../features/snaglist/03-architecture.md)

## Context

B15, B19–B24, B26, B33 and B34 require one active editing session, saved-state reads while editing and consistent publication of notes and notifications. Q5, Q6 and Q8 cover refusal, expiry and duplicate closure.

## Decision

Persist a per-report lease in PostgreSQL with an opaque credential unique to the editing instance and a server-calculated deadline. Acquire and mutate it atomically with database locking. Every save validates the current lease credential and deadline, then commits applicable report changes, the note, the notification for a status change and lease release as one unit. Keep each notification recipient bound to the submitting staff member. Use server time for expiration and an accessible local warning based on the last acknowledged deadline.

Read the committed queue and report details directly from PostgreSQL. Use an indexed newest-first order with a unique tie-breaker and keyset pagination for older rows. At ten-second intervals refresh the newest page even while the engineer browses history. Show the newest rows above the history page and keep the cursor and focus stable. A stalled poll must yield to the next scheduled poll. Use a five-second read-to-render budget and refresh immediately on reconnect or return to the tab. Read durable notifications from the API in the staff app. In-app delivery fulfils the accepted behaviours and keeps the local mail catcher available for the course environment.

## Consequences

An expired or competing editor cannot write, regardless of whether another user has opened or changed the report. Note visibility and notification creation track the saved state. Active queue traffic scales with open desktop sessions, so measure refresh and query latency. Browser timer changes cannot extend a server lease.

## Alternatives considered

- Optimistic version checks alone would allow simultaneous editors through B20 and B33.
- App-instance memory locks would lose leases on restart and disagree across application instances.
- Polling only the currently selected history page would hide new reports from engineers browsing older results.
- A separate notification queue or live socket would introduce delivery and recovery work for an in-app notification and a 30-second queue target.
