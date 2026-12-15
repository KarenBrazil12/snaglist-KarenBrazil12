# 01 — Local walking skeleton (Tasks 1–3)

[← Overview](00-overview.md) · [Ontology](../../ontology.md)

Delivers B1, B28, B29. Creates both sign-in surfaces, the API, Compose, the CI pipeline and the Terraform baseline. It can be started locally with synthetic identities.

### Task 1: Serve both applications and the API

**Files:**

- Create: `src/SnagList.Api/SnagList.Api.csproj`
- Create: `src/SnagList.Api/Program.cs`
- Create: `src/SnagList.Api/Hosting.cs`
- Create: `package.json`
- Create: `package-lock.json`
- Create: `web/mobile/index.html`
- Create: `web/mobile/vite.config.ts`
- Create: `web/mobile/src/main.tsx`
- Create: `web/maintenance/index.html`
- Create: `web/maintenance/vite.config.ts`
- Create: `web/maintenance/src/main.tsx`
- Create: `web/shared/runtime-config.ts`
- Create: `tests/e2e/playwright.config.ts`
- Create: `SnagList.sln`
- Create: `web/mobile/tsconfig.json`
- Create: `web/maintenance/tsconfig.json`
- Test: `tests/e2e/01-hosting.spec.ts`

**Interfaces:**

Existing .NET 10 and Node 22 workspace. Public runtime configuration is consumed by tasks 2 and 3.

**config.ts (TypeScript)**

```typescript
/** Public runtime settings used by either application. */
export interface RuntimeConfig {
  /** Exact OpenID Connect discovery issuer. */
  readonly issuer: string
  /** Configured API token audience. */
  readonly audience: string
  /** Public client identifier for staff. */
  readonly mobileClientId: string
  /** Public client identifier for maintenance. */
  readonly maintenanceClientId: string
  /** API origin and optional path prefix. */
  readonly apiBaseUrl: string
  /** Provider adapter selected by the deployment. */
  readonly provider: 'keycloak' | 'entra'
  /** Single delegated API scope for the Entra client. */
  readonly delegatedScope?: string
}

/**
 * Fetch public settings from the API.
 * @param baseUrl API origin visible to the browser.
 * @returns The validated runtime settings.
 * @throws When configuration is missing or the response is invalid.
 */
export declare function readRuntimeConfig(baseUrl: string): Promise<RuntimeConfig>
```

- [ ] **Step 1: Write the failing test**

Create the root npm package, Playwright package and test configuration as the test harness. Save the complete test as `tests/e2e/01-hosting.spec.ts`. Point it at a local API process or the disposable Compose image once available.

```typescript
import { expect, test } from '@playwright/test'

test('serves both SPA routes and leaves unknown API routes as 404', async ({ page, request }) => {
  await page.goto('/mobile/report/new')
  await expect(page.getByRole('heading', { name: 'SnagList reporting' })).toBeVisible()
  await page.goto('/maintenance/queue')
  await expect(page.getByRole('heading', { name: 'SnagList maintenance' })).toBeVisible()
  expect((await request.get('/api/no-such-route')).status()).toBe(404)
  expect((await request.get('/api/health/live')).ok()).toBeTruthy()
  const config = await (await request.get('/api/runtime-config')).json()
  expect(config.mobileClientId).toBe('pencilsdown-mobile')
  expect(config.maintenanceClientId).toBe('pencilsdown-desktop')
})
```

- [ ] **Step 2: Run the failing test**

```sh
npm run build
dotnet build SnagList.sln
npm run e2e -- 01-hosting.spec.ts
```

Before implementation the test fails for the following reason. The published application or one of its SPA routes is missing.

- [ ] **Step 3: Implement serve both applications and the API**

Create a .NET 10 ASP.NET Core application, Vite React/TypeScript mobile and maintenance packages, and Node 22 root npm package with pinned lockfile. Both production builds emit separately and are copied to the API's static content. Support Vite dev ports 5173 and 5174 and API port 5080. Route /mobile and /maintenance deep links only to their respective index files. Map /api before SPA fallbacks and leave unknown API routes as 404. Serve public runtime configuration at /api/runtime-config with origins, issuer, audience, environment and the two clients. Provide health endpoints at /api/health/live and /api/health/ready. Empty shells use the accessible page headings SnagList reporting and SnagList maintenance.

Scaffold the solution and use dotnet build here because there is no test project until additional service-level tests are written. Configure npm scripts build and e2e at the repository root. The e2e script calls playwright test --config tests/e2e/playwright.config.ts. Playwright picks E2E_BASE_URL, defaulting to http://127.0.0.1:5080, and starts the published app against the fixture if no stack is supplied. Enable Chromium and record traces on failure. Keep separate build bases /mobile/ and /maintenance/. Initialise the two clients through public config. Test path ownership with the exact title of each page. The Task 1 anonymous test expects the public headings to remain visible when task 2 adds sign-in.

- [ ] **Step 4: Verify the task**

Run the commands in Step 2 again and run the completed e2e files that exercise the changed routes and UI. The targeted test and the earlier regression checks pass. Check the source behaviour and quality measures listed for this task.

- [ ] **Step 5: Commit and push**

Review the intended staged paths, diff, and ontology checks before committing. Work from the clean increment checkout.

```sh
git add -A
git commit -m "feat(scaffold): serve both applications and the API"
git push
```

### Task 2: Sign in and enforce role boundaries

**Files:**

- Create: `src/SnagList.Api/Identity/IdentityPolicies.cs`
- Modify: `src/SnagList.Api/Program.cs`
- Modify: `package.json`
- Modify: `package-lock.json`
- Create: `web/shared/auth.ts`
- Create: `web/shared/api.ts`
- Modify: `web/mobile/src/main.tsx`
- Modify: `web/maintenance/src/main.tsx`
- Create: `tests/e2e/fixtures.ts`
- Create: `tests/e2e/realm.json`
- Test: `tests/e2e/02-identity.spec.ts`

**Interfaces:**

RuntimeConfig and SPA hosts from task 1. Later routes use the staff and maintenance policies and GetUserIdentity.

**Identity/IdentityPolicies.cs (C#)**

```csharp
namespace SnagList.Api.Identity;

/// <summary>Stable identity used to enforce ownership across client registrations.</summary>
/// <param name="ProviderKey">Verified issuer for Keycloak or verified tenant for Entra.</param>
/// <param name="UserKey">Verified subject for Keycloak or object identifier for Entra.</param>
public sealed record UserIdentity(string ProviderKey, string UserKey);

/// <summary>Maps authentication and the two independent role policies.</summary>
public static partial class IdentityPolicies
{
    /// <summary>Registers bearer authentication and role requirements for protected endpoints.</summary>
    /// <param name="builder">Application builder supplying identity configuration.</param>
    /// <exception cref="InvalidOperationException">Identity configuration is missing or invalid.</exception>
    public static partial void AddSnagListIdentity(this WebApplicationBuilder builder);

    /// <summary>Reads the stable identity after successful bearer validation.</summary>
    /// <param name="principal">Authenticated request principal.</param>
    /// <returns>The stable provider and user keys.</returns>
    /// <exception cref="InvalidOperationException">Verified user claims are absent.</exception>
    public static partial UserIdentity GetUserIdentity(ClaimsPrincipal principal);
}
```

**web/shared/auth.ts (TypeScript)**

```typescript
/** Common surface for the Keycloak JS and MSAL Browser adapters. */
export interface AuthSession {
  /** Starts the provider redirect using PKCE. */
  signIn(): Promise<void>
  /** Completes a redirect and returns the in-memory API access token, or null when signed out. */
  accessToken(): Promise<string | null>
  /** Clears local state and signs out at the configured provider. */
  signOut(): Promise<void>
}
```

- [ ] **Step 1: Write the failing test**

Save the complete test as `tests/e2e/02-identity.spec.ts`.

```typescript
import { expect, test } from '@playwright/test'
import { signIn, type Actor, type Surface } from './fixtures'

const cases: [Actor, Surface, number][] = [
  ['staff-a', 'mobile', 204], ['staff-a', 'maintenance', 403],
  ['staff-b', 'mobile', 204], ['engineer-a', 'maintenance', 204],
  ['engineer-a', 'mobile', 403], ['dual-role', 'mobile', 204],
  ['dual-role', 'maintenance', 204], ['no-role', 'mobile', 403],
  ['no-role', 'maintenance', 403],
]

for (const [actor, surface, status] of cases) {
  test(actor + ' on ' + surface, async ({ page, request }) => {
    const token = await signIn(page, actor, surface)
    const route = surface === 'mobile' ? 'staff' : 'maintenance'
    const path = '/api/' + route + '/session'
    expect((await request.get(path)).status()).toBe(401)
    expect((await request.get(path, { headers: { Authorization: 'Bearer ' + token } })).status()).toBe(status)
    if (status === 403) {
      await expect(page.getByRole('heading', { name: 'Access denied' })).toBeVisible()
    } else {
      const heading = surface === 'mobile' ? 'SnagList reporting' : 'SnagList maintenance'
      await expect(page.getByRole('heading', { name: heading })).toBeVisible()
    }
  })
}

test('rejects a tampered access token carrying an expired claim', async ({ page, request }) => {
  const token = await signIn(page, 'staff-a', 'mobile')
  const [header, body, signature] = token.split('.')
  const altered = Buffer.from(JSON.stringify({ ...JSON.parse(Buffer.from(body, 'base64url').toString()), exp: 0 })).toString('base64url')
  const bearer = header + '.' + altered + '.' + signature
  expect((await request.get('/api/staff/session', { headers: { Authorization: 'Bearer ' + bearer } })).status()).toBe(401)
})
```

- [ ] **Step 2: Run the failing test**

```sh
npm run e2e -- 02-identity.spec.ts
```

Before implementation the test fails for the following reason. Role-protected session endpoints or browser guards are missing.

- [ ] **Step 3: Implement sign in and enforce role boundaries**

Configure JWT bearer validation and fail startup if issuer, audience or Entra tenant/scope settings are missing. Use exact configured issuer and audience, signature and lifetime validation, verified subject or Entra tenant and object ID, API delegated scope for Entra, and delegated user token contract for Keycloak. Normalise roles centrally and allow both policies independently. Expose GET /api/staff/session and GET /api/maintenance/session, returning 204 on access, 401 without a valid token and 403 without the role. Both SPA guards call the corresponding API before rendering protected navigation. Implement Keycloak JS and MSAL Browser adapters using authorization code with PKCE, access tokens in memory and configured exact callbacks and CORS allowlist. For CI provision realm users staff-a, staff-b, engineer-a, engineer-b, dual-role and no-role, with disposable test credentials. Use an auth-free shell for signed-out and a denial heading Access denied for signed-in disallowed users.

Use JSON property names shown by the tests. Map the browser sign-in button to AuthSession.signIn, render it while signed out, and call the app's protected session route as soon as accessToken resolves. Maintain a separate realm import with public clients and exact fixture callbacks, an audience mapper and realm-role mapping to the top-level roles claim. The disposable password is fixture-only. Assign developer-synthetic credentials through local config. Test 401 for bad audience, wrong issuer, missing subject/delegation and correctly signed expired tokens using a second ephemeral fixture realm and short-lived fixture tokens. Test a properly validated app with no role combination granting unintended access. Keep B28 and B29 denial checks at every new protected route in later tasks. Create the fixture file with only signIn and the Actor and Surface types here.

- [ ] **Step 4: Verify the task**

Run the commands in Step 2 again and run the completed e2e files that exercise the changed routes and UI. The targeted test and the earlier regression checks pass. Check the source behaviour and quality measures listed for this task.

- [ ] **Step 5: Commit and push**

Review the intended staged paths, diff, and ontology checks before committing. Work from the clean increment checkout.

```sh
git add -A
git commit -m "feat(identity): sign in and enforce role boundaries"
git push
```

### Task 3: Boot the local stack in CI and validate Terraform

**Files:**

- Create: Dockerfile
- Create: `compose.yaml`
- Create: `compose.ci.yaml`
- Modify: `README.md`
- Create: `.github/workflows/application-ci.yml`
- Create: `infra/modules/workload/versions.tf`
- Create: `infra/environments/test/main.tf`
- Create: `infra/environments/live/main.tf`
- Modify: `tests/e2e/playwright.config.ts`
- Modify: `tests/e2e/fixtures.ts`
- Create: `compose.ci/keycloak-proxy.conf`
- Create: `compose.ci/init-storage.sh`
- Create: `compose.ci/generate-tls.sh`
- Test: `tests/e2e/03-compose.spec.ts`

**Interfaces:**

Public health and runtime configuration from task 1, plus routes, roles and realm fixture from task 2. Later AWS roots consume the infrastructure skeleton.

**infra/modules/workload/versions.tf (HCL)**

```hcl
# The workload settings differ by environment; the module implementation is shared.
variable "environment" {
  description = "Deployment identifier, test or live."
  type        = string
}

variable "aws_account_id" {
  description = "Approved AWS account identifier for this deployment."
  type        = string
}
```

- [ ] **Step 1: Write the failing test**

Save the complete test as `tests/e2e/03-compose.spec.ts`.

```typescript
import { expect, test } from '@playwright/test'
import { signIn } from './fixtures'

test('the Compose API validates tokens from the exact browser-visible issuer', async ({ page, request }) => {
  const settings = await (await request.get('/api/runtime-config')).json()
  expect(settings.issuer).toMatch(/^https:\/\//)
  const discovery = await request.get(settings.issuer + '/.well-known/openid-configuration')
  expect(discovery.ok()).toBeTruthy()
  expect((await discovery.json()).issuer).toBe(settings.issuer)
  expect((await request.get('/api/health/ready')).ok()).toBeTruthy()
  const token = await signIn(page, 'staff-a', 'mobile')
  const claims = JSON.parse(Buffer.from(token.split('.')[1], 'base64url').toString())
  expect(claims.iss).toBe(settings.issuer)
  expect((await request.get('/api/staff/session', { headers: { Authorization: 'Bearer ' + token } })).status()).toBe(204)
})
```

- [ ] **Step 2: Run the failing test**

```sh
docker compose -f compose.yaml -f compose.ci.yaml up --build -d
npm run e2e -- 03-compose.spec.ts
```

Before implementation the test fails for the following reason. The exact TLS issuer, container readiness or Compose fixture is unavailable.

- [ ] **Step 3: Implement boot the local stack in CI and validate Terraform**

Build the two SPAs then publish the API in one Linux image. Compose starts that image, PostgreSQL, MinIO and Mailpit with disposable storage and a private application bucket. Personal Compose uses the existing external realm with no SMTP setting. CI adds a disposable TLS Keycloak realm, generates a test CA, mounts the CA into API and browser trust, and uses one exact issuer discoverable inside and outside Compose. Document signed-in startup, reset/reseed and the restricted optional physical-phone listener, using ADR 0006. Create test and live Terraform roots calling the same placeholder workload module with isolated backend keys and an AWS provider in eu-west-2. In Actions run web build, .NET checks, terraform fmt -check -recursive, init -backend=false and validate for both roots, then Compose and Playwright. Upload failed test logs with no secrets and always tear the job down.

Name services app, postgres, minio and mailpit so later fixture commands address the same stack. Build React with npm ci and ASP.NET with SDK 10 in build stages, with ASP.NET 10 runtime in the final stage. Bind HTTPS and trust the fixture CA in CI. Omit the fixture CA and synthetic Keycloak service in personal Compose. Read TLS assets and injected secrets from local mounts and CI-generated files. Keep test accounts synthetic. Treat failure of discovery, issuer equality, API CA trust, PostgreSQL connectivity or private bucket readiness as unavailable readiness. Preserve the baseline path when CI runs without AWS credentials. When no trusted restricted phone listener is available, use the short-lived synthetic endpoint in task 14.

- [ ] **Step 4: Verify the task**

Run the commands in Step 2 again and run the completed e2e files that exercise the changed routes and UI. The targeted test and the earlier regression checks pass. Confirm the Actions workflow boots the disposable stack. Check the source behaviour and quality measures listed for this task.

- [ ] **Step 5: Commit and push**

Review the intended staged paths, diff, and ontology checks before committing. Work from the clean increment checkout.

```sh
git add -A
git commit -m "ci(local-delivery): boot the local stack in CI and validate Terraform"
git push
```

## Increment checkpoint

Verify all tasks in this file are committed and pushed and CI is green. Post the build handoff with this increment's behaviour IDs, the test evidence and increment 02 as the next build checkpoint. Stop for review.
