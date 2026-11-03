# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Forest management app (product name "Metsalo"): ASP.NET Core 10 REST API in `ForestManagement/` + SvelteKit 2 / Svelte 5 frontend in `frontend/`. UI text and user-facing API messages are in **Estonian**.

## Commands

Backend (run from `ForestManagement/`):
```bash
dotnet build ForestManagement.sln
dotnet run --project WebApp                 # http://localhost:5255, Swagger at /swagger (Development only)
dotnet ef migrations add <Name> --project App.DAL.EF --startup-project WebApp
```

Frontend (run from `frontend/`):
```bash
npm run dev       # http://localhost:5173, proxies /api -> localhost:5255
npm run check     # svelte-check type checking
npm run lint      # prettier --check + eslint
npm run format
npm run build
```

There are no automated test projects in the repo.

## Backend architecture

Layered solution; project references flow `WebApp → App.BLL → App.DAL → App.DAL.EF → App.Domain → Base.Domain/App.Contracts`, with `App.DTO` shared by BLL/DAL.

- **WebApp**: thin controllers in `Controllers/Api/` that inherit `ApiControllerBase`, which applies `[Authorize(AuthenticationSchemes = JwtBearer)]` to everything. Write endpoints usually add `[Authorize(Roles = "Admin")]`. Use `TryGetCurrentUserId` for the caller's id. `Program.cs` holds all DI registration (each new service must be registered there), JWT setup, CORS, and a custom in-memory login rate limiter for `POST /api/account/login`. Enums are serialized as strings (`JsonStringEnumConverter`).
- **App.BLL**: one service per aggregate (`Services/Interfaces` + `Services/Implementations`). Services take `IUnitOfWork`, map entities ↔ DTOs by hand (private `MapToDto`/`MapToListDto` methods — no AutoMapper), and return `null`/`false` for not-found so controllers can return 404. Activity create/update/delete receive `(userId, isAdmin)` and enforce ownership for non-admins.
- **App.DAL**: generic `Repository<T>` over `AppDbContext` plus entity-specific repositories with custom queries (includes, paging, filtering); all exposed via `UnitOfWork`. Adding an entity means: domain class (inherits `BaseEntity`, Guid `Id`), DbSet in `AppDbContext`, repository interface + impl, property on `IUnitOfWork`/`UnitOfWork`, DTOs, service, controller.
- **App.DAL.EF**: `AppDbContext` (Identity with `AppUser`/`AppRole` + Guid keys), migrations, and `DataSeeding/DataSeeder` (seeds roles and admin from `SeedAdmin` config).
- `Directory.Build.props` turns key nullable warnings (CS8600, CS8602, CS8603, CS8613, CS8618, CS8625) into errors.

**Database gotcha:** startup calls `Database.EnsureCreatedAsync()`, not `MigrateAsync()`. Migrations are *not* applied automatically; schema changes to an existing database need to be applied manually (`dotnet ef database update`). Npgsql legacy timestamp behavior is enabled.

**Data visibility is intentionally global:** every authenticated user can read data for every company. There is no per-company or tenant scoping, and `CompanyId` in routes and queries is only a filter. Don't add company-based access checks or flag their absence as a bug. Authorization comes only from the role (`Admin` for writes and admin features) and from activity ownership.

Domain hierarchy: Company → LandProperty → Cadaster (cadastral unit) → ForestStand; Activities (typed by admin-managed `ActivityType`) attach to a forest stand or cadaster and belong to a user; WorkOrders are also company-scoped. Excel export uses ClosedXML (`ActivityExportService`).

## Frontend architecture

- **Auth is purely client-side**: `lib/stores/auth.store.ts` holds access + refresh tokens in localStorage; `lib/services/auth.ts` refreshes them (`ensureValidToken`). `hooks.server.ts` does nothing. Roles: `admin` → `/admin/...`, `employee` → `/employee/...` (`getDefaultRouteForRole`); layouts redirect users who land in the wrong area.
- **API calls** go through `lib/utils/api-fetch.ts` (`apiFetch` injects the bearer token, retries 5xx/network errors, throws on non-OK). Use relative `/api/...` paths: Vite proxies them in dev and nginx in production. Each resource has a service class in `lib/services/` and TS DTO types in `lib/dtos/` that mirror the backend DTOs; keep them in sync when changing backend DTOs.
- **SSR**: root layout sets `ssr = false`; the `/employee` area re-enables `ssr = true`, so its `+page.ts` load functions must tolerate having no token on the server (use `ssrSafeApiFetch`, which returns `null`, and default the data).
- Route params are PascalCase (`[CompanyId]`, `[ForestStandId]`, …). Admin and employee trees mirror each other with separate components under `lib/components/admin` and `lib/components/employee`; shared ones live in `lib/components/shared`.
- `src/routes/api/*/+server.ts` are SvelteKit server endpoints that proxy Estonian government geo services (cadastral WFS, map tiles) for the Leaflet map (`CadastralMap.svelte`). They are separate from the .NET API.
- Built with `adapter-node`, Tailwind 4, and a PWA plugin (`vite.config.ts`).

### UI / design system

The admin area (`routes/admin/**`) uses a shared design system; the employee area (`routes/employee/**`) has not been migrated yet and still uses its own `employee-*` styles in `routes/employee/+layout.svelte`. Keep the two separate: don't restyle employee pages as a side effect of admin work.

- **Tokens** live in `routes/layout.css`: plain CSS variables on `:root` (`--forest-50…950`, `--canvas`, `--surface`, `--line`, `--ink`, `--ink-muted`, …) mapped into Tailwind via `@theme inline`, so both `bg-forest-700` / `text-ink-muted` utilities and `var(--ink)` in `<style>` blocks work. Use tokens, not hex values.
- **Shared classes** in `lib/styles/ui.css` (`ui-card`, `ui-card-title`, `ui-stat`, `ui-field`, `ui-label`, `ui-input`, `ui-thead-row`, `ui-th`, `ui-td`, `ui-dt`/`ui-dd`, `ui-count`, `ui-card-editing`). They are `ui-`-prefixed so they cannot collide with employee class names.
- **Components** in `lib/components/ui/`: `Button` (variants primary/secondary/ghost/danger/ghost-danger/destructive; renders `<a>` when given `href`), `Icon` (add new shapes to its path map rather than inlining SVGs), `Badge`, `Pagination`, `Switch`, `ConfirmDialog`. Admin-specific shared pieces are in `lib/components/admin/` (e.g. `LandPropertyTable`, `ActivityNewHeader`, `WorkOrderModal`).
- Page conventions: breadcrumb + header, white `ui-card` sections on the `--canvas` background, tinted table header with alternating row shading, and an explicit "Luba muutmine" edit mode (green outline, Tühista/Salvesta footer inside the card).

## Deployment

`Dockerfile.backend` / `Dockerfile.frontend` at the repo root; `docker-compose.yml` runs postgres, backend, frontend (Node on 3000), nginx and watchtower. `.github/workflows/deploy.yml` builds and pushes images to GHCR on push to `main`. Configuration lives in `.env` (see `.env.example`) and `appsettings.json` (`ConnectionStrings:DefaultConnection`, `JWT`, `SeedAdmin`, `FrontendUrl`).

## Reference docs

`docs/*_current.md` contain detailed documentation of the backend, database and frontend; `plans/` holds feature plans.
