---
feature: 3
slug: snaglist
phase: po
---

# SnagList vision

## Problem

When staff notice a building issue, some tell their manager, some call the help desk, and others are unsure what to do. Staff need one place to report what they saw even when they cannot judge the urgency or impact. Maintenance engineers need one queue across all sites so they can see new reports, decide what needs attention and tell staff what happened.

## Users

- `StaffMember` — a person at a site who uses their phone to report a snag and follow its progress.
- `MaintenanceEngineer` — a maintenance staff member who works through reports from all sites on a desktop, assesses urgency and records what was done.

## Outcomes and measures

| Outcome | Measure |
| --- | --- |
| Staff can report a snag quickly, even when they are unsure of its urgency. | A staff member can go from starting a report on their phone to seeing confirmation in under 60 seconds. |
| Staff know their report was received. | Each successful submission shows a confirmation with an issue number. |
| Maintenance engineers can see new reports promptly. | Each successfully submitted report appears in the maintenance queue as submitted within 30 seconds, ready for triage. |
| Staff can follow what happens to their reports. | Staff can see the current status of every report they submitted and are told whenever that status changes. |

## Scope

- Staff report snags from a phone. They can provide a short description with or in place of photos and can include up to three photos. They record the location, preferably by selecting a known location or room, and can indicate that they are unsure of the urgency.
- Staff receive confirmation and an issue number after a successful submission and can return to see the current status of their own reports.
- Maintenance staff use a desktop web app to see all reports across all sites and filter by site, status and urgency. They can triage reports, assess uncertain urgency, update status, leave a note visible to the reporter, and resolve or reject a report with a reason.
- Sign-in uses the organisation's identity provider, with Entra ID in production and the local Keycloak realm for testing. Staff report snags and maintenance staff have access to the triage and resolution workflow. Account management stays with the identity provider.
- The first release is in English.

## Out of scope

- Assigning snags to individual engineers.
- Offline use.
- Integration with existing facilities systems.
- Analytics dashboards.
- Languages other than English.

## Research

- The GOV.UK Design System recommends confirming that a transaction is complete, showing a reference number when one exists, and telling users what to expect next. This supports giving staff a clear receipt they can refer to later. [GOV.UK Design System — Confirmation pages](https://design-system.service.gov.uk/patterns/confirmation-pages/)
- NYC311 gives people a service request number with their confirmation, lets them use that number to look up progress, and sends updates to people who provide contact details. This is a comparable example of giving reporters both a way to check progress and updates when work advances. [NYC311 — Service Requests](https://portal.311.nyc.gov/article/?kanumber=KA-03116) · [NYC311 — Look Up Service Requests](https://portal.311.nyc.gov/check-status//)

## In the PO's own words

This section records what the Product Owner said. The sections above set out the vision.

> It's a bit of a mess today. Some people mention issues to their manager, some call the help desk, and others just don't know what to do. SnagList would be the central place for people to go and log the issue even if they don't know a lot about the urgency or impact. They should be able to record the issue in under a minute.

> The mobile app must let staff take a photo of the issue, of the location and any other distinguishing images. They can take up to three photos. They can write a short description as well to support or in place of the photos. Ideally they'd have a list of locations or rooms to select from a dropdown and be able to set the urgency if known, or select unsure. They should be able to check the status of their reported issue. Reporting should take less than a minute.

> They should get a successful confirmation and an issue number.

> The desktop app must let engineers work from a desktop. They need a web app showing all snags across all sites, with filtering for site, status and urgency. They should be able to triage, including assessing the unsure urgency snags, update the status, add a note for the reporter to see, and resolve or reject with a reason. The app is only for maintenance staff and the reporter should be told when the status changes.

> Sign-in must use the local Keycloak realm that is set up on this laptop in Docker for testing, clients pencilsdown-mobile and pencilsdown-desktop, API audience pencilsdown-api, roles in the "roles" claim. For live/production the sign-in must use Entra ID. Nobody creates accounts in SnagList. There are two roles, staff, who report, and maintenance, who triage and resolve.

> Out of scope for this version: assigning snags to individual engineers, offline use, integration with existing facilities systems, and analytics dashboards, and languages other than English.

> I see no reason it shouldn't appear within, say, 30 seconds. There shouldn't be any checks or changes at this point.
