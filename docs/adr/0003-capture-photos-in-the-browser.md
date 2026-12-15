---
status: accepted
date: 2026-12-15
feature: 3
---

# 0003 — Capture photos in the browser

Feature: [SnagList](../features/snaglist/03-architecture.md)

## Context

B3, B5, B6, B25 and B30 require staff to take or choose a photo while preserving the open draft. Q1 includes new capture and attachment within a timed run. The first release is online and the exercise calls for a mobile SPA.

## Decision

Offer an in-form camera using the web media API on an HTTPS origin, asking for camera access after the user selects **Take photo**. Prefer the outward-facing camera and release it when capture ends. Support choosing a file and a native camera input on phones that expose it. Carry the resulting photo into the same attachment flow, with size and type validation and consistent error handling. [MediaDevices.getUserMedia](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia) · [HTML file input capture](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/capture)

## Consequences

Staff can capture evidence inside the reporting task while continuing to use the other fields. Verify the path on real supported phones with a trusted HTTPS test origin and test permission denial and recovery. The under-60-second acceptance run includes capture and attachment of the new image.

## Alternatives considered

- A platform-specific app adds distribution and release work to a small online workflow.
- A file picker alone leaves capture availability to the device picker and gives less control over B30.
