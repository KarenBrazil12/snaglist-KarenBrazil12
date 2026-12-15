# SnagList detailed implementation plan

| Increment | Behaviour IDs | Quality IDs | Tasks |
| --- | --- | --- | --- |
| 01 [Local walking skeleton](01-local-walking-skeleton.md) | B1, B28, B29 | Q3, Q4 | 1–3 |
| 02 [Report and see a snag](02-report-and-see-a-snag.md) | B2, B4, B6, B7, B10, B11, B12, B17 | Q1, Q2, Q3, Q4, Q5 | 4–6 |
| 03 [Capture evidence and recover submissions](03-capture-evidence-and-recover.md) | B3, B5, B8, B9, B25, B30, B31, B32 | Q1, Q3, Q4, Q5, Q7, Q9 | 7–10 |
| 04 [Maintain reports and follow their progress](04-maintain-and-follow-reports.md) | B13, B14, B15, B16, B19, B20, B21, B22, B23, B24, B26, B27, B33, B34 | Q3, Q4, Q5, Q6, Q8 | 11–14 |

[Superpowers plan](../../superpowers/plans/2026-12-15-snaglist/plan.md) · [Vision](../../features/snaglist/01-vision.md) · [Behaviours](../../features/snaglist/02-behaviours.md) · [Architecture](../../features/snaglist/03-architecture.md) · [Ontology](../../ontology.md)

The first increment is the local walking skeleton. All active behaviours are P1, so the remaining order follows dependencies and timing risk. B18 is retired. Quality IDs recur where a later increment adds another path to verify.

## Execution

- Start from the reviewed plan on the development phase branch required by the feature workflow. Run one increment per session with OpenCode, Superpowers and the local Qwen model. Use one commit and push per task. Inspect intended staged files before committing or pushing. At an increment boundary, wait for green CI, post the handoff and stop.
- Run Node 22, .NET 10, Docker Compose, Terraform 1.10 or newer and Chromium via Playwright. Add a root npm package with Playwright, React, TypeScript and Vite and one lockfile. Set the root package type to module. Use npm ci and npx playwright install chromium in a new checkout. Use plain Npgsql and numbered SQL migrations. Use npm run build and dotnet build before e2e tests if changes touch either application.
- Use disposable Compose data and real fixture Keycloak tokens for e2e tests. Start CI Compose with the isolated flag SNAGLIST_ISOLATED_COMPOSE=1, exact HTTPS issuer, a trusted CI CA and deterministic synthetic seed. Run Playwright with one worker on the shared Compose fixture. Run UI tests separately against the approved AWS test environment once the stack is ready. Keep PostgreSQL mutation fixtures, privileged cleanup and fake-camera flags local to CI.
- Public wire paths and labels in the tests form the implementation contract. JSON uses camel case and string enum values. Test code references the frontmatter-backed source behaviours and the architecture's Q1–Q9 observations. Size, page and retention defaults in the detailed tasks are implementation settings, subject to the existing acceptance limits.
- Version SQL migrations with filename and checksum, run each once under a PostgreSQL advisory lock, and keep schemas compatible with the previously deployed image. Give the application and migrations separate AWS task roles. Apply the existing domain ontology protocol when implementation changes domain types or invariants.

## Measurement handoff

| ID | Build evidence carried into deployed verification |
| --- | --- |
| Q1 | Tasks 4 and 7 time form opening through visible receipt on iOS Safari and Android Chrome, once with description and once with in-form capture. Each run is under 60 seconds. |
| Q2 | Task 5 records receipt-to-row timings for two sites, the newest and older pages, and one deliberately missed poll. Each visible row arrives within 30 seconds. |
| Q3 | Tasks 2, 4, 7 and 11–13 cover app entry, direct requests, provider issuer, ownership, active lease, photo access and duplicate reference privacy. Task 14 records one synthetic account opening the same report from laptop and phone. |
| Q4 | Tasks 4, 5 and 11–12 exercise keyboard entry, reporting and maintenance updates, focus, announcement, and Continue editing. Task 14 records the screen-reader observations. |
| Q5 | Tasks 8 and 12 cover response loss after commit, one saved receipt, refused mutations and both correction paths with notification counts. |
| Q6 | Tasks 11–12 cover different and same-engineer races, save and cancel release, renewal, expiry and all four stale-save scenarios. Task 14 repeats a real five-minute expiry. |
| Q7 | Tasks 7 and 10 cover named photo failure, continued input, evidence-only recovery and retained validation after retry. |
| Q8 | Task 13 checks evidence on both reports and closure information, notification recipient and maintenance reference visibility. |
| Q9 | Tasks 9–10 cover edited recovery on both paths, unavailable draft-photo endpoint, disabled keyboard submission, discarding and restaging after expiration. |

## Shared synthetic fixture

Build `tests/e2e/fixtures.ts` incrementally. Task 2 defines the types and signIn. Task 4 appends the report helpers. Task 7 adds syntheticPhoto. Task 10 adds composeExec and runCleanup. Task 11 adds expireLease. Bring each import into scope when its first consumer is added. Use a CI-specific Keycloak realm with the six usernames in the fixture and the respective roles. Test and live credentials come from their own environment.

```typescript
import { execFileSync } from 'node:child_process'
import { resolve } from 'node:path'
import { expect, type Browser, type Page } from '@playwright/test'

/** Synthetic identity imported into the CI realm. */
export type Actor = 'staff-a' | 'staff-b' | 'engineer-a' | 'engineer-b' | 'dual-role' | 'no-role'
/** Application to which Keycloak redirects. */
export type Surface = 'mobile' | 'maintenance'

/**
 * Signs in through the real provider and observes the app's API bearer header.
 * @param page Isolated Playwright page for this session.
 * @param actor Synthetic realm username.
 * @param surface SPA under test.
 * @returns Access token sent to the app's session endpoint.
 */
export async function signIn(page: Page, actor: Actor, surface: Surface): Promise<string> {
  const path = surface === 'mobile' ? '/api/staff/session' : '/api/maintenance/session'
  const outgoing = page.waitForRequest(request =>
    new URL(request.url()).pathname === path && Boolean(request.headers()['authorization']))
  await page.goto('/' + surface)
  await page.getByRole('button', { name: 'Sign in' }).click()
  await page.getByLabel('Username or email').fill(actor)
  await page.getByLabel('Password', { exact: true }).fill(process.env.SNAGLIST_TEST_PASSWORD ?? 'snaglist-ci-fixture')
  await page.getByRole('button', { name: 'Sign In', exact: true }).click()
  return (await outgoing).headers()['authorization'].replace(/^Bearer /i, '')
}

/**
 * Enters the listed-room form fields while keeping the form open.
 * @param page Staff form page.
 * @param site Visible site label.
 * @param room Visible room label.
 * @param description Snag description.
 * @param urgency Visible urgency label.
 */
export async function fillReport(page: Page, site: string, room: string, description: string, urgency: string) {
  await page.getByLabel('Site', { exact: true }).selectOption({ label: site })
  await page.getByLabel('Room', { exact: true }).selectOption({ label: room })
  await page.getByLabel('Description', { exact: true }).fill(description)
  await page.getByRole('radio', { name: urgency, exact: true }).check()
}

/**
 * Sends a completed form and reads the visible receipt.
 * @param page Staff form page.
 * @param button Form action label for submitting or retrying.
 * @returns The stable report number.
 */
export async function submitReport(page: Page, button = 'Submit report'): Promise<string> {
  await page.getByRole('button', { name: button, exact: true }).click()
  await expect(page.getByRole('heading', { name: 'Report submitted' })).toBeVisible()
  const number = await page.getByRole('link', { name: /^SN-\d+$/ }).textContent()
  if (!number) throw new Error('Receipt did not contain a report number')
  return number
}

/**
 * Creates an independent synthetic report using the browser and returns its receipt time.
 * @param browser Browser owning the isolated staff context.
 * @param actor Report owner.
 * @param site Visible site label.
 * @param room Visible room label.
 * @param description Snag description.
 * @param urgency Visible urgency label.
 * @returns The report number and receipt timestamp in epoch milliseconds.
 */
export async function createReport(
  browser: Browser, actor: Actor, site: string, room: string, description: string, urgency = 'Normal',
) {
  const context = await browser.newContext()
  try {
    const page = await context.newPage()
    await signIn(page, actor, 'mobile')
    await page.goto('/mobile/report/new')
    await fillReport(page, site, room, description, urgency)
    return { number: await submitReport(page), receiptAt: Date.now() }
  } finally {
    await context.close()
  }
}

/**
 * Creates a valid, single-pixel PNG upload for isolated fixtures.
 * @param name Visible attachment name.
 * @returns Playwright file payload.
 */
export function syntheticPhoto(name: string) {
  const png = Buffer.from(
    'iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR42mP8/x8AAwMCAO+ip1sAAAAASUVORK5CYII=',
    'base64',
  )
  return { name, mimeType: 'image/png', buffer: png }
}

function composeExec(args: string[]): void {
  if (process.env.SNAGLIST_ISOLATED_COMPOSE !== '1') throw new Error('Synthetic Compose stack required')
  execFileSync('docker', ['compose', '-f', 'compose.yaml', '-f', 'compose.ci.yaml', ...args], {
    cwd: resolve(import.meta.dirname, '../..'),
    stdio: 'pipe',
  })
}

/** Runs cleanup immediately in the isolated Compose fixture. */
export function runCleanup(): void {
  composeExec(['exec', '-T', 'app', 'dotnet', 'SnagList.Api.dll', 'photos', 'cleanup', '--grace-seconds', '0'])
}

/**
 * Advances one lease to its expiry boundary using the isolated fixture database.
 * @param number Report number returned by the fixture.
 * @throws When called outside an isolated synthetic stack or with a malformed report number.
 */
export function expireLease(number: string): void {
  if (!/^SN-\d+$/.test(number)) throw new Error('Invalid synthetic report number')
  composeExec(['exec', '-T', 'postgres', 'psql', '-U', 'snaglist', '-d', 'snaglist', '-v', 'ON_ERROR_STOP=1', '-c',
    "UPDATE report_edit_locks SET expires_at = clock_timestamp() WHERE report_id = (SELECT id FROM reports WHERE number = '" + number + "')"])
}

```
