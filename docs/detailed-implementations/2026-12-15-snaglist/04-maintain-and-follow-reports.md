# 04 — Maintain reports and follow their progress (Tasks 11–14)

[← Overview](00-overview.md) · [Ontology](../../ontology.md)

Delivers B13, B14, B15, B16, B19, B20, B21, B22, B23, B24, B26, B27, B33, B34. Depends on increments 02 and 03. Engineers can update and close reports and staff can follow saved changes. The release candidate can be deployed to synthetic AWS test, rolled back and promoted through the approved live workflow.

### Task 11: Grant one server-timed editor lease

**Files:**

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

**Interfaces:**

Saved maintenance detail from task 5 and maintenance role policy from task 2. Task 12 validates the same server-issued credential on save.

**Maintenance/EditContracts.cs (C#)**

```csharp
namespace SnagList.Api.Maintenance;

/// <summary>Credential and server timing for the current editor.</summary>
/// <param name="Credential">Opaque token unique to the session.</param>
/// <param name="ExpiresAt">Authoritative edit expiry in UTC.</param>
/// <param name="ServerNow">Database UTC time for this response.</param>
public sealed record ReportEditLock(string Credential, DateTimeOffset ExpiresAt, DateTimeOffset ServerNow);
```

**Maintenance/EditStore.cs (C#)**

```csharp
namespace SnagList.Api.Maintenance;

/// <summary>Coordinates exclusive report editing in PostgreSQL.</summary>
public sealed partial class EditStore
{
    /// <summary>Claims a new session for an eligible open report.</summary>
    /// <param name="number">Report number the engineer is opening.</param>
    /// <param name="engineer">Verified maintenance identity.</param>
    /// <param name="cancellationToken">Request cancellation signal.</param>
    /// <returns>A lease response or a conflict for an unavailable report.</returns>
    public partial Task<IResult> AcquireAsync(string number, UserIdentity engineer,
        CancellationToken cancellationToken);
}
```

- [ ] **Step 1: Write the failing test**

Save the complete test as `tests/e2e/11-lease.spec.ts`.

```typescript
import { expect, test } from '@playwright/test'
import { createReport, expireLease, signIn } from './fixtures'

for (const secondActor of ['engineer-a', 'engineer-b'] as const) {
  test('one lease when a second session uses ' + secondActor, async ({ browser }) => {
    const { number } = await createReport(browser, 'staff-a', 'North', 'Hall', 'Lease fixture')
    const contexts = await Promise.all([browser.newContext(), browser.newContext()])
    try {
      const pages = await Promise.all(contexts.map(context => context.newPage()))
      await Promise.all([signIn(pages[0], 'engineer-a', 'maintenance'), signIn(pages[1], secondActor, 'maintenance')])
      const path = '/maintenance/reports/' + number
      await Promise.all(pages.map(page => page.goto(path)))
      const results = await Promise.all(pages.map(async page => {
        const response = page.waitForResponse(item => item.url().endsWith('/edit-lock') && item.request().method() === 'POST')
        await page.getByRole('button', { name: 'Edit report' }).click()
        return (await response).status()
      }))
      expect([...results].sort()).toEqual([201, 409])
      const winner = pages[results.indexOf(201)]
      const other = pages[results.indexOf(409)]
      await expect(other.getByText('Lease fixture', { exact: true })).toBeVisible()
      await expect(other.getByRole('alert')).toContainText('already being edited')

      await winner.clock.install()
      await winner.clock.fastForward(4 * 60 * 1000)
      const renewal = winner.getByRole('button', { name: 'Continue editing' })
      await expect(renewal).toBeVisible()
      await winner.getByLabel('Note').fill('Retain this note')
      await expect(renewal).toBeHidden()
      await winner.clock.fastForward(4 * 60 * 1000)
      await renewal.focus()
      await renewal.press('Enter')
      await expect(renewal).toBeHidden()
      await expect(winner.getByLabel('Note')).toHaveValue('Retain this note')
      await winner.getByRole('button', { name: 'Cancel edit' }).click()
      await other.getByRole('button', { name: 'Edit report' }).click()
      await expect(other.getByLabel('Note')).toHaveValue('')
      await expireLease(number)
      await other.context().setOffline(true)
      await other.context().setOffline(false)
      await expect(other.getByRole('alert')).toContainText('editing lock expired')
    } finally {
      await Promise.all(contexts.map(context => context.close()))
    }
  })
}
```

- [ ] **Step 2: Run the failing test**

```sh
npm run e2e -- 11-lease.spec.ts
```

Before implementation the test fails for the following reason. The lock endpoint does not select one editor or does not expire the lease.

- [ ] **Step 3: Implement grant one server-timed editor lease**

Persist one row per report with opaque per-editor credential, verified engineer identity and database deadline. Claim under a report row lock, deny a second active editor with 409 and a readable message and disallow acquire on closed reports. Use server time for expiry. POST acquisition, POST renewal and DELETE cancel each require maintenance role and matching unexpired lease for renewal and cancel. Store the credential only in the editor instance, never in URLs or logs. Respond with last server-confirmed expiry and server time. A field change and keyboard-usable Continue editing renew to five minutes from acknowledgement, with warning at one minute. Use accessible announcements, preserve input and reconcile expiry on reconnect. Read and queue calls never renew. Expiry frees the next claim without a background job. Keep the save action gated until task 12 integrates it.

Map POST /api/maintenance/reports/{number}/edit-lock to 201, POST on /edit-lock/renew to 200, GET on /edit-lock to a read-only session check and DELETE on /edit-lock to 204. Use X-Edit-Lease for credential-bearing actions. Map expired and conflict to 409 and absent/foreign report to 404 as appropriate. The read-only check never renews. Determine validity in PostgreSQL using clock_timestamp() after acquiring required row locks. Persist an expired credential until superseded, or classify any mismatched formerly issued credential as expired for stale-save recovery. Client uses a monotonic countdown anchored to serverNow. Discard out-of-order renewal responses and show only the last acknowledged expiry if disconnected. Keep focus on the edited field and provide the warning and expiry text in a live region. Add expireLease from the shared fixture fragment, gated on the disposable CI Compose stack. Use no clock mutation endpoint in application code.

- [ ] **Step 4: Verify the task**

Run the commands in Step 2 again and run the completed e2e files that exercise the changed routes and UI. The targeted test and the earlier regression checks pass. Check the source behaviour and quality measures listed for this task.

- [ ] **Step 5: Commit and push**

Review the intended staged paths, diff, and ontology checks before committing. Work from the clean increment checkout.

```sh
git add -A
git commit -m "feat(edit-lease): grant one server-timed editor lease"
git push
```

### Task 12: Save status and notes atomically and notify reporters

**Files:**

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

**Interfaces:**

Lease row and credential from task 11 and staff detail from task 4. Task 13 adds a closure reason to this save transaction.

**Maintenance/EditContracts.cs (C#)**

```csharp
namespace SnagList.Api.Maintenance;

/// <summary>Requested changes submitted under the active edit lease.</summary>
/// <param name="Status">Requested status, or the current status when omitted.</param>
/// <param name="Urgency">Assessed urgency when supplied.</param>
/// <param name="ClosureReason">Reporter-visible explanation for a standard closure.</param>
/// <param name="Note">New note to publish when the save commits.</param>
public sealed record SaveChanges(ReportStatus? Status, Urgency? Urgency, string? ClosureReason, string? Note);

/// <summary>Staff-facing notification about one committed status change.</summary>
/// <param name="ReportNumber">Report number owned by the notification recipient.</param>
/// <param name="Status">Resulting report status.</param>
public sealed record StatusNotification(string ReportNumber, ReportStatus Status);
```

**Maintenance/EditStore.cs (C#)**

```csharp
namespace SnagList.Api.Maintenance;

/// <summary>Coordinates exclusive report editing in PostgreSQL.</summary>
public sealed partial class EditStore
{
    /// <summary>Atomically applies a permitted mutation under the unexpired lease.</summary>
    /// <param name="engineer">Verified maintenance identity.</param>
    /// <param name="number">Report number being edited.</param>
    /// <param name="credential">Opaque credential carried by the open editor.</param>
    /// <param name="changes">Pending status, urgency, closure explanation and note.</param>
    /// <param name="cancellationToken">Request cancellation signal.</param>
    /// <returns>The save result or a blocker with no persisted changes.</returns>
    public partial Task<IResult> SaveAsync(UserIdentity engineer, string number, string credential,
        SaveChanges changes, CancellationToken cancellationToken);
}
```

- [ ] **Step 1: Write the failing test**

Save the complete test as `tests/e2e/12-maintenance-save.spec.ts`.

```typescript
import { expect, test } from '@playwright/test'
import { createReport, expireLease, signIn } from './fixtures'

test('refusal preserves the snapshot and publication happens only on successful save', async ({ browser, page, request }) => {
  const staff = await signIn(page, 'staff-a', 'mobile')
  const { number } = await createReport(browser, 'staff-a', 'North', 'Hall', 'Needs assessment', 'Unsure')
  const engineer = await browser.newContext()
  try {
    const editor = await engineer.newPage()
    await signIn(editor, 'engineer-a', 'maintenance')
    await editor.goto('/maintenance/reports/' + number)
    const headers = { Authorization: 'Bearer ' + staff }
    const read = async () => (await request.get('/api/staff/reports/' + number, { headers })).json()
    const notifications = async () => (await (await request.get('/api/staff/notifications', { headers })).json())
      .filter((entry: { reportNumber: string }) => entry.reportNumber === number)
    const before = await read()
    await editor.getByRole('button', { name: 'Edit report' }).click()
    await editor.getByLabel('Status').selectOption('Triaged')
    await editor.getByLabel('Note').fill('Engineer assessed urgency')
    await editor.getByRole('button', { name: 'Save changes' }).click()
    await expect(editor.getByRole('alert')).toContainText('Assess urgency')
    expect(await read()).toEqual(before)
    expect(await notifications()).toEqual([])
    await expect(editor.getByLabel('Note')).toHaveValue('Engineer assessed urgency')
    await editor.getByLabel('Urgency').selectOption('High')
    await editor.getByRole('button', { name: 'Save changes' }).click()
    await expect(editor.getByRole('status')).toContainText('Changes saved')
    expect(await read()).toMatchObject({ status: 'Triaged', urgency: 'High', notes: [{ text: 'Engineer assessed urgency' }] })
    expect(await notifications()).toMatchObject([{ reportNumber: number, status: 'Triaged' }])

    await editor.getByRole('button', { name: 'Edit report' }).click()
    await editor.getByLabel('Note').fill('Inspection booked')
    await editor.getByRole('button', { name: 'Save changes' }).click()
    await expect(editor.getByRole('status')).toContainText('Changes saved')
    expect(await read()).toMatchObject({ status: 'Triaged', notes: [{ text: 'Engineer assessed urgency' }, { text: 'Inspection booked' }] })
    expect(await notifications()).toHaveLength(1)
    await page.goto('/mobile/notifications')
    await page.getByRole('link', { name: new RegExp(number + '.*Triaged') }).click()
    await expect(page.getByText('Inspection booked')).toBeVisible()
  } finally {
    await engineer.close()
  }
})

for (const nextAction of ['none', 'read', 'edit', 'save'] as const) {
  test('expired save is refused after later activity: ' + nextAction, async ({ browser, request }) => {
    const { number } = await createReport(browser, 'staff-a', 'North', 'Hall', 'Expiry fixture')
    const one = await browser.newContext()
    const two = await browser.newContext()
    try {
      const first = await one.newPage()
      const second = await two.newPage()
      const firstToken = await signIn(first, 'engineer-a', 'maintenance')
      const secondToken = await signIn(second, 'engineer-b', 'maintenance')
      const path = '/api/maintenance/reports/' + number
      const h1 = { Authorization: 'Bearer ' + firstToken }
      const h2 = { Authorization: 'Bearer ' + secondToken }
      const lock = await (await request.post(path + '/edit-lock', { headers: h1 })).json()
      await expireLease(number)
      if (nextAction !== 'none') expect((await request.get(path, { headers: h2 })).ok()).toBeTruthy()
      if (nextAction === 'edit' || nextAction === 'save') {
        const next = await (await request.post(path + '/edit-lock', { headers: h2 })).json()
        if (nextAction === 'save')
          expect((await request.post(path + '/changes', {
            headers: { ...h2, 'X-Edit-Lease': next.credential },
            data: { status: 'Triaged', urgency: 'High', note: 'Later saved note' },
          })).ok()).toBeTruthy()
      }
      const read = async () => (await request.get(path, { headers: h2 })).json()
      const before = await read()
      const response = await request.post(path + '/changes', {
        headers: { ...h1, 'X-Edit-Lease': lock.credential },
        data: { note: 'Expired change' },
      })
      expect(response.status()).toBe(409)
      expect(await response.json()).toMatchObject({ code: 'editLockExpired' })
      expect(await read()).toEqual(before)
    } finally {
      await one.close()
      await two.close()
    }
  })
}
```

- [ ] **Step 2: Run the failing test**

```sh
npm run e2e -- 12-maintenance-save.spec.ts
```

Before implementation the test fails for the following reason. The editor cannot save atomically or incorrectly allows an expired writer.

- [ ] **Step 3: Implement save status and notes atomically and notify reporters**

Use one transaction and lock order (report, then lease) across claim and save. Confirm expiry against database time before any mutation, even if no replacement lease exists. Apply exactly the B14 transition table, explicitly assess Unsure for triage and require non-blank nonduplicate closure explanations. Urgency reclassification after triage and further edits on closed reports are disabled. Atomically write changes, optional non-blank note, exactly one recipient-bound notification on a change of status and successful lease release. On failure return field-level blocker with unchanged saved state and valid lease deadline. The client keeps intent, offers correction or permitted transition and can open the saved snapshot and acquire a fresh lock after expiry. Cancel never publishes. Add staff-only notification listing with stable report links and saved notes in staff detail. Use the keyboard and screen-reader check for names, live feedback, status and expiry. Tests use controlled deadlines via an isolated PostgreSQL fixture. Run a real five-minute expiry in deployed walkthrough.

Map POST /api/maintenance/reports/{number}/changes to the SaveAsync transaction using X-Edit-Lease, with 409 { code: "editLockExpired" } when stale, 422 for a refused mutation, and 200 for a saved snapshot/confirmation. Response contracts for staff and maintenance remain separate. Staff notifications serve GET /api/staff/notifications with arrays of { reportNumber, status }, ordered newest first by committed timestamp plus unique ID. Expose /mobile/notifications with a report link. Use a parameterized API integration test for every permitted and refused transition in B14, a refused closure with a whitespace reason and retained note, choosing a permitted transition after a refused one, and a fault before commit. Compare saved snapshots and notification counts in every case. Assert cancelled editors cannot publish, the release on save allows another editor and stale attempts cannot publish even after viewing, a later claim or save. Keep a terminal report visible to its owner, with saved notes and closure text. Compare queue and detail after the same committed change.

- [ ] **Step 4: Verify the task**

Run the commands in Step 2 again and run the completed e2e files that exercise the changed routes and UI. The targeted test and the earlier regression checks pass. Check the source behaviour and quality measures listed for this task.

- [ ] **Step 5: Commit and push**

Review the intended staged paths, diff, and ontology checks before committing. Work from the clean increment checkout.

```sh
git add -A
git commit -m "feat(maintenance-save): save status and notes atomically and notify reporters"
git push
```

### Task 13: Reject a later report as a duplicate

**Files:**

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

**Interfaces:**

Maintenance save transaction and separate DTOs from task 12, private photo reads from task 7. Task 14 exercises reporter redaction in a deployed environment.

**Maintenance/EditContracts.cs (C#)**

```csharp
namespace SnagList.Api.Maintenance;

/// <summary>Requested changes submitted under the active edit lease.</summary>
/// <param name="Status">Requested status, or the current status when omitted.</param>
/// <param name="Urgency">Assessed urgency when supplied.</param>
/// <param name="ClosureReason">Reporter-visible explanation for a standard closure.</param>
/// <param name="Note">New note to publish when the save commits.</param>
/// <param name="RejectionReason">Duplicate when referencing an earlier submitted report.</param>
/// <param name="EarlierReportNumber">Stable number of the different, earlier report.</param>
public sealed record SaveChanges(ReportStatus? Status, Urgency? Urgency, string? ClosureReason,
    string? Note, string? RejectionReason = null, string? EarlierReportNumber = null);
```

- [ ] **Step 1: Write the failing test**

Save the complete test as `tests/e2e/13-duplicate.spec.ts`.

```typescript
import { expect, test } from '@playwright/test'
import { fillReport, signIn, submitReport, syntheticPhoto } from './fixtures'

test('duplicate closure retains evidence and exposes the reference only to maintenance', async ({ browser, request }) => {
  const tabs = await Promise.all([browser.newContext(), browser.newContext(), browser.newContext()])
  try {
    const [earlier, later, engineer] = await Promise.all(tabs.map(tab => tab.newPage()))
    const tokens = await Promise.all([signIn(earlier, 'staff-a', 'mobile'), signIn(later, 'staff-b', 'mobile'), signIn(engineer, 'engineer-a', 'maintenance')])
    const headers = tokens.map(token => ({ Authorization: 'Bearer ' + token }))
    const submit = async (page: typeof earlier, name: string) => {
      await page.goto('/mobile/report/new')
      await fillReport(page, 'North', 'Hall', name, 'Normal')
      await page.getByLabel('Choose photo').setInputFiles(syntheticPhoto(name + '.jpg'))
      await expect(page.getByRole('img', { name: name + '.jpg' })).toBeVisible()
      return submitReport(page)
    }
    const first = await submit(earlier, 'First evidence')
    const second = await submit(later, 'Second evidence')
    const third = await submit(later, 'Later than the duplicate')
    const mPath = '/api/maintenance/reports/'
    const sPath = '/api/staff/reports/'
    const read = async (number: string) => (await request.get(mPath + number, { headers: headers[2] })).json()
    const before = await read(first)
    const secondBefore = await read(second)
    await engineer.goto('/maintenance/reports/' + second)
    await engineer.getByRole('button', { name: 'Edit report' }).click()
    await engineer.getByLabel('Status').selectOption('Rejected')
    await engineer.getByLabel('Rejection reason').selectOption('duplicate')
    for (const invalid of [second, third, 'SN-999999999999']) {
      await engineer.getByLabel('Earlier report number').fill(invalid)
      await engineer.getByRole('button', { name: 'Save changes' }).click()
      await expect(engineer.getByRole('alert')).toContainText('Choose a different earlier report')
      expect(await read(second)).toEqual(secondBefore)
    }
    await engineer.getByLabel('Earlier report number').fill(first)
    await engineer.getByRole('button', { name: 'Save changes' }).click()
    await expect(engineer.getByRole('status')).toContainText('Changes saved')
    expect(await read(first)).toEqual(before)
    const maintenance = await read(second)
    expect(maintenance).toMatchObject({ status: 'Rejected', earlierReportNumber: first, photos: secondBefore.photos })
    const staff = await (await request.get(sPath + second, { headers: headers[1] })).json()
    expect(staff).toMatchObject({ status: 'Rejected', closureReason: 'Maintenance identified an earlier report covering the same snag.' })
    expect(staff).not.toHaveProperty('earlierReportNumber')
    expect((await request.get(sPath + first, { headers: headers[1] })).status()).toBe(404)
    expect((await request.get(sPath + first + '/photos/' + before.photos[0].id, { headers: headers[1] })).status()).toBe(404)
    const notifications = async (index: number) => (await (await request.get('/api/staff/notifications', { headers: headers[index] })).json())
      .filter((entry: { reportNumber: string }) => entry.reportNumber === second)
    expect(await notifications(0)).toEqual([])
    expect(await notifications(1)).toEqual([{ reportNumber: second, status: 'Rejected' }])
  } finally {
    await Promise.all(tabs.map(tab => tab.close()))
  }
})
```

- [ ] **Step 2: Run the failing test**

```sh
npm run e2e -- 13-duplicate.spec.ts
```

Before implementation the test fails for the following reason. Duplicate closure is rejected as lacking free text or exposes the earlier reference.

- [ ] **Step 3: Implement reject a later report as a duplicate**

Add the duplicate reason and earlier report number to the existing save contract. Resolve to a different earlier committed report by the same total order as the queue (ascending submittedAt then report_sequence for earlier membership), accepting open or closed earlier reports. Refuse self, missing and later references within the existing all-or-nothing transaction. Store the reference as a foreign key on the later report. On save mark it Rejected and use the exact B27 wording with no user-supplied text required. Preserve submitted fields and both evidence sets. Only the maintenance detail DTO has the earlier report number/link. Staff detail and notification carry their own report information. Direct reads of the earlier evidence retain existing access policy.

Keep the earlier reference out of every staff projection even if the user guesses the right report number. The support of a maintenance-only reference includes its API detail shape and keyboard-operable link. Accept duplicate rejection from any open status in B14. Repair invalid reference fields in the open editor, with note and lease retained per B15. Add one test with an already-closed earlier report, one same-timestamp fixture to exercise earlier ordering, and verify authorized maintenance can read both saved photo objects while the later reporter cannot retrieve earlier evidence. The event payload carries the later report number and status.

- [ ] **Step 4: Verify the task**

Run the commands in Step 2 again and run the completed e2e files that exercise the changed routes and UI. The targeted test and the earlier regression checks pass. Check the source behaviour and quality measures listed for this task.

- [ ] **Step 5: Commit and push**

Review the intended staged paths, diff, and ontology checks before committing. Work from the clean increment checkout.

```sh
git add -A
git commit -m "feat(duplicate-closure): reject a later report as a duplicate"
git push
```

### Task 14: Verify the deployed candidate and define live promotion

**Files:**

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

**Interfaces:**

Uses the digest and shared AWS deployment from task 6, cleanup from task 10 and application paths from tasks 4–13.

**infra/modules/workload/outputs.tf (HCL)**

```hcl
# Extend deployment_contract from task 6 with the resource-backed settings below.
backup_retention_days        = aws_db_instance.reports.backup_retention_period
photo_version_retention_days = local.photo_version_retention_days
cleanup_scheduled           = local.cleanup_scheduled
```

- [ ] **Step 1: Write the failing test**

Save the complete test as `infra/modules/workload/tests/live.tftest.hcl`.

```hcl
mock_provider "aws" {}

run "live_requires_recovery_and_resilient_capacity" {
  command = plan

  variables {
    environment = "live"
    aws_account_id = "222222222222"
    dns_name = "snaglist.example.org"
    issuer = "https://login.microsoftonline.com/12345678-1234-1234-1234-123456789012/v2.0"
    availability_zones = ["eu-west-2a", "eu-west-2b"]
    availability_mode = "live"
  }

  assert {
    condition = output.deployment_contract.desired_count >= 2 && output.deployment_contract.database_multi_az && output.deployment_contract.availability_zone_count >= 2
    error_message = "Live capacity and the database must span two Availability Zones."
  }

  assert {
    condition = output.deployment_contract.backup_retention_days >= 14 && output.deployment_contract.photo_version_retention_days >= 14 && output.deployment_contract.cleanup_scheduled
    error_message = "Live recovery and cleanup must meet the accepted retention floor."
  }
}
```

- [ ] **Step 2: Run the failing test**

```sh
terraform -chdir=infra/modules/workload test
npm run e2e
```

Before implementation the test fails for the following reason. The live backup, capacity or schedule assertions fail.

- [ ] **Step 3: Implement verify the deployed candidate and define live promotion**

Keep roots and data in separate AWS accounts and constrain GitHub OIDC to approved environments. Configure live two or more tasks across AZs with autoscaling, encrypted Multi-AZ database and 14-day point-in-time recovery, recoverable private object versions for at least 14 days, resilient egress, cleanup schedule and service and database alarms. Use compatible migrations and promote the tested ECR digest without rebuilding. Rollback uses the previous verified compatible digest. In approved AWS London test, record account, network, estimate and expiry, deploy synthetic data, check real Keycloak, TLS and private uploads, run the relevant Q1–Q9 cases and regressions, exercise rollback and rehearse paired database/object recovery in isolation. Save evidence for the user phase, separately note any physical device check deferred there, and tear down owned training resources after the exercise. Live promotion awaits the reviewed user phase and release approval. Current capacity beyond the accepted floor comes from measured workload.

Extend Terraform live assertions to cover backup and object recovery windows, AWS account/role boundaries and alarms. Use a test that proves environment choice, expected account and release digest are checked before migration. The verification script records immutable digest, hostname, account, migration and health results, times the queue after a real deployed submit, and accepts synthetic Keycloak identity fixture inputs through the approved secrets mechanism. Record laptop-to-phone issuer ownership, Q1 physical device timings, Q2 history/missed poll latency, Q3 direct role/owner and invalid token checks, Q4 keyboard/screen reader, Q5–Q9 results and the real lease expiry. Capture paired recovery evidence by restoring the same timestamp-aligned database and eligible object versions into separate isolated destinations and opening the report against the recovered objects. Rehearse rolling back the service to its previous verified digest with compatible schema, then restore the candidate if needed. Stop at the build checkpoint before the user phase.

- [ ] **Step 4: Verify the task**

Run the commands in Step 2 again and run the completed e2e files that exercise the changed routes and UI. The targeted test and the earlier regression checks pass. Record the synthetic deployed exercise, rollback and recovery results for the user phase. Check the source behaviour and quality measures listed for this task.

- [ ] **Step 5: Commit and push**

Review the intended staged paths, diff, and ontology checks before committing. Work from the clean increment checkout.

```sh
git add -A
git commit -m "ci(release-path): verify the deployed candidate and define live promotion"
git push
```

## Increment checkpoint

Verify all tasks in this file are committed and pushed and CI is green. Post the build handoff with this increment's behaviour IDs, the test evidence and the user phase as the next checkpoint. Stop for review.
