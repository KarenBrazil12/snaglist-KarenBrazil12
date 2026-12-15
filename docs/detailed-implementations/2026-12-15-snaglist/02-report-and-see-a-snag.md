# 02 — Report and see a snag (Tasks 4–6)

[← Overview](00-overview.md) · [Ontology](../../ontology.md)

Delivers B2, B4, B6, B7, B10, B11, B12, B17. Depends on increment 01. Staff can file a described snag and reopen its receipt, and maintenance can find it in the all-sites queue. The verified local slice also has an AWS test deployment path.

### Task 4: Submit described reports and read owned receipts

**Files:**

- Create: `src/SnagList.Api/Reporting/ReportingRoutes.cs`
- Create: `src/SnagList.Api/Reporting/ReportStore.cs`
- Create: `src/SnagList.Api/Reporting/Contracts.cs`
- Modify: `src/SnagList.Api/Program.cs`
- Create: `src/SnagList.Api/Database/001_reporting.sql`
- Create: `src/SnagList.Api/Database/seed.sql`
- Create: `web/mobile/src/ReportForm.tsx`
- Create: `web/mobile/src/OwnReports.tsx`
- Modify: `web/mobile/src/main.tsx`
- Modify: `tests/e2e/fixtures.ts`
- Modify: `README.md`
- Create: `src/SnagList.Api/Database/DatabaseMigrations.cs`
- Modify: `compose.yaml`
- Modify: `compose.ci.yaml`
- Test: `tests/e2e/04-reporting.spec.ts`

**Interfaces:**

UserIdentity and role policies from task 2, Compose database from task 3. Returns stable receipt and staff/maintenance read shapes used in tasks 5–13.

**Reporting/Contracts.cs (C#)**

```csharp
namespace SnagList.Api.Reporting;

/// <summary>Identifies a location at a known site.</summary>
/// <param name="SiteId">Seeded site key.</param>
/// <param name="RoomId">Room key for a listed room, when selected.</param>
/// <param name="AreaDescription">Description for an unlisted area, when supplied.</param>
public sealed record Location(string SiteId, string? RoomId, string? AreaDescription);

/// <summary>Immutable input supplied by one submission attempt.</summary>
/// <param name="AttemptId">Client-generated opaque identifier, stable on retry.</param>
/// <param name="Location">Location observed by the staff member.</param>
/// <param name="Description">Optional description of the snag.</param>
/// <param name="Urgency">An explicitly selected urgency.</param>
public sealed record SubmitReport(Guid AttemptId, Location Location, string? Description, Urgency? Urgency);

/// <summary>Confirmation for the report created by an accepted attempt.</summary>
/// <param name="Number">Stable public report number.</param>
public sealed record Receipt(string Number);
```

**Reporting/ReportStore.cs (C#)**

```csharp
namespace SnagList.Api.Reporting;

/// <summary>Writes and reads reports from PostgreSQL.</summary>
public sealed partial class ReportStore
{
    /// <summary>Validates and accepts an owner-bound submission or recovers its saved receipt.</summary>
    /// <param name="owner">Verified staff identity.</param>
    /// <param name="draftId">Server-issued draft identifier.</param>
    /// <param name="request">Immutable attempt input.</param>
    /// <param name="cancellationToken">Request cancellation signal.</param>
    /// <returns>The receipt, validation errors or a definitive refusal.</returns>
    public partial Task<IResult> SubmitAsync(UserIdentity owner, Guid draftId,
        SubmitReport request, CancellationToken cancellationToken);
}
```

- [ ] **Step 1: Write the failing test**

Save the complete test as `tests/e2e/04-reporting.spec.ts`.

```typescript
import { expect, test } from '@playwright/test'
import { fillReport, signIn, submitReport } from './fixtures'

test('a staff member supplies every required field and reopens the same receipt', async ({ page, browser, request }) => {
  const staff = await signIn(page, 'staff-a', 'mobile')
  await page.goto('/mobile/report/new')
  const urgency = page.getByRole('group', { name: 'Urgency' })
  const examples = {
    Low: 'A scuff on a corridor wall.',
    Normal: 'One failed light in an otherwise lit room.',
    High: 'A leak that makes a room unusable.',
    Unsure: 'A damp patch whose source and extent are unclear.',
  }
  for (const [entry, example] of Object.entries(examples)) {
    await expect(urgency.getByRole('radio', { name: entry })).not.toBeChecked()
    await expect(urgency.getByText(example, { exact: true })).toBeVisible()
  }
  await page.getByRole('button', { name: 'Submit report' }).click()
  for (const field of ['Choose a site', 'Choose a room or describe the area', 'Choose an urgency', 'Add a description or attach a photo']) {
    await expect(page.getByRole('alert').getByText(field)).toBeVisible()
  }
  await fillReport(page, 'North', 'Hall', 'Light in the hall', 'Normal')
  const number = await submitReport(page)
  await page.getByRole('link', { name: number, exact: true }).click()
  await expect(page.getByRole('heading', { name: number })).toBeVisible()
  await expect(page.getByText('Light in the hall', { exact: true })).toBeVisible()
  const own = await request.get('/api/staff/reports/' + number, { headers: { Authorization: 'Bearer ' + staff } })
  expect(await own.json()).toMatchObject({ number, status: 'Submitted', urgency: 'Normal', description: 'Light in the hall' })
  const otherContext = await browser.newContext()
  try {
    const other = await signIn(await otherContext.newPage(), 'staff-b', 'mobile')
    const headers = { Authorization: 'Bearer ' + other }
    expect((await request.get('/api/staff/reports/' + number, { headers })).status()).toBe(404)
    const list = await (await request.get('/api/staff/reports', { headers })).json()
    expect(list.some((item: { number: string }) => item.number === number)).toBeFalsy()
  } finally {
    await otherContext.close()
  }
})
```

- [ ] **Step 2: Run the failing test**

```sh
npm run e2e -- 04-reporting.spec.ts
```

Before implementation the test fails for the following reason. The form, owner-bound submit or saved receipt is missing.

- [ ] **Step 3: Implement submit described reports and read owned receipts**

Use Npgsql and numbered migrations applied once under a database migration lock. Seed North/Hall and South/Workshop. Use UUID row keys and a unique PostgreSQL sequence value for each public report number. Store that value as report_sequence for stable ordering. Persist an owner-bound draft, a canonical immutable attempt snapshot, and one receipt/report per accepted draft under a transaction that locks the draft. Use a draft plus attempt ID from the first release. Matching repeats recover the receipt. Refuse changed payloads against the same ID. Use PostgreSQL server time for submittedAt and explicit wire enum strings from the ontology. Provide site catalogue, draft, submit, staff list and staff detail and a policy-guarded maintenance detail. Use the form labels Site, Room, Describe the area, Description and Urgency, in addition to B4's exact copy. Validation checks site existence, room belonging to that site or a non-blank described area, explicit urgency and non-blank description for this increment. Report field errors and keep inputs. Confirm with a heading Report submitted and an issue number linked to own detail. Response-shape ownership joins use the verified identity, returning 404 for another owner. Preserve receipts across refresh by reading saved detail; keep unsent input only in the open tab. Staff detail stays compatible as later fields are added.

Map GET /api/staff/sites with stable North and South keys north and south and room IDs hall and workshop. POST /api/staff/drafts returns 201 with id. POST /api/staff/drafts/{draftId}/submit returns 200 with number, 422 with field errors or 409 for closed or mismatched attempts, and 404 for a missing or foreign draft. GET /api/staff/reports returns a JSON array of saved summaries including description and GET /api/staff/reports/{number} returns detail with photos and notes arrays initially empty. GET /api/maintenance/reports/{number} returns the separate maintenance detail for authorised engineers across all sites. Use route protection from task 2 and private, no-store delivery. Use /mobile/report/new and /mobile/reports/{number}. Add fillReport, submitReport and createReport to the fixtures using the shared fixture fragment. Use wire strings Submitted, Triaged, InProgress, Resolved and Rejected, display In progress in the UI, and use Low, Normal, High and Unsure for urgency. The number uses SN- followed by a positive database sequence value. Keep duplicate matches independent at submission. Confirm shortcuts, focus on field errors and a live receipt announcement.

- [ ] **Step 4: Verify the task**

Run the commands in Step 2 again and run the completed e2e files that exercise the changed routes and UI. The targeted test and the earlier regression checks pass. Check the source behaviour and quality measures listed for this task.

- [ ] **Step 5: Commit and push**

Review the intended staged paths, diff, and ontology checks before committing. Work from the clean increment checkout.

```sh
git add -A
git commit -m "feat(reporting): submit described reports and read owned receipts"
git push
```

### Task 5: Refresh and filter the all-sites maintenance queue

**Files:**

- Create: `src/SnagList.Api/Maintenance/QueueRoutes.cs`
- Create: `src/SnagList.Api/Database/002_queue_indexes.sql`
- Modify: `src/SnagList.Api/Program.cs`
- Create: `web/maintenance/src/Queue.tsx`
- Create: `web/maintenance/src/ReportDetail.tsx`
- Modify: `web/maintenance/src/main.tsx`
- Test: `tests/e2e/05-queue.spec.ts`

**Interfaces:**

Report tables and saved detail from task 4. Queue cursor and browser route serve through task 14.

**Maintenance/QueueRoutes.cs (C#)**

```csharp
namespace SnagList.Api.Maintenance;

/// <summary>Committed report query options.</summary>
/// <param name="Site">Optional site key.</param>
/// <param name="Status">Optional current report status.</param>
/// <param name="Urgency">Optional chosen or assessed urgency.</param>
/// <param name="Cursor">Opaque cursor for the next older page.</param>
public sealed record QueueFilter(string? Site, ReportStatus? Status, Urgency? Urgency, string? Cursor);

/// <summary>Maps the maintenance queue endpoint.</summary>
public static partial class QueueRoutes
{
    /// <summary>Registers the maintenance-only queue with indexed filtering and paging.</summary>
    /// <param name="app">Route builder that already has identity policies.</param>
    public static partial void MapQueue(this WebApplication app);
}
```

- [ ] **Step 1: Write the failing test**

Save the complete test as `tests/e2e/05-queue.spec.ts`.

```typescript
import { expect, test } from '@playwright/test'
import { createReport, signIn } from './fixtures'

test.setTimeout(180_000)

test('an unfiltered queue renders both sites, including after a missed history poll', async ({ page, request }) => {
  const token = await signIn(page, 'engineer-a', 'maintenance')
  for (let i = 0; i < 21; i++) {
    await createReport(page.context().browser()!, 'staff-a', 'North', 'Hall', 'Queue history ' + i)
  }
  await page.goto('/maintenance/queue')
  const first = await createReport(page.context().browser()!, 'staff-a', 'North', 'Hall', 'Queue north')
  await expect(page.getByRole('row').filter({ hasText: first.number })).toBeVisible({ timeout: 30_000 })
  expect(Date.now() - first.receiptAt).toBeLessThanOrEqual(30_000)
  await page.getByRole('button', { name: 'Older reports' }).click()
  const history = page.getByRole('table', { name: 'Older reports' })
  const link = history.getByRole('link').first()
  const name = await link.textContent()
  await link.focus()
  let miss = true
  await page.route('**/api/maintenance/queue*', async route => {
    if (miss && !new URL(route.request().url()).searchParams.has('cursor')) {
      miss = false
      await route.abort('timedout')
    } else await route.continue()
  })
  const second = await createReport(page.context().browser()!, 'staff-b', 'South', 'Workshop', 'Queue south', 'Unsure')
  const newer = page.getByRole('table', { name: 'Recent reports' })
  await expect(newer.getByRole('row').filter({ hasText: second.number })).toContainText('Submitted', { timeout: 30_000 })
  expect(Date.now() - second.receiptAt).toBeLessThanOrEqual(30_000)
  expect(miss).toBe(false)
  await expect(history.getByRole('link', { name: name! })).toBeFocused()
  const list = await request.get('/api/maintenance/queue?site=south&status=Submitted&urgency=Unsure', {
    headers: { Authorization: 'Bearer ' + token },
  })
  expect((await list.json()).rows.map((row: { number: string }) => row.number)).toContain(second.number)
  await page.getByRole('combobox', { name: 'Site' }).selectOption({ label: 'South' })
  await page.getByRole('combobox', { name: 'Status' }).selectOption({ label: 'Submitted' })
  await page.getByRole('combobox', { name: 'Urgency' }).selectOption({ label: 'Unsure' })
  await expect(page.getByRole('row').filter({ hasText: first.number })).toHaveCount(0)
  await page.getByRole('button', { name: 'Clear filters' }).click()
  await expect(page.getByRole('row').filter({ hasText: first.number })).toBeVisible()
  await page.getByRole('link', { name: second.number, exact: true }).click()
  await expect(page.getByText('Queue south', { exact: true })).toBeVisible()
})
```

- [ ] **Step 2: Run the failing test**

```sh
npm run e2e -- 05-queue.spec.ts
```

Before implementation the test fails for the following reason. The all-sites queue or post-submission refresh is missing.

- [ ] **Step 3: Implement refresh and filter the all-sites maintenance queue**

Read only committed rows on the primary DB, order by submittedAt DESC then report_sequence DESC, apply all filters server-side, use parameterised SQL and cursor validation and index ordering and filters. Return a page of 20 with an opaque cursor encoding the final order keys. Queue rows show ReportNumber, Location, Urgency and ReportStatus, link to saved detail, and omit photo bytes. Log timing without report content. On unfiltered views schedule a monotonic 10-second tick, cap each active request at five seconds, abort stale work and keep the last rows. Refresh immediately on reconnect or visibility. On older pages keep cursor and focus, merge the newest rows above history by persisted report identity, and follow cursors if arrivals exceed one page. Render a live region for changes without re-announcing unchanged rows. Test both sites with measured receipt-to-row latency and one forced missed poll.

Use GET /api/maintenance/queue with site, status, urgency and cursor. Respond with rows and nextCursor (null at end), where each row includes number, location, urgency, status and submittedAt. For identical timestamps, order by report_sequence and encode it with submittedAt. Require invalid cursors to return 400. Use /maintenance/queue and /maintenance/reports/{number}. Ensure no browser asynchrony renders a stale filter response over a fresh selection. Add cases for identical times, two consecutive polls returning the same number, and backlog greater than one page. For Q2 record receipt-to-row and API-to-render separately, submit shortly after a tick, and force a stalled request as well as a failed request. Include a browser retry on reconnect and an initially hidden browser tab. Set test timeout to 180 seconds for the history fixture.

- [ ] **Step 4: Verify the task**

Run the commands in Step 2 again and run the completed e2e files that exercise the changed routes and UI. The targeted test and the earlier regression checks pass. Check the source behaviour and quality measures listed for this task.

- [ ] **Step 5: Commit and push**

Review the intended staged paths, diff, and ontology checks before committing. Work from the clean increment checkout.

```sh
git add -A
git commit -m "feat(queue): refresh and filter the all-sites maintenance queue"
git push
```

### Task 6: Add the shared AWS deployment path

**Files:**

- Create: `infra/modules/workload/network.tf`
- Create: `infra/modules/workload/application.tf`
- Create: `infra/modules/workload/data.tf`
- Create: `infra/modules/workload/identity.tf`
- Create: `infra/modules/workload/operations.tf`
- Create: `infra/modules/workload/variables.tf`
- Create: `infra/modules/workload/outputs.tf`
- Modify: `infra/environments/test/main.tf`
- Create: `infra/environments/test/versions.tf`
- Create: `infra/environments/test/variables.tf`
- Create: `infra/environments/test/backend.tf`
- Modify: `infra/environments/live/main.tf`
- Create: `infra/environments/live/versions.tf`
- Create: `infra/environments/live/variables.tf`
- Create: `infra/environments/live/backend.tf`
- Modify: `.github/workflows/application-ci.yml`
- Create: `.github/workflows/terraform-plan.yml`
- Create: `.github/workflows/aws-deploy.yml`
- Create: `infra/scripts/deploy.sh`
- Modify: `src/SnagList.Api/Hosting.cs`
- Modify: Dockerfile
- Create: `infra/environments/test/.terraform.lock.hcl`
- Create: `infra/environments/live/.terraform.lock.hcl`
- Test: `infra/modules/workload/tests/training.tftest.hcl`

**Interfaces:**

Shared roots and CI workflow from task 3, image health and first working slice from tasks 4–5. Task 14 consumes the digest deployment and module contract.

**infra/modules/workload/outputs.tf (HCL)**

```hcl
# Capacity and isolation values must be derived from planned AWS resources.
output "deployment_contract" {
  description = "Non-sensitive capacity, network, backup and private-storage settings used in module tests."
  value = {
    region                   = local.region
    desired_count            = aws_ecs_service.app.desired_count
    database_multi_az        = aws_db_instance.reports.multi_az
    availability_zone_count  = length(var.availability_zones)
    private_tasks            = local.private_tasks
    private_database         = !aws_db_instance.reports.publicly_accessible
    private_versioned_photos = local.private_versioned_photos
    https_only               = local.https_only
  }
}
```

- [ ] **Step 1: Write the failing test**

Save the complete test as `infra/modules/workload/tests/training.tftest.hcl`.

```hcl
mock_provider "aws" {}

run "training_environment_keeps_private_boundaries" {
  command = plan

  variables {
    environment = "test"
    aws_account_id = "111111111111"
    dns_name = "snaglist-test.example.org"
    issuer = "https://identity-test.example.org/realms/snaglist"
    availability_zones = ["eu-west-2a", "eu-west-2b"]
    availability_mode = "training"
  }

  assert {
    condition = output.deployment_contract.region == "eu-west-2" && output.deployment_contract.desired_count == 1 && !output.deployment_contract.database_multi_az
    error_message = "Training requires one task and Single-AZ PostgreSQL in London."
  }

  assert {
    condition = output.deployment_contract.private_tasks && output.deployment_contract.private_database && output.deployment_contract.private_versioned_photos && output.deployment_contract.https_only
    error_message = "Only TLS ingress may expose the workload."
  }
}
```

- [ ] **Step 2: Run the failing test**

```sh
terraform -chdir=infra/modules/workload test
terraform -chdir=infra/environments/test validate
```

Before implementation the test fails for the following reason. The module lacks the training variables or output.

- [ ] **Step 3: Implement add the shared AWS deployment path**

Review the first working slice on Compose before cloud work. Define private ECS tasks, RDS and versioned private S3, HTTPS ALB, ECR, ACM/DNS inputs, scoped roles and Secrets Manager, CloudWatch with content-free logs, and restricted egress. Support approved shared networking or a dedicated two-AZ network. Give test one small task, Single-AZ PostgreSQL, short retention, cost tags and alerts. Separate account, issuer, role and state for each root. Use encrypted versioned S3 backend and use_lockfile. GitHub Actions requests OIDC for the matching protected environment, checks AWS account and region, reviews plans, applies, migrates with an isolated one-off task, deploys an ECR digest, waits for health and supports rollback to the last working compatible digest. Expose read-only health without leaking runtime settings. Include optional AWS test smoke after account, network and cost confirmation, then tear down owned workload resources. If cloud test is scheduled only once, run the gated deployed smoke in task 14 after validating this increment locally.

Set Terraform CLI floor to 1.10 for lock files and pin the provider in both checked-in lock files. Implement module inputs from the test plus subnet IDs, ingress and egress settings, image digest, certificates, backend role and retention. Backend configs contain state keys and region. Supply approved account-owned bucket and role values at workflow runtime. Derive module test output from resource arguments or boundary checks. Verify scoped roles, S3 public access block, encryption, AZ subnet coverage, scoped secret consumption and test-to-live IAM account isolation using planned resource values. Give migration, app and task execution separate roles. Restrict workflow approval to protected AWS test/live environments and separate role identities. Include ephemeral test teardown. Preserve shared networking and state during training teardown. Confirm actual configuration with platform owner at execution time. Keep this task testable offline using mocked planning and validation.

- [ ] **Step 4: Verify the task**

Run the commands in Step 2 again and run the completed e2e files that exercise the changed routes and UI. The targeted test and the earlier regression checks pass. Validate both Terraform roots and review the test plan when account details are available. Check the source behaviour and quality measures listed for this task.

- [ ] **Step 5: Commit and push**

Review the intended staged paths, diff, and ontology checks before committing. Work from the clean increment checkout.

```sh
git add -A
git commit -m "ci(aws-test): add the shared AWS deployment path"
git push
```

## Increment checkpoint

Verify all tasks in this file are committed and pushed and CI is green. Post the build handoff with this increment's behaviour IDs, the test evidence and increment 03 as the next build checkpoint. Stop for review.
