# 03 — Capture evidence and recover submissions (Tasks 7–10)

[← Overview](00-overview.md) · [Ontology](../../ontology.md)

Delivers B3, B5, B8, B9, B25, B30, B31, B32. Depends on increment 02. Staff can capture or attach evidence, recover from both interruption outcomes and submit a valid edited draft after a confirmed failure. The same image can run on Compose or in AWS test.

### Task 7: Stage private evidence and capture photos in the form

**Files:**

- Create: `src/SnagList.Api/Reporting/PhotoRoutes.cs`
- Create: `src/SnagList.Api/Reporting/PhotoStore.cs`
- Modify: `src/SnagList.Api/Reporting/ReportingRoutes.cs`
- Modify: `src/SnagList.Api/Reporting/ReportStore.cs`
- Modify: `src/SnagList.Api/Reporting/Contracts.cs`
- Create: `src/SnagList.Api/Database/003_photos.sql`
- Modify: `src/SnagList.Api/Program.cs`
- Modify: `web/mobile/src/ReportForm.tsx`
- Modify: `web/mobile/src/OwnReports.tsx`
- Create: `web/mobile/src/PhotoCapture.tsx`
- Modify: `web/maintenance/src/ReportDetail.tsx`
- Modify: `web/shared/api.ts`
- Modify: `tests/e2e/fixtures.ts`
- Modify: `tests/e2e/playwright.config.ts`
- Modify: `src/SnagList.Api/SnagList.Api.csproj`
- Test: `tests/e2e/07-photos.spec.ts`

**Interfaces:**

Draft ownership and report contracts from task 4, maintenance detail from task 5 and private storage from task 3. Later retries and cleanup consume the staging reference contract.

**Reporting/Contracts.cs (C#)**

```csharp
namespace SnagList.Api.Reporting;

/// <summary>Immutable input supplied by one submission attempt.</summary>
/// <param name="AttemptId">Client-generated opaque identifier, stable on retry.</param>
/// <param name="Location">Location observed by the staff member.</param>
/// <param name="Description">Optional description of the snag.</param>
/// <param name="Urgency">An explicitly selected urgency.</param>
/// <param name="PhotoIds">Successfully staged photo identifiers for this draft.</param>
public sealed record SubmitReport(Guid AttemptId, Location Location, string? Description,
    Urgency? Urgency, IReadOnlyList<Guid>? PhotoIds = null);

/// <summary>Identifies an available photo in the owning or maintenance view.</summary>
/// <param name="Id">Opaque photo identifier scoped to its parent.</param>
public sealed record ReportPhoto(Guid Id);
```

**web/mobile/src/PhotoCapture.tsx (TypeScript)**

```typescript
/** Props for the form's in-place camera. */
export interface PhotoCaptureProps {
  /** Stages the captured image through the regular attachment flow. */
  onCapture(file: File): void
  /** Closes the camera and keeps the draft open. */
  onCancel(): void
}

/**
 * Displays an in-form camera preview and capture controls.
 * @param props Capture and cancellation callbacks.
 * @returns The camera view with setup or permission feedback.
 */
export declare function PhotoCapture(props: PhotoCaptureProps): React.JSX.Element
```

- [ ] **Step 1: Write the failing test**

Save the complete test as `tests/e2e/07-photos.spec.ts`.

```typescript
import { expect, test } from '@playwright/test'
import { fillReport, signIn, submitReport, syntheticPhoto } from './fixtures'

test('camera capture leaves inputs intact and only staged photos count', async ({ page, request }) => {
  const token = await signIn(page, 'staff-a', 'mobile')
  await page.goto('/mobile/report/new')
  await fillReport(page, 'North', 'Hall', 'Inspect the wall', 'Unsure')
  await page.getByRole('button', { name: 'Take photo' }).click()
  await page.getByRole('button', { name: 'Capture photo' }).click()
  await expect(page.getByRole('img', { name: 'Captured photo' })).toBeVisible()
  await expect(page.getByLabel('Description', { exact: true })).toHaveValue('Inspect the wall')
  await page.getByLabel('Choose photo').setInputFiles([syntheticPhoto('one.jpg'), syntheticPhoto('two.jpg')])
  await expect(page.getByRole('list', { name: 'Attached photos' }).getByRole('listitem')).toHaveCount(3)
  await page.getByLabel('Choose photo').setInputFiles(syntheticPhoto('fourth.jpg'))
  await expect(page.getByRole('alert')).toContainText('three photos')
  const number = await submitReport(page)
  const headers = { Authorization: 'Bearer ' + token }
  const report = await (await request.get('/api/staff/reports/' + number, { headers })).json()
  expect(report.photos).toHaveLength(3)
  const photoPath = '/api/staff/reports/' + number + '/photos/' + report.photos[0].id
  expect((await request.get(photoPath)).status()).toBe(401)
  expect((await request.get(photoPath, { headers })).headers()['cache-control']).toContain('no-store')
})

test('failed only-evidence attachment leaves location and does not pass validation', async ({ page }) => {
  await signIn(page, 'staff-a', 'mobile')
  await page.goto('/mobile/report/new')
  await page.getByLabel('Site').selectOption({ label: 'South' })
  await page.getByLabel('Describe the area').fill('Loading bay')
  await page.getByRole('radio', { name: 'Unsure' }).check()
  await page.getByLabel('Choose photo').setInputFiles({ name: 'broken.jpg', mimeType: 'image/jpeg', buffer: Buffer.from('invalid') })
  await expect(page.getByRole('alert')).toContainText('broken.jpg')
  await page.getByRole('button', { name: 'Submit report' }).click()
  await expect(page.getByRole('alert').getByText('Add a description or attach a photo')).toBeVisible()
  await expect(page.getByLabel('Describe the area')).toHaveValue('Loading bay')
  await page.getByLabel('Choose photo').setInputFiles(syntheticPhoto('bay.jpg'))
  await expect(page.getByRole('img', { name: 'bay.jpg' })).toBeVisible()
  await page.getByLabel('Describe the area').fill('')
  await page.getByRole('button', { name: 'Submit report' }).click()
  await expect(page.getByRole('alert').getByText('Choose a room or describe the area')).toBeVisible()
  await page.getByLabel('Describe the area').fill('Loading bay')
  expect(await submitReport(page)).toBeTruthy()
})
```

- [ ] **Step 2: Run the failing test**

```sh
npm run e2e -- 07-photos.spec.ts
```

Before implementation the test fails for the following reason. The in-form camera or photo staging route is missing.

- [ ] **Step 3: Implement stage private evidence and capture photos in the form**

Add photos to the original manifest, implement draft photo routes, separate saved photo routes and authorise through the parent on each request. Reject non-images, files over 10 MiB or over 24 megapixels after reading headers. Cap streaming uploads and decoded pixels, strip metadata by re-encoding to JPEG with an audited decoder, reserve opaque keys before upload and record success/version only after the private store confirms bytes. Lock the draft while reserving or releasing slots so staged and in-flight reservations never exceed three. No object is linked unless it is a successfully staged reference for the same draft. Only one of description or staged photo is required. Set private, no-store on protected detail/photo responses. Use the same attachment path for device picker, in-form getUserMedia (video only, ideal environment camera), native file input with capture where supported, and retry. Release tracks on capture, cancellation, exit and startup failure. Show each failed filename without clearing other attachments or text. Retain raw selected files and revoke object URLs when replaced or removed. Verify real iOS Safari and Android Chrome with the Q1 printed target and timing profile. CI uses a generated browser camera feed and synthetic images.

POST /api/staff/drafts/{draftId}/photos accepts multipart photo, returns 201 with id, and reports invalid data or limit as a field error. GET or DELETE that photo authorises the open draft. GET /api/{staff|maintenance}/reports/{number}/photos/{photoId} authorises the saved parent. Display named Attached photos list, use image accessible names Captured photo or selected filename and permit removing a photo. Add syntheticPhoto from the shared fixture fragment. Configure Playwright Chromium with --use-fake-device-for-media-stream and --use-fake-ui-for-media-stream for the camera case. Add deterministic fixture cases for two competing uploads for the final slot, declined permission with the file picker usable, failed photo among successful peers, and only-evidence recovery by description. Q1 uses both iOS Safari and Android Chrome on the same synthetic scene and recorded Wi-Fi profile, once description-only and once new captured evidence per phone. Record permission prompt, device/browser, elapsed time and urgency chosen, with Unsure in one run for each device.

- [ ] **Step 4: Verify the task**

Run the commands in Step 2 again and run the completed e2e files that exercise the changed routes and UI. The targeted test and the earlier regression checks pass. Check the source behaviour and quality measures listed for this task.

- [ ] **Step 5: Commit and push**

Review the intended staged paths, diff, and ontology checks before committing. Work from the clean increment checkout.

```sh
git add -A
git commit -m "feat(photo-evidence): stage private evidence and capture photos in the form"
git push
```

### Task 8: Recover a failed or interrupted unchanged submission

**Files:**

- Modify: `src/SnagList.Api/Reporting/ReportingRoutes.cs`
- Modify: `src/SnagList.Api/Reporting/ReportStore.cs`
- Modify: `src/SnagList.Api/Reporting/Contracts.cs`
- Create: `src/SnagList.Api/Database/004_attempt_outcomes.sql`
- Modify: `web/mobile/src/ReportForm.tsx`
- Create: `web/mobile/src/Submission.ts`
- Modify: `tests/e2e/fixtures.ts`
- Test: `tests/e2e/08-retry.spec.ts`

**Interfaces:**

Owner-bound immutable submit from task 4 and saved photo manifest from task 7. Task 9 reuses the two terminal outcomes and the browser snapshot.

**web/mobile/src/Submission.ts (TypeScript)**

```typescript
/** The server result or current uncertainty of a single attempt. */
export type AttemptOutcome =
  | { readonly kind: 'accepted'; readonly number: string }
  | { readonly kind: 'failed' }
  | { readonly kind: 'unknown' }

/** Values frozen before sending an attempt. */
export interface SubmissionSnapshot {
  /** Stable client-generated identifier for this attempt. */
  readonly attemptId: string
  /** Serialized request body with selected staging references. */
  readonly body: string
}

/**
 * Sends the immutable snapshot and classifies the result.
 * @param draftId Owner-bound draft identifier.
 * @param attempt Attempt and payload to send unchanged.
 * @returns Accepted receipt, confirmed failure, or unknown outcome.
 */
export declare function submitAttempt(draftId: string, attempt: SubmissionSnapshot): Promise<AttemptOutcome>
```

- [ ] **Step 1: Write the failing test**

Save the complete test as `tests/e2e/08-retry.spec.ts`.

```typescript
import { expect, test } from '@playwright/test'
import { fillReport, signIn, submitReport, syntheticPhoto } from './fixtures'

test('a dropped accepted response recovers one original receipt', async ({ page, request }) => {
  const token = await signIn(page, 'staff-a', 'mobile')
  await page.goto('/mobile/report/new')
  const description = 'Receipt retry ' + crypto.randomUUID()
  await fillReport(page, 'North', 'Hall', description, 'Normal')
  let accepted: { number: string } | undefined
  await page.route('**/api/staff/drafts/*/submit', async route => {
    const response = await route.fetch()
    accepted = await response.json()
    await route.abort('failed')
  }, { times: 1 })
  await page.getByRole('button', { name: 'Submit report' }).click()
  await expect(page.getByRole('alert')).toContainText('Confirmation interrupted')
  const recovered = await submitReport(page, 'Retry submission')
  expect(recovered).toBe(accepted?.number)
  const list = await (await request.get('/api/staff/reports', {
    headers: { Authorization: 'Bearer ' + token },
  })).json()
  expect(list.filter((report: { number: string }) => report.number === recovered)).toHaveLength(1)
})

test('definitive failure preserves the entered photo, urgency and text', async ({ page }) => {
  await signIn(page, 'staff-a', 'mobile')
  await page.goto('/mobile/report/new')
  await fillReport(page, 'North', 'Hall', 'Retained evidence', 'Unsure')
  await page.getByLabel('Choose photo').setInputFiles(syntheticPhoto('retained.jpg'))
  await expect(page.getByRole('img', { name: 'retained.jpg' })).toBeVisible()
  await page.route('**/api/staff/drafts/*/submit', async route => {
    const url = route.request().url().replace(/\/submit$/, '/attempts/' + route.request().postDataJSON().attemptId + '/resolve')
    await route.fetch({ url, postData: '{}' })
    await route.fulfill({ status: 409, json: { code: 'attemptFailed' } })
  }, { times: 1 })
  await page.getByRole('button', { name: 'Submit report' }).click()
  await expect(page.getByRole('alert')).toContainText('Submission failed')
  await expect(page.getByLabel('Description', { exact: true })).toHaveValue('Retained evidence')
  await expect(page.getByRole('radio', { name: 'Unsure' })).toBeChecked()
  await expect(page.getByRole('img', { name: 'retained.jpg' })).toBeVisible()
  expect(await submitReport(page, 'Retry submission')).toBeTruthy()
})
```

- [ ] **Step 2: Run the failing test**

```sh
npm run e2e -- 08-retry.spec.ts
```

Before implementation the test fails for the following reason. The retry fails to recover the original receipt or retain a failed draft.

- [ ] **Step 3: Implement recover a failed or interrupted unchanged submission**

Distinguish accepted, definitively failed and unknown outcomes. Keep one immutable snapshot and attempt ID for an unchanged uncertain retry. A successful transaction creates one Report in Submitted, writes the original receipt and links photos, then marks the draft accepted. An identical retry reads that same receipt before validating mutable draft state. An attempt already marked no-report always refuses late acceptance. A definitive pre-acceptance failure lets the open form request a fresh attempt with all data retained. Lock acceptance and outcome transitions on the same draft row. A disconnected fetch neither clears input nor establishes failure. Add Playwright routing that sends a request upstream then drops its response, and a separate test that drops before dispatch for the next task.

Define 409 { code: "attemptFailed" } for a terminal no-report outcome. In this task include the terminal fencing operation internally and expose POST /api/staff/drafts/{draftId}/attempts/{attemptId}/resolve for the pre-acceptance integration fixture. Task 9 connects that operation to edited submission UI and exposes both definitive outcomes. A successful response includes number. For a dropped response keep the original immutable JSON and distinguish the retry action from initial Submit report. Store the draft/attempt status in PostgreSQL rather than SPA state alone. Classify invalid fields as correctable, leaving the draft open. Add database-level simultaneous matching submit and changed-snapshot reuse cases against real PostgreSQL. Assert one queue row and zero receipts for requests definitively closed without acceptance.

- [ ] **Step 4: Verify the task**

Run the commands in Step 2 again and run the completed e2e files that exercise the changed routes and UI. The targeted test and the earlier regression checks pass. Check the source behaviour and quality measures listed for this task.

- [ ] **Step 5: Commit and push**

Review the intended staged paths, diff, and ontology checks before committing. Work from the clean increment checkout.

```sh
git add -A
git commit -m "feat(submission-recovery): recover a failed or interrupted unchanged submission"
git push
```

### Task 9: Resolve edited retries and preserve local evidence

**Files:**

- Modify: `src/SnagList.Api/Reporting/ReportingRoutes.cs`
- Modify: `src/SnagList.Api/Reporting/ReportStore.cs`
- Modify: `src/SnagList.Api/Reporting/Contracts.cs`
- Modify: `web/mobile/src/Submission.ts`
- Modify: `web/mobile/src/ReportForm.tsx`
- Create: `web/mobile/src/RecoveredReport.tsx`
- Test: `tests/e2e/09-edited-retry.spec.ts`

**Interfaces:**

Stable attempt state from task 8 and local photo files plus ownership checks from task 7. Task 10 preserves the staged/committed deletion boundary.

**Reporting/ReportStore.cs (C#)**

```csharp
namespace SnagList.Api.Reporting;

/// <summary>Writes and reads reports from PostgreSQL.</summary>
public sealed partial class ReportStore
{
    /// <summary>Returns the accepted receipt or permanently closes the attempt as unaccepted.</summary>
    /// <param name="owner">Verified staff identity.</param>
    /// <param name="draftId">Server-issued draft identifier.</param>
    /// <param name="attemptId">Identifier of the original immutable attempt.</param>
    /// <param name="cancellationToken">Request cancellation signal.</param>
    /// <returns>The saved receipt, terminal failure or an access denial.</returns>
    public partial Task<IResult> ResolveAsync(UserIdentity owner, Guid draftId,
        Guid attemptId, CancellationToken cancellationToken);
}
```

**web/mobile/src/Submission.ts (TypeScript)**

```typescript
/**
 * Requests a definitive result under the server's draft lock.
 * @param draftId Owner-bound draft identifier.
 * @param attemptId Identifier of the original immutable attempt.
 * @returns The original receipt, terminal failure or continued uncertainty.
 */
export declare function resolveAttempt(draftId: string, attemptId: string): Promise<AttemptOutcome>
```

- [ ] **Step 1: Write the failing test**

Save the complete test as `tests/e2e/09-edited-retry.spec.ts`.

```typescript
import { expect, test } from '@playwright/test'
import { fillReport, signIn, submitReport, syntheticPhoto } from './fixtures'

for (const mode of ['accepted-discard', 'accepted-leave', 'failed'] as const) {
  test('edited recovery: ' + mode, async ({ page, request }) => {
    const token = await signIn(page, 'staff-b', 'mobile')
    const headers = { Authorization: 'Bearer ' + token }
    await page.goto('/mobile/report/new')
    const original = 'Original ' + crypto.randomUUID()
    const changed = 'Changed ' + crypto.randomUUID()
    await fillReport(page, 'South', 'Workshop', original, 'Normal')
    await page.getByLabel('Choose photo').setInputFiles(syntheticPhoto('original.jpg'))
    await expect(page.getByRole('img', { name: 'original.jpg' })).toBeVisible()
    let firstNumber: string | undefined
    let firstRequest: { url: string, data: unknown } | undefined
    await page.route('**/api/staff/drafts/*/submit', async route => {
      firstRequest = { url: route.request().url(), data: route.request().postDataJSON() }
      if (mode !== 'failed') firstNumber = (await (await route.fetch()).json()).number
      await route.abort('failed')
    }, { times: 1 })
    await page.getByRole('button', { name: 'Submit report' }).click()
    await expect(page.getByRole('alert')).toContainText('Confirmation interrupted')
    await page.getByLabel('Description', { exact: true }).fill(changed)
    await page.getByLabel('Choose photo').setInputFiles(syntheticPhoto('added.jpg'))

    let release!: () => void
    const withheld = new Promise<void>(resolve => { release = resolve })
    let reached!: () => void
    const resolving = new Promise<void>(resolve => { reached = resolve })
    await page.route('**/api/staff/drafts/*/attempts/*/resolve', async route => {
      reached()
      await withheld
      await route.continue()
    }, { times: 1 })
    await page.getByRole('button', { name: 'Retry submission' }).click()
    await resolving
    await expect(page.getByRole('button', { name: 'Submit report' })).toBeDisabled()
    const reports = async () => (await request.get('/api/staff/reports', { headers })).json()
    const changedReports = async () => (await reports()).filter((item: { description: string }) => item.description === changed)
    expect(await changedReports()).toHaveLength(0)
    if (mode !== 'failed') {
      await page.route('**/api/staff/drafts/*/photos/*', route => route.fulfill({ status: 404 }))
    }
    release()

    if (mode === 'failed') {
      await expect(page.getByLabel('Description', { exact: true })).toHaveValue(changed)
      expect((await request.post(firstRequest!.url, { headers, data: firstRequest!.data })).status()).toBe(409)
      const newNumber = await submitReport(page)
      expect(await changedReports()).toHaveLength(1)
      const saved = await (await request.get('/api/staff/reports/' + newNumber, { headers })).json()
      expect(saved.photos).toHaveLength(2)
      return
    }

    await expect(page.getByRole('heading', { name: 'Report submitted' })).toBeVisible()
    await expect(page.getByRole('link', { name: firstNumber! })).toBeVisible()
    await expect(page.getByText('Your later edits were never submitted.')).toBeVisible()
    const description = page.getByLabel('Description', { exact: true })
    await expect(description).toHaveValue(changed)
    await expect(description).toHaveAttribute('readonly', '')
    await expect(page.getByRole('img', { name: 'added.jpg' })).toHaveAttribute('src', /^blob:/)
    await description.press('Enter')
    expect(await changedReports()).toHaveLength(0)
    const saved = await (await request.get('/api/staff/reports/' + firstNumber, { headers })).json()
    expect(saved.description).toBe(original)
    expect(saved.photos).toHaveLength(1)
    await page.getByRole('link', { name: 'My reports' }).click()
    await page.getByRole('button', { name: 'Stay' }).click()
    await expect(description).toHaveValue(changed)
    if (mode === 'accepted-discard') await page.getByRole('button', { name: 'Discard edits' }).click()
    else {
      await page.getByRole('link', { name: 'My reports' }).click()
      await page.getByRole('button', { name: 'Leave' }).click()
    }
    await expect(page.getByRole('img', { name: 'added.jpg' })).toHaveCount(0)
  })
}
```

- [ ] **Step 2: Run the failing test**

```sh
npm run e2e -- 09-edited-retry.spec.ts
```

Before implementation the test fails for the following reason. Resolution permits an edited submission too early or loses later local input.

- [ ] **Step 3: Implement resolve edited retries and preserve local evidence**

Add POST /api/staff/drafts/{draftId}/attempts/{attemptId}/resolve. Under the same draft lock return the original receipt or record terminal no-report even if the original submit never reached the API. An unknown transport outcome leaves submission blocked and local changes available. Editing while uncertain never changes or removes the original manifest references. Accepted resolution prevents all submissions on that draft. Show the original receipt and display current edits as copyable, read-only text and object-URL image previews even with the draft photo endpoint unavailable. Guard both HTML and programmatic submit paths. A stay/leave dialog protects in-app navigation and beforeunload protects closing a dirty tab. Stay preserves edits. Discard edits or confirmed departure disposes of files and previews. After terminal no-report stage any retained new and expired photos, revalidate and use a new attempt ID. Preserve edits when a restage fails and identify the affected photo. A late request with the original ID remains fenced.

Resolve replies 200 with { kind: "accepted", number } or { kind: "failed" }, and direct submission with a fenced attempt returns 409. The application must suppress extra calls while resolution is in flight. For B31 link the original number in a receipt heading and render readonly inputs/textarea, never disabled text where users need to copy. Keep DOM text and previews available if every draft photo request returns 404. Protect Enter submission and ensure it leaves DB row count and evidence unchanged. Stage retained local edits only after a terminal failure and update the new immutable manifest before sending. Add the isolated expired-staging branch with task 10's cleanup command to confirm B32 restages bytes even when the older server object is gone. Where the entire draft has expired, create a fresh draft only after the original outcome can be proven unaccepted through its durable terminal result. An ambiguous 404 keeps the edited retry blocked.

- [ ] **Step 4: Verify the task**

Run the commands in Step 2 again and run the completed e2e files that exercise the changed routes and UI. The targeted test and the earlier regression checks pass. Check the source behaviour and quality measures listed for this task.

- [ ] **Step 5: Commit and push**

Review the intended staged paths, diff, and ontology checks before committing. Work from the clean increment checkout.

```sh
git add -A
git commit -m "feat(edited-recovery): resolve edited retries and preserve local evidence"
git push
```

### Task 10: Fence and remove abandoned staged photo objects

**Files:**

- Modify: `src/SnagList.Api/Reporting/PhotoStore.cs`
- Modify: `src/SnagList.Api/Reporting/ReportStore.cs`
- Create: `src/SnagList.Api/Reporting/PhotoCleanup.cs`
- Modify: `src/SnagList.Api/Program.cs`
- Create: `src/SnagList.Api/Database/005_photo_cleanup.sql`
- Modify: `infra/modules/workload/data.tf`
- Modify: `infra/modules/workload/operations.tf`
- Modify: `README.md`
- Modify: `tests/e2e/fixtures.ts`
- Test: `tests/e2e/10-photo-cleanup.spec.ts`

**Interfaces:**

Uses draft state from tasks 4, 8 and 9 and object reference state from task 7. Task 14 uses the idempotent cleanup command.

**Reporting/PhotoCleanup.cs (C#)**

```csharp
namespace SnagList.Api.Reporting;

/// <summary>Removes abandoned object references and staged photo bytes.</summary>
public sealed partial class PhotoCleanup
{
    /// <summary>Fences eligible rows, deletes their object versions and records success.</summary>
    /// <param name="grace">Minimum age of abandoned staging data before deletion.</param>
    /// <param name="cancellationToken">Signal that stops scheduling further deletion work.</param>
    /// <returns>The number of references removed in this run.</returns>
    /// <exception cref="InvalidOperationException">A required storage adapter is unavailable.</exception>
    public partial Task<int> RunAsync(TimeSpan grace, CancellationToken cancellationToken);
}
```

- [ ] **Step 1: Write the failing test**

Save the complete test as `tests/e2e/10-photo-cleanup.spec.ts`.

```typescript
import { expect, test } from '@playwright/test'
import { fillReport, runCleanup, signIn, submitReport, syntheticPhoto } from './fixtures'

test('repeat cleanup removes abandoned photos and leaves accepted evidence readable', async ({ page, request }) => {
  const token = await signIn(page, 'staff-a', 'mobile')
  const headers = { Authorization: 'Bearer ' + token }
  await page.goto('/mobile/report/new')
  await fillReport(page, 'North', 'Hall', 'Accepted photo', 'Normal')
  await page.getByLabel('Choose photo').setInputFiles(syntheticPhoto('keep.jpg'))
  await expect(page.getByRole('img', { name: 'keep.jpg' })).toBeVisible()
  const number = await submitReport(page)
  const saved = await (await request.get('/api/staff/reports/' + number, { headers })).json()
  await page.goto('/mobile/report/new')
  const staged = page.waitForResponse(response =>
    response.request().method() === 'POST' && /\/api\/staff\/drafts\/[^/]+\/photos$/.test(response.url()))
  await page.getByLabel('Choose photo').setInputFiles(syntheticPhoto('abandon.jpg'))
  const stageResponse = await staged
  expect(stageResponse.status()).toBe(201)
  const { id } = await stageResponse.json()
  await runCleanup()
  await runCleanup()
  expect((await request.get(stageResponse.url() + '/' + id, { headers })).status()).toBe(404)
  const kept = await request.get('/api/staff/reports/' + number + '/photos/' + saved.photos[0].id, { headers })
  expect(kept.ok()).toBeTruthy()
  expect((await kept.body()).byteLength).toBeGreaterThan(0)
})
```

- [ ] **Step 2: Run the failing test**

```sh
npm run e2e -- 10-photo-cleanup.spec.ts
```

Before implementation the test fails for the following reason. The cleanup command leaves abandoned evidence available.

- [ ] **Step 3: Implement fence and remove abandoned staged photo objects**

Implement a repeatable API image command photos cleanup. Use a configurable grace period defaulting to 24 hours for abandoned draft and unlinked object cleanup. Use the draft lock to mark old reservations or staged references as deleting before touching storage. Acceptance and upload completion reject fenced references. Delete the exact uncommitted object version where supported, retry existing fenced rows on a failed storage delete, and mark deleted only after success or confirmed absence. Reconcile incomplete uploads including a put that finishes after its reservation was fenced, and expire incomplete multipart uploads through lifecycle rules. Retain accepted draft receipt links for the life of a report. Reject expired draft IDs and permit re-staging within a still-valid draft as task 9 specifies. An unlinked photo grace period must leave cleanup eligible independently of an accepted photo. Expose on-demand cleanup in test and wire the live schedule in task 14. Exercise cleanup on an isolated synthetic stack with a zero-grace fixture and observable object keys.

Add runCleanup from the shared fixture fragment. Reserve, upload completion, promotion and cleanup serialize their state changes on the draft before touching separate object bytes. Store pending keys and object versions to support sweep after a race between upload completion and expiry. Keep a tombstone until a bounded upload operation has ended and reconciliation verified absence. Implement S3 lifecycle abort for abandoned multipart where supported. Test cleanup failure between fence and deletion, retry on next run, no promotion of fenced data, and that committed evidence plus acknowledged receipt survive restarts. Test B32 with deleted staged evidence using a fixture that expires staged evidence while its draft and terminal outcome are still recoverable. Run these destructive operations only against per-run synthetic storage. Return a nonzero exit when incomplete deletes remain and report only counts/opaque IDs in operational logs.

- [ ] **Step 4: Verify the task**

Run the commands in Step 2 again and run the completed e2e files that exercise the changed routes and UI. The targeted test and the earlier regression checks pass. Check the source behaviour and quality measures listed for this task.

- [ ] **Step 5: Commit and push**

Review the intended staged paths, diff, and ontology checks before committing. Work from the clean increment checkout.

```sh
git add -A
git commit -m "feat(photo-cleanup): fence and remove abandoned staged photo objects"
git push
```

## Increment checkpoint

Verify all tasks in this file are committed and pushed and CI is green. Post the build handoff with this increment's behaviour IDs, the test evidence and increment 04 as the next build checkpoint. Stop for review.
