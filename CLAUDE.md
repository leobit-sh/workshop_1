# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

LeoHR is an internal web app for HR staff (employee records, promotions, onboarding, activities).
**Frontend:** Angular 21 (`leohr.client/`). **Backend:** ASP.NET Core Web API, .NET 10 / C# 14 (`LeoHR.Server/`).
The user base is tiny — a single company's HR team. **Don't over-engineer:** no high-load caching, no
premature abstraction. Simple, readable code wins.

## Commands

### Full stack (local dev)

```bash
docker-compose up -d          # Postgres (5432) + pgAdmin (8080) for the LeoHR DB
```

Then either open `LeoHR.slnx` in Visual Studio and press F5 (starts backend + Angular dev server + browser),
or run the two sides manually:

```bash
cd LeoHR.Server && dotnet run --launch-profile Test    # backend on https://localhost:7019
cd leohr.client && npm start                            # frontend on https://localhost:5002
```

The Angular dev server proxies `/api` to the backend and the XHR-only `/connect/*` endpoints (token,
userinfo, revocation, JWKS) to the test identity server (`src/proxy.conf.js`). Run alone (no backend env
vars) it proxies `/api` to the deployed test API.

### Backend (`LeoHR.Server/`)

```bash
dotnet build LeoHR.Server/LeoHR.Server.csproj
dotnet format LeoHR.Server/LeoHR.Server.csproj --verify-no-changes --severity warn   # CI enforces this
dotnet ef migrations add <Name> --project LeoHR.Server                               # EF is design-time via LeoHrDbContextFactory
```

Migrations are applied automatically on startup (`db.Database.MigrateAsync()` in `Program.cs`); seed data
lives in the migrations themselves (rule 9). Analysis is strict (`CodeAnalysisTreatWarningsAsErrors`,
`EnforceCodeStyleInBuild`) — a warning fails the build.

### Backend integration tests (`LeoHR.Server.IntegrationTests/`)

```bash
dotnet test LeoHR.Server.IntegrationTests -p:ShouldRunNpmInstall=false
dotnet test LeoHR.Server.IntegrationTests -p:ShouldRunNpmInstall=false --filter "FullyQualifiedName~PromotionSendTests"
```

xUnit + `WebApplicationFactory`. Postgres comes from Testcontainers (Docker must be running), or from
`LEOHR_TEST_CONNECTION_STRING` when set (CI does this, since its runners can't run Docker).
`-p:ShouldRunNpmInstall=false` skips the Angular npm install pulled in through the server's `.esproj` reference.

### Frontend (`leohr.client/`)

```bash
npm install                       # CI uses: npm ci --legacy-peer-deps
npm run lint                      # angular-eslint; template prefer-control-flow is an ERROR
npm run format:check              # prettier (npm run format to fix)
npm run build                     # prod build; add -- --configuration=test for the Test build
npm test                          # @angular/build:unit-test with Vitest (jsdom)
npm test -- --include src/app/promotions/services/celebration-seen.store.spec.ts   # single spec
```

A husky `pre-commit` hook runs `lint-staged` (prettier + `eslint --fix` on staged files).

### E2E (`e2e/`, Playwright)

```bash
cd e2e && npm install
npx playwright test --project=chromium                                         # all tests, one browser
npx playwright test tests/promotions/promotions-list.spec.ts --project=chromium # single file
```

Tests run against the **deployed Test environment** (`https://test.leohr.leobit.co`, or `BASE_URL`), not a
local server. Login is Google SSO, so a saved session is reused: capture it once with
`npx playwright codegen https://test.leohr.leobit.co --save-storage=playwright/.auth/user.json` (gitignored).
In CI, `auth.setup.ts` builds that file from the `LEOHR_E2E_ACCESS_TOKEN` variable. Page objects live in
`e2e/pages/`, mirroring `e2e/tests/`. See `e2e/README.md`.

## Big-picture architecture

### Data sources

- **`LeoHrDbContext`** — PostgreSQL (local Docker in dev), the only database. Read/write,
  `UseSnakeCaseNamingConvention`, EF migrations. `SaveChangesAsync` auto-populates audit fields for entities
  inheriting `BaseAuditableEntity` (`CreatedAt/CreatedById/UpdatedAt/UpdatedBy`) — never set these by hand.
  Enum columns use `HasConversion<string>()`, so a new enum value (e.g. a Technology track) needs no migration
  — see `LeoHR.Server/README.md`.
- **Employee API** (`api.employee.leobit.co`) — the source of employee data, called with OAuth2 client
  credentials through `IEmployeeApiClient` / `IEmployeeLookup` in `Shared/Employees/`. The list is cached and
  refreshed in the background by `EmployeeCacheRefresher` (behind the `EmployeeDataCache` feature flag).
- **Inbound events** — other apps post employee events to `POST api/integrations/events` (`Policies.Integrations`);
  see the server README.

Background jobs (`IHostedService`): `MissingPromotionsJob` (keeps one open promotion per active employee,
soft-deletes leavers' promotions), `PromotionReadyEmailJob`, `EmployeeCacheRefresher`.

Feature flags use `Microsoft.FeatureManagement`: values in the `FeatureManagement` section of
`appsettings*.json`, names in `Shared/FeatureFlags/FeatureFlagNames.cs`.

### Config & secrets

`appsettings.{Environment}.json` is committed (logging, identity authority, the local LeoHR connection string).
`secrets.{Environment}.json` is **gitignored** and holds the Employee API client secret and SMTP credentials;
it is loaded by `Program.cs` and, at design time, by `LeoHrDbContextFactory`. Copy `secrets.template.json` to
`secrets.Test.json` / `secrets.Production.json`. Environments: **Test** (local dev and the test server),
**Production**, and **IntegrationTest** (used only by the test factory, so it never loads a developer's
`secrets.Test.json`).

### Auth

OIDC against Leobit IdentityServer (`test.identity.leobit.co` / `identity.leobit.co`). Client uses
`angular-oauth2-oidc`; server uses JwtBearer (`AddLeoHRAuthentication`). Access comes from two flag claims,
`LeoHRManage` and `LeoHROnboarding` (Read=1, Write=2, ReadWrite=3), plus the `leohr.integrations` scope for
service clients. Policies (`Shared/Extensions/Authentication/Policies.cs`):

| Policy | Requires |
|---|---|
| `Default` (the default policy) | authenticated user with a `sub` |
| `ManageRead` / `Manage` / `ManageAdmin` | `LeoHRManage` read / write / read+write |
| `OnboardingWrite` / `OnboardingAdmin` | `LeoHROnboarding` write / read+write |
| `OnboardingTasks` | onboarding read, **or** any onboarding task assigned to the user (the service then limits them to their own tasks) |
| `Integrations` | `leohr.integrations` scope |

Controllers are `[Authorize]`; restricted actions add `[Authorize(Policy = nameof(Policies.X))]`.

### Domain essentials

The full model (activities, promotions, the activity window, carry-over) is in the root `README.md`,
section "Domain model". The invariants that are easy to break:

- `PromotionEntity.LevelStartDate` is a **snapshot** taken at creation and never moved; `OverallInLevel`
  activities count only between it and the promotion's reference date (`PromotionRules`).
- Promotions are **soft-deleted** (`IsDeleted`) and hidden by a global query filter.
- Surplus points carry over as **cloned** `EmployeeActivity` rows with `CarriedFromPromotionId` set. Exclude
  them (`CarriedFromPromotionId == null`) wherever an employee's own activities are listed or edited, and
  delete them with their promotion.
- Criteria and activity edits with "Preserve history" create a new version instead of mutating the old one.

### Integration test harness

`LeoHrApiFactory` swaps in `FakeEmployeeApi` and `RecordingSmtpClient` (exposed as `factory.Employees` /
`factory.Smtp`), removes the hosted jobs, and replaces JwtBearer with `TestAuthHandler`: a caller is
described by the `X-Test-User` header, so use `factory.ClientFor(TestUser.HrAdmin(id))` etc. and the app's
real policies decide. Every test class must be `[Collection(ApiCollection.Name)]` — they share one database
and run one at a time, because promotion criteria and similar settings are global.

### Backend — Vertical Slice Architecture

One folder per feature under `Features/`, one service per feature (methods, not handler classes), thin
controllers, DTO validation via `DataAnnotations`. Slices never reference each other — see rule 3 below
and `LeoHR.Server/README.md`.

> The server README's section 11 ("throw domain-meaningful exceptions") is outdated. The codebase uses the
> **FluentResults** Results pattern (rule 6 below): services return `Result`/`Result<T>`, controllers call
> `.ToActionResult()` from `Shared/Extensions/ResultExtensions.cs`.

### Frontend structure

- **NgModule-based**, not standalone (`angular.json` schematics set `standalone: false`; components declare
  `standalone: false` explicitly). This overrides the "standalone always" guidance in the
  `angular21-best-practices` skill — do **not** convert this project to standalone components.
- Feature folders under `src/app/<feature>/` with `components/`, `services/`, `models/`, and a
  `<feature>.module.ts` + `<feature>-routing.module.ts`. App-wide singletons in `src/app/core/`
  (auth, guards, strategies). Reusable UI in `src/app/shared/`.
- Modern Angular idioms still apply: `inject()`, `signal()`/`computed()`, `ChangeDetectionStrategy.OnPush`
  (no `ChangeDetectorRef`), the `async` pipe or `takeUntilDestroyed` instead of manual subscriptions, RxJS
  streams over imperative component code, and built-in control flow
  (`@if`/`@for`/`@switch`/`@empty`) — `*ngIf`/`*ngFor` are lint errors and `CommonModule` should not be imported.
- Signal-based component APIs: `input()`, `output()`, `model()` instead of `@Input()`/`@Output()`/`@Input() set`;
  `computed()` for derived state, `effect()` only when a side effect is unavoidable.
- Another feature module's service is called only to read; changes go through the owning feature.
- Styling: Tailwind v4 utilities directly in templates; colors as CSS variables in `:root` (`styles.css`);
  component CSS only when unavoidable, scoped to the file that uses it.

### Deployment (GitLab CI, `.gitlab-ci.yml`)

Merge requests: AI review, Test build, integration tests, and a manual E2E job.
`develop` → build + deploy to Test (automatic). `master` → build + integration tests + deploy to Production
(manual gate; it needs the integration tests to pass). The deploy waits on `/api/health/db`.
`dotnet publish` runs the Angular build itself (via the `.esproj` project reference) and emits the SPA into
`wwwroot/`, so a single ASP.NET process serves both the SPA and `/api`, reverse-proxied by Nginx on EC2.
CI fails the build on `dotnet format --verify-no-changes`. The E2E job tests what is **already deployed** to
Test, not the MR's branch.

---

# LeoHR — Architecture Rules

Backend follows **Vertical Slice Architecture (VSA)** with plain controllers and **one service per feature**. No MediatR, no FluentValidation (use `DataAnnotations`), no CQRS, no per-use-case handler classes, no repository pattern.

See `LeoHR.Server/README.md` for the full guide and rationale.

## Folder layout

```
LeoHR.Server/
  Features/<FeatureName>/        ← one folder per business feature
    <FeatureName>Controller.cs    ← thin controller, one action per use case
    I<FeatureName>Service.cs      ← service interface
    <FeatureName>Service.cs       ← service impl, many methods
    Dto/                          ← feature-specific DTOs
  Shared/                         ← everything cross-feature: shared services (DbContexts, auth, email, toggles) AND passive types (DTOs, enums, constants)
  Models/Entities/                ← EF Core entities (shared across slices)
  Program.cs
```

## Rules

1. **One feature = one folder** under `Features/`: controller, `I<Feature>Service`, `<Feature>Service`, `Dto/`. A new use case is a new method on that service, not a new class.
2. **Thin controllers:** one action = one service call, no business logic. Validate DTOs with `DataAnnotations`.
3. **Slices never reference each other** — not directly, and not through a `Shared/` interface resolved to another slice's main service.
   - Read another slice's tables straight from `LeoHrDbContext` (`.AsNoTracking()` unless attached to an entity you save).
   - Write only your own entities. A write to another slice goes through a `Shared/` interface on a dedicated `<Purpose>Service` in the owning slice (e.g. `IPromotionActivities` → `PromotionActivitiesService`); wrap both saves in a transaction when they must land together.
   - Fix a violation in the MR that meets it.
4. **`Shared/`** holds cross-cutting infra (DbContexts, email, auth, Employee API) and types used by 2+ slices. Entities live in `Models/Entities/`.
5. **Register in `Program.cs`** as `AddScoped<IXxx, XxxService>()`. Never forward a `Shared/` interface with `GetRequiredService<…Service>()`.
6. **Results, not exceptions:** services return `Result`/`Result<T>`; controllers call `.ToActionResult()`.
7. **Audited entities inherit `BaseAuditableEntity`**; never set its fields by hand. `ActivityEntity` and `PromotionCriteriaEntity` predate it and keep their own `CreatedAt`/`UpdatedAt`, set in their services — leave them as they are.
8. **Comments:** one line for a non-obvious *why*. Never describe UI behaviour.
9. **HR-editable seed data** goes in raw SQL in a migration's `Up()`, not `HasData` (a later seed change overwrites HR's edits). `HasData` is only for read-only lists.
10. **API dates:** a moment in time (`CreatedAt`, `SentAt`, `ApprovedAt`, …) is a UTC `DateTime` (ISO 8601 with `Z`); the client converts it to local time for display. A calendar day with no time (`StartDate`, `DueDate`, `AccomplishedOn`, `Birthday`, …) is a `DateOnly` (`"2026-11-19"`) — as a UTC timestamp it can show up as the day before. `LevelStartDate` is a `DateTime` for historical reasons; keep it.
11. **Paging:** lists that keep growing (promotions, employees, onboarding tasks) take a filter model derived from `BaseFilterModel` (`PageNumber`, `PageSize`) `[FromQuery]` and return `PagedResult<T>` (`Shared/Models/Filter/`). Small or bounded lists (settings, options, a type's flows, the template library) return a plain `List<T>`.
12. **"Today" is the caller's date:** the server runs in UTC, so an endpoint that compares with today takes `[FromQuery, BindRequired] DateOnly today` (the client's local date, `yyyy-MM-dd`) and never falls back to the server's date.

When this file and the code disagree, follow the pattern the code uses and update this file — except where
`docs/api-conventions.md` records a ticket decision; that spec wins over older code.

Read-endpoint conventions and the ticket checklist: @docs/api-conventions.md
