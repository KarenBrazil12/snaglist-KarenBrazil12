---
feature: 3
slug: snaglist
phase: analyst
sources: [01-vision.md]
---

# SnagList behaviours

## Behaviours

### Staff can report a snag quickly, even when they are unsure of its urgency

#### B1 — Sign in with a permitted role (P1)

- **Given** a person has a `StaffMember` or `MaintenanceEngineer` role with the identity provider for the environment.
- **When** they sign in and return to SnagList.
- **Then** they can use the functions for their role. The identity provider manages their account.

#### B28 — Deny the desktop maintenance application to staff-only accounts (P1)

- **Given** a person is signed in with the `StaffMember` role and lacks the `MaintenanceEngineer` role.
- **When** they try to open the desktop maintenance application or directly request its queue, report details, or a maintenance action such as acquiring an edit lock, changing urgency or status, or adding a note.
- **Then** SnagList denies the application and each requested maintenance function. The account can still submit reports and view its own reports and notifications through the staff application.

#### B29 — Deny protected functions to signed-in accounts with neither role (P1)

- **Given** a person has signed in successfully but has neither the `StaffMember` nor the `MaintenanceEngineer` role.
- **When** they try to submit, list or open reports, read in-app status notifications, or open the desktop maintenance application or use its functions.
- **Then** SnagList denies every attempted protected function, returns no protected report or notification data, and records no submission or change.

#### B2 — Report a snag from a listed room with a description (P1)

- **Given** a signed-in `StaffMember` knows the `Site` and the room where they saw a `Snag`.
- **When** they start a `Report` on their phone, select the `Site` and one of its listed rooms, enter a short non-blank description, choose `Normal` urgency, and submit without a photo.
- **Then** SnagList accepts the `Report` with the selected `Location`, the description and `Normal` urgency.

#### B3 — Describe an unlisted location and report with a photo (P1)

- **Given** a signed-in `StaffMember` can identify the `Site`, but the room or area is absent from its list.
- **When** they select the `Site`, type a non-blank description of the area, attach a `ReportPhoto`, explicitly choose `Unsure` urgency, and submit with the snag description blank.
- **Then** SnagList accepts the `Report` with the described `Location`, the photo and `Unsure` urgency. The photo may show how to recognise the `Location`. B30 covers taking the photo during reporting.

#### B30 — Take and attach a new photo during reporting (P1)

- **Given** a signed-in `StaffMember` is filling in a draft `Report` on their phone and has already entered a `Location`, a description and an `Urgency` choice. The draft has fewer than three attached photos.
- **When** they use the phone camera during reporting to take a new photo and attach it successfully.
- **Then** the open draft shows the new `ReportPhoto` alongside all existing attachments and retains every entry. The staff member can continue reporting. B5, B25 and B6 apply to photos taken during reporting.

#### B4 — Help staff choose urgency (P1)

- **Given** a `StaffMember` has opened a new `Report` and has yet to make an `Urgency` choice.
- **When** they view the `Urgency` choices.
- **Then** the four choices are unselected and each has a short explanation and example. The staff member must select one, including `Unsure` if appropriate, before submitting.

| Urgency | Explanation | Example |
| --- | --- | --- |
| `Low` | Minor issue with little immediate impact. | A scuff on a corridor wall. |
| `Normal` | Issue that needs attention, with the area still usable. | One failed light in an otherwise lit room. |
| `High` | Issue that seriously affects use of the area. | A leak that makes a room unusable. |
| `Unsure` | The staff member cannot judge the urgency. | A damp patch whose source and extent are unclear. |

#### B5 — Keep reports within the photo limit (P1)

- **Given** a draft `Report` already has three successfully attached `ReportPhoto` items.
- **When** the `StaffMember` tries to attach a fourth photo, including one they have just taken on the phone.
- **Then** SnagList explains the three-photo limit, leaves the existing attachments and other entries intact, and lets the staff member remove or replace a photo before submitting.

#### B25 — Recover from a failed photo attachment (P1)

- **Given** a `StaffMember` has entered details for a `Report` and attempts to attach a photo, including a photo taken during reporting.
- **When** that photo fails to attach.
- **Then** SnagList identifies the failed photo and preserves all entered details and successfully attached `ReportPhoto` items. The staff member can retry the attachment or continue without it. They can submit when the remaining report meets B6. If the failed photo was their only evidence, they must successfully attach a photo or enter a non-blank snag description before submitting.

#### B6 — Help staff complete missing information (P1)

- **Given** a `StaffMember` has entered some details of a `Report`.
- **When** they try to submit with at least one required part missing. A report needs a `Site`, a listed room or non-blank area description, an explicit `Urgency` choice, and a non-blank snag description or at least one successfully attached `ReportPhoto`. A photo taken during reporting satisfies the evidence requirement once it is successfully attached.
- **Then** SnagList identifies what needs to be supplied, preserves what the staff member already entered, and leaves the `Report` unsubmitted.

### Staff know their report was received

#### B7 — Confirm a successful report (P1)

- **Given** a `StaffMember` has entered a valid `Report`.
- **When** SnagList accepts the submission.
- **Then** it records one `Report` in `Submitted`, shows confirmation with its `ReportNumber`, and makes that same number available when the staff member later opens the `Report`.

#### B8 — Recover from a failed submission (P1)

- **Given** a `StaffMember` is sending a valid `Report`.
- **When** the attempt fails before SnagList accepts it.
- **Then** the staff member sees a failure message and can retry with the details, photos and `Urgency` choice they entered. They receive a `ReportNumber` only after a successful submission.

#### B9 — Recover when the confirmation was interrupted (P1)

- **Given** SnagList accepted a submission, but the `StaffMember` lost the connection before seeing confirmation.
- **When** they retry that same submission from the still-open form without changing its details.
- **Then** SnagList confirms the existing `Report` with its original `ReportNumber`, and the maintenance queue has one entry for that submission.

B31 and B32 cover retries with edited details while the first attempt's outcome is unknown. B8 covers a known failure.

#### B31 — Recover the original receipt when an edited retry follows a successful submission (P1)

- **Given** SnagList accepted a `Report`, but the `StaffMember` lost the connection before seeing confirmation and edited the still-open form without knowing the original outcome.
- **When** they try to submit the edited details.
- **Then** SnagList blocks the edited submission while the original outcome is unknown. Once it confirms the original was accepted, it shows the original receipt and `ReportNumber` and explains that the later edits were never submitted. It keeps the edited fields and photos available in the open form for review, with text available to copy. The recovered form is read-only and disables all submission actions, including keyboard submission. Any attempted resubmission leaves the saved report and its photos intact, with one entry in the maintenance queue. The staff member can choose **Discard edits**. If they try to leave with edits still present, SnagList warns that leaving will discard them and lets them stay or confirm leaving.

#### B32 — Submit edited details after confirming the original attempt failed (P1)

- **Given** the `StaffMember` lost the connection before seeing confirmation after a submission attempt that created no `Report`, and they edited the still-open form without knowing the original outcome.
- **When** they try to submit the edited details.
- **Then** SnagList keeps the edited details and photos available and blocks submission while the original outcome is unknown. Once it confirms the original attempt created no report, the staff member can submit the edited draft if it meets B6. On successful submission, SnagList records one `Report` with the edited details and shows its `ReportNumber`.

### Maintenance engineers can see new reports promptly

#### B10 — Show new reports in the all-sites queue (P1)

- **Given** a `MaintenanceEngineer` has the unfiltered maintenance queue open and a `StaffMember` at any `Site` has entered a valid `Report`.
- **When** the staff member successfully submits it.
- **Then** the new entry appears in the queue with the submitted `Location` and `Urgency`, its `ReportNumber` and `Submitted` status. Reports at other sites remain visible in the same queue. Q2 sets the time limit.

#### B11 — Find reports by site, status and urgency (P1)

- **Given** a `MaintenanceEngineer` sees reports from multiple sites with different values for `ReportStatus` and `Urgency`.
- **When** they apply one or more filters for `Site`, `ReportStatus` or `Urgency`, including `Unsure`.
- **Then** the queue shows entries matching all selected filters. Clearing the filters restores the all-sites queue.

#### B12 — Open the submitted details (P1)

- **Given** a `MaintenanceEngineer` sees a `Report` in the queue.
- **When** they open it.
- **Then** they can read its saved `ReportNumber`, `Location`, `Urgency`, `ReportStatus`, any description and all attached `ReportPhoto` items, including while another engineer is editing. If it was rejected as a duplicate, they can also see the reference to the earlier report.

#### B13 — Assess an unsure report during triage (P1)

- **Given** a `MaintenanceEngineer` holds the active `ReportEditLock` for a `Submitted` report with `Unsure` urgency.
- **When** they set its `Urgency` to `Low`, `Normal` or `High` and mark it `Triaged`.
- **Then** the new `Urgency` and `ReportStatus` appear on the report and in the queue.

#### B14 — Apply a permitted status change (P1)

- **Given** a `MaintenanceEngineer` holds the active `ReportEditLock` for a report in one of the open statuses in the table below.
- **When** they choose a permitted next status. A move to `Triaged` requires an assessed `Urgency`. The engineer supplies a non-blank explanation for `Resolved` and for `Rejected` closures other than duplicates. B26 covers duplicate rejection.
- **Then** the report and queue show the new `ReportStatus`. For `Resolved`, the report records the engineer's explanation of what was done to address the snag. For `Rejected`, it records the engineer's reason or the standard duplicate explanation from B26.

| Current status | Permitted next statuses |
| --- | --- |
| `Submitted` | `Triaged`, `Rejected` |
| `Triaged` | `InProgress`, `Resolved`, `Rejected` |
| `InProgress` | `Resolved`, `Rejected` |
| `Resolved` | None |
| `Rejected` | None |

#### B15 — Preserve the report when a status change fails (P1)

- **Given** a `MaintenanceEngineer` holds the active `ReportEditLock` and is preparing a status change, with other values entered where applicable.
- **When** they submit a transition outside the table, attempt to mark the report `Triaged` while its `Urgency` is still `Unsure`, try to close it without a non-blank explanation where one is required, or try to reject it as a duplicate without referencing a valid earlier report.
- **Then** SnagList leaves the entire saved `Report` unchanged, leaves any new `ReportNote` unpublished and creates no `StatusNotification`. It identifies the blocker and preserves the unsaved input. The refusal itself leaves the lock active under the usual inactivity limit, so the engineer can correct and retry or select a permitted transition.

#### B20 — Reserve a report for one active editor (P1)

- **Given** two different `MaintenanceEngineer` users can view the same open `Report` and it has no active `ReportEditLock`.
- **When** both engineers try to open it for editing.
- **Then** one editing session receives the `ReportEditLock` and can make changes. The other engineer can read the last saved version and sees that another engineer is editing it.

#### B33 — Enforce the edit lock across sessions signed in as the same engineer (P1)

- **Given** a `MaintenanceEngineer` is signed in to two independent sessions that can view the same open `Report`, and the report has no active `ReportEditLock`.
- **When** both sessions request editing before either one releases a lock.
- **Then** exactly one session receives the `ReportEditLock` and can save maintenance changes. The other session shows that the report is already being edited, can read the last saved version and cannot save changes through that session.

#### B21 — Release a report after saving or cancelling (P1)

- **Given** a `MaintenanceEngineer` holds the active `ReportEditLock`.
- **When** they save successfully or explicitly cancel editing.
- **Then** SnagList releases the lock. If the `Report` is still open, another engineer can edit it. Cancelling leaves the saved `Report` unchanged and any new `ReportNote` unpublished.

#### B22 — Release an abandoned edit (P1)

- **Given** a `MaintenanceEngineer` holds the `ReportEditLock` on an open `Report`. Starting the edit, changing an edit field or choosing **Continue editing** before expiry starts a fresh five-minute period.
- **When** five minutes elapse after the most recent of those actions.
- **Then** the lock expires and another engineer can open the last saved version for editing. SnagList tells the first engineer that their lock expired in the open editor, or when the editor reconnects.

#### B23 — Refuse a save from an expired editing session (P1)

- **Given** an engineer's `ReportEditLock` expired, regardless of whether another engineer has since viewed, opened for editing or changed the `Report`.
- **When** the first engineer tries to save an otherwise valid change from the expired editing session.
- **Then** SnagList refuses the save and explains that the lock expired. The current saved report stays intact and the attempt creates no `StatusNotification`. The engineer can see the latest saved version and retain unsaved input while the form remains open. To reapply it, they must start a fresh edit and acquire an active lock on a report that is still open.

#### B24 — Warn the engineer before the edit lock expires (P1)

- **Given** a `MaintenanceEngineer` still holds the active `ReportEditLock`.
- **When** one minute remains in the current inactivity period.
- **Then** SnagList warns that the lock will expire and offers **Continue editing**. If the engineer chooses it or changes a field before expiry, the warning clears, the current editor retains the lock for another five minutes of inactivity, and their draft input remains available.

#### B26 — Reject a separately submitted duplicate (P1)

- **Given** a `MaintenanceEngineer` identifies two independently submitted reports as describing the same snag and holds the active `ReportEditLock` for the later, open report.
- **When** they choose duplicate as the rejection reason, enter the `ReportNumber` of the earlier report and save without providing free text.
- **Then** SnagList marks the later report `Rejected`, supplies the standard closure explanation in B27 and records a maintenance-only reference. Both reports keep their own numbers and submitted details, including photos. The earlier report's status and contents remain unchanged.

### Staff can follow what happens to their reports

#### B16 — View the current status of one's own report (P1)

- **Given** a signed-in `StaffMember` has submitted reports that have since reached different statuses, including a closed report.
- **When** they view their reports and open one.
- **Then** they can identify it by `ReportNumber`, see its current `ReportStatus` and read any `ReportNote`. A closed report shows the final status and the engineer's explanation of what was done for `Resolved` or why it was rejected for `Rejected`.

#### B17 — Enforce the report access boundary (P1)

- **Given** a `StaffMember` has another staff member's `ReportNumber`.
- **When** they view their own report list or attempt to open the other `Report` directly.
- **Then** the list contains only their own reports and the direct attempt reveals none of the other report's content. A signed-in `MaintenanceEngineer` can open reports from any `Site`.

#### B34 — Publish a note to the reporter on successful save (P1)

- **Given** a `MaintenanceEngineer` holds the active `ReportEditLock` for an open `Report` and has entered a non-blank `ReportNote`. The submitting `StaffMember` can still see only previously saved notes.
- **When** the engineer successfully saves the note, either on its own or with other changes.
- **Then** the note becomes visible on the report to the submitting staff member. Saving a note on its own preserves the current `ReportStatus` and creates no `StatusNotification`. A refused save or cancellation leaves the new note unpublished, as in B15 and B21.

#### B19 — Notify the reporter in SnagList (P1)

- **Given** a `MaintenanceEngineer` successfully changes a `ReportStatus` after submission, whether or not the reporting `StaffMember` is signed in at the time.
- **When** the submitting staff member checks their in-app notifications.
- **Then** they can see one `StatusNotification` for each status change, labelled with the affected `ReportNumber` and the resulting `ReportStatus`, and can open their report from it.

#### B27 — Explain a duplicate closure to its reporter (P1)

- **Given** a `MaintenanceEngineer` has rejected a `Report` as a duplicate of another staff member's report.
- **When** the submitting staff member checks their in-app notifications and opens their own report.
- **Then** they see one `StatusNotification` for their report and its final `Rejected` status. The report shows the standard explanation, **Maintenance identified an earlier report covering the same snag.** The reference, other reporter's identity and details or evidence from the earlier report stay outside the staff view and notification.

## Quality attributes

| ID | Outcome served | Measure |
| --- | --- | --- |
| Q1 | Quick reporting | In a signed-in phone session, time from opening the report form to seeing the successful confirmation. Run once with a description and no photo and once with one new photo taken and attached during the timed run as in B30. Include an explicit `Urgency` choice in each run, using `Unsure` in one. Each run takes under 60 seconds. Record the device and connection used. |
| Q2 | Prompt queue visibility | In the acceptance environment, submit from each of two sites and time from successful submission to visibility in an already open, unfiltered maintenance queue without a manual refresh. Each run takes at most 30 seconds. |
| Q3 | Access boundaries for all outcomes | Test with two staff-only identities, a maintenance identity, a signed-in account with neither role, and a signed-out session. Verify B28 at the desktop maintenance application and by requesting its protected functions directly. Verify B29 and confirm that a signed-out session also cannot use protected functions. A staff-only account can submit and read only its own reports, including photos, notes and the closure explanation. Maintenance can read reports across all sites, see duplicate references and save eligible report updates with an active edit lock. Status notifications are visible only to the submitting staff member. |
| Q4 | Accessible reporting and follow-up | Complete a report, check its status and perform a maintenance status update using only a keyboard. Form fields have identifiable accessible names. Errors, confirmations, status changes and edit-lock warnings are available to a screen reader. The engineer can pick **Continue editing** from the keyboard. |
| Q5 | Reliable confirmation and follow-up | Interrupt the confirmation and retry once with the same details. One report with one issue number remains. Submit a refused status change with a new note entered as another edit. All saved report data matches its prior state, the note stays unpublished, the engineer sees the blocker, and the reporter gets zero notifications. Exercise both recovery paths, correcting the blocker or choosing a permitted transition, with applicable input preserved. Each successful transition creates one in-app notification. |
| Q6 | Exclusive maintenance editing | Request editing the same open report from two signed-in maintenance sessions. Run once with different engineers (B20) and once with the same engineer in both sessions (B33). In each run, exactly one session can save and the other can read the last saved version. Verify release on successful save or cancellation, the five-minute timer reset after a field change, the warning one minute before expiry, and renewal with input retained after **Continue editing**. For B23, attempt an otherwise valid save after expiry in separate runs where the second engineer has not opened the report, has viewed it only, has opened it for editing without saving, or has saved a change. In every run verify the expiry message, refusal, intact saved report and zero new notifications from the expired session. |
| Q7 | Quick reporting | Force one attachment to fail on a report that already has valid details and other attached photos. The failure is shown and all other input survives, so it can be submitted. When the failed photo was the only evidence, verify submission is blocked until a photo succeeds or a non-blank description is supplied. Verify missing location information still prevents submission even after a successful photo retry. |
| Q8 | Duplicate closure and follow-up | Submit two reports with different staff identities and evidence. Reject the later report using the duplicate reason and a valid earlier `ReportNumber`, without providing free text. Verify both numbers, submitted details and photos are retained, the earlier report is unchanged, and only the later report's reporter receives a notification. Check the reference appears only to maintenance, while the reporter sees the standard explanation from B27 and cannot read the earlier report. |
| Q9 | Reliable confirmation after an edited retry | Interrupt confirmation in two runs, one where the original attempt created a report (B31) and one where it did not (B32). Edit the still-open form and try to submit while the outcome is unknown. Verify no new report is accepted during that interval. In B31, verify the original receipt and number are shown, changed fields and added photos remain available for review, and text can be copied. Check that the recovered form has no enabled submit action and a keyboard submission attempt has no effect. Verify the queue contains one report with the original details and photos. Check that attempting to leave warns of the loss of edits and that choosing to stay retains them. Verify in separate runs that **Discard edits** and confirming departure each discard the edits. In B32, verify the edited input is available, a valid edited submission produces one report with those details, and its confirmation shows its number. |

## Uncertainties

| Area | Decision or deferral |
| --- | --- |
| Scope and user boundaries — who can access reports and functions | **Product Owner decision.** Staff see their own reports. Maintenance engineers can see reports across all sites. **Review clarification.** Staff-only accounts are denied the desktop maintenance app and its protected functions, including direct requests. Accounts with neither permitted role are denied both applications' protected functions. The direct-access acceptance check includes photos and notes. |
| Domain entities and terms — allowed statuses | **Product Owner decision.** Reports start `Submitted`, then are triaged before progressing or being resolved. Any open report can be rejected. Resolving or rejecting requires a reason and ends the workflow. Reopening is outside the first slice. |
| Domain entities and terms — unsure urgency | **Product Owner decision.** Offer `Low`, `Normal`, `High` and `Unsure`, with an explanation and example for each. All choices start unselected. Staff must deliberately choose one before submission, and an engineer must assess `Unsure` before completing triage. **Analyst call.** Leave later reclassification after triage for a future slice. |
| Edge cases — missing room and photo evidence | **Product Owner decision.** Require a `Site`, allow a listed room or free-text area, and let staff use one of their three photos to show the location. Staff can take and attach a new photo during reporting while keeping their entries. **Analyst call.** A description or at least one photo is enough. Define site and room administration outside the first slice. |
| Edge cases — failed photo attachment | **Product Owner decision.** Tell staff which photo failed and keep the other details and successful attachments. Staff can retry or proceed with what they have. Submission still requires location, an explicit urgency choice, and either a non-blank snag description or a successfully attached photo. |
| Edge cases — failed or retried submissions | **Reviewed decision.** Keep the details, including the chosen urgency, available to retry while the form remains open. A repeat of the same submission after an interrupted confirmation returns the same report. Independently submitted reports each receive their own number. **Product Owner decision.** Resolve the original outcome before an edited submission proceeds. If it succeeded, recover the original receipt. If it failed, allow submission of the edited draft. |
| Edge cases — independently submitted duplicates | **Product Owner decision.** Maintenance can close the later report as a duplicate of an existing report. The duplicate reason supplies the standard explanation, and a valid earlier report reference suffices without additional free text. Preserve both reports and their evidence, notify the later reporter, and respect existing access restrictions. Automatic detection, merging reports and reopening closed reports are outside the first slice. **Analyst call.** Use `Rejected` with a duplicate reason and a maintenance-only reference to a different, earlier report. The earlier report may be open or closed. B27 gives the reporter-facing wording. |
| Edge cases — refused status changes | **Product Owner decision.** The saved report stays unchanged. Show the blocker and preserve the engineer's input so they can correct the request and retry or use a permitted transition with the information that still applies. |
| Edge cases — concurrent maintenance edits | **Product Owner decision.** Lock a report while an engineer is editing it. Only one session can edit a report, including when the same engineer is signed in to both sessions. Active editing retains the lock. Warn before releasing it after five minutes of inactivity and let the engineer continue. **Review clarification.** Expiry prevents all saves from that session, even if no other engineer has opened or changed the report. **Analyst call.** Warn with one minute remaining. A field change or **Continue editing** resets the inactivity period. Authorised readers see the last saved report. A successful save or cancellation releases the lock. An expired editor can recover unsaved input while the form remains open and needs a fresh lock to reapply it. |
| Quality attributes — timing | **Reviewed decision.** Measure queue visibility with the queue already open and without a manual refresh. Include taking and attaching the photo in the timed photo-assisted run. **Analyst call.** The representative reporting cases in Q1 include explicit urgency selection. Evaluate circumstances such as very slow connections and larger photo sets separately. The repeatable acceptance setup belongs with the Architect. |
| Quality attributes — accessibility and retention | **Analyst call.** Include the keyboard and screen-reader checks in Q4. Reports and notifications are available on return visits. An organisation-wide retention policy and automatic expiry are outside the first slice. |
| Integrations and external systems — identity | **Vision constraint.** Use the identity provider designated for the environment. **Analyst call.** People establish access using existing identity-provider accounts. An unsuccessful sign-in leaves reports and maintenance actions inaccessible. Environment configuration belongs with the Architect. |
| Integrations — phone camera | **Product Owner decision.** Staff can take and attach a new photo during reporting as in B30. The camera integration belongs with the Architect. |
| Integrations and completion — status notifications | **Product Owner decision.** Use in-app notifications in the first slice. Email and other channels are outside it. **Analyst call.** Retain one visible notification per successful status transition when staff are away. The initial submission has its own receipt. |
| Completion — closure and notes | **Product Owner decision.** The submitting staff member can see the final status and an explanation of what was done for `Resolved` or why the report was rejected for `Rejected`. A new note becomes visible only after a successful save. Cancellation and refused saves leave it unpublished. **Analyst call.** Publishing a note alone leaves status unchanged. Editing or deleting published notes and adding notes after closure are outside the first slice. |

## Terms

- `Site` groups locations at a work site.
- `ReportNumber` identifies a report in its receipt and later views.
- `ReportPhoto` is a photo successfully attached to a report.
- `ReportStatus` names the stages from `Submitted` to a terminal status. `InProgress` is shown to users as **In progress**.
- `Urgency` expresses the urgency selected by staff or assessed by maintenance.
- `ReportNote` is a maintenance note visible to the reporter after a successful save.
- `ReportEditLock` reserves an open report for one maintenance editing session while authorised readers can still see the saved report.
- `StatusNotification` tells the reporter about a status change in SnagList.

## Retired behaviours

- **B18 — Publish a note the reporter can see.** The previous scenario tied visibility to adding the note. B34 replaces it with publication on successful save, with cancellation and refusals covered by B21 and B15.
