# architecture.md — Project Structure & Responsibilities

**Purpose:**  
This document is the primary reference for the project layout. Before searching the codebase with grep or exploring directories, **read this file first**. It tells you exactly where functionality lives and when you should create a new file instead of forcing code into the wrong place.

Always follow rules from `AGENTS.md` (small focused changes, security/ownership first, respect existing architecture).

---

## 1. High-Level Architecture

```
Frontend (React + Vite :5173)
    │
    ├── API calls (fetch with credentials: 'include') → /api/*
    │
Backend (Express :5000)
    ├── authMiddleware (JWT from httpOnly cookie)
    ├── routes → controllers → services
    │
    ├── PostgreSQL (db-app)
    ├── USDA FoodData Central (via backend service only)
    └── PDF generation (pdf-lib)
```

**Key invariants (from AGENTS.md + PRODUCTION_READINESS_TODO):**
- JWT **never** leaves `HttpOnly` cookies.
- **All** resource operations must verify ownership via `resourceAuthorization.js`.
- Frontend **never** talks to USDA directly.
- No ORM, no Tailwind, no Next.js, no big framework changes.
- Patient data = sensitive health data → privacy & validation are critical.

---

## 2. Root Directory

| File / Folder               | Responsibility |
|-----------------------------|----------------|
| `AGENTS.md`                 | Agent instructions (read first for any task). |
| `PRODUCTION_READINESS_TODO.md` | Current production readiness checklist. Always consult when working on security, auth, validation, privacy, or deployment. |
| `README.md`                 | Project overview for humans. |
| `docker-compose.yml`        | Main orchestration: `db-app`, `backend`, `frontend`. Defines networks (`frontend_net`, `backend_net`) and volumes. |
| `docker-compose.test.yml`   | Test environment compose (used for integration tests). |
| `backend/`                  | Backend service (see below). |
| `frontend/`                 | Frontend service (see below). |
| `db/`                       | Database initialization and persistent data (see below). |
| `package-lock.json`         | Root lockfile (mostly irrelevant — packages are per service). |

---

## 3. Backend (`backend/`)

**Entry points:**
- `server.js` — Starts the HTTP server (`app.listen`).
- `app.js` — Creates the Express app, applies middleware (`express.json()`, `cookieParser()`), **mounts all routes** under `/api/*`.

### `backend/src/`

#### `config/`
- `db.js` — Creates and exports the `pg.Pool` (`appDb`) using `APP_DATABASE_URL`. Also does a simple connection test on load.

#### `middleware/`
- `authMiddleware.js` — Extracts `authToken` cookie, verifies JWT with `JWT_SECRET`, attaches `req.user = { id, role }`. Returns 401 on failure. **Applied to all protected routes.**

#### `routes/`
Thin layer that defines HTTP methods + paths and wires to controllers. Every router applies `authMiddleware`.

| Route File                    | Base Path                     | Main Responsibilities |
|-------------------------------|-------------------------------|-----------------------|
| `authRoutes.js`               | `/api/auth`                   | login, register, logout, profile (public + protected) |
| `patientRoutes.js`            | `/api/patients`               | CRUD for patients + `/count` |
| `dietRoutes.js`               | `/api/diet`                   | Plans (CRUD + PDF), dietician profile |
| `progressRoutes.js`           | `/api/progress`               | Patient progress measurements |
| `notesRoutes.js`              | `/api/notes`                  | Dietician notes per patient |
| `foodDataCentralRoutes.js`    | `/api/food-data-central`      | Proxy to USDA (search + get by fdcId) |

**Pattern:** Routes do almost nothing besides routing + middleware. Logic lives in controllers.

#### `controllers/`
Contain request handling, input validation (basic), calls to services, SQL queries, and response formatting.

| Controller                    | Domain                          | Key Notes |
|-------------------------------|---------------------------------|-----------|
| `authController.js`           | Registration & login            | Uses bcrypt + jwt. Creates user + dietician (currently **not transactional** — see TODO). |
| `patientController.js`        | Patients                        | Heavy use of `requireResourceOwnership`. |
| `dietController.js`           | Diet plans + PDF + dietician profile | Complex plan saving with product snapshots. PDF export. |
| `progressController.js`       | Progress entries                | Uses transactions (`BEGIN`/`COMMIT`). |
| `notesController.js`          | Notes                           | Ownership enforced on patient + note. |
| `foodDataCentralController.js`| USDA proxy                      | Delegates to service. |

#### `services/`
**Reusable business logic and cross-cutting concerns.**

| File                              | Purpose |
|-----------------------------------|---------|
| `resourceAuthorization.js`        | **Critical security service.** Central place for ownership checks (`requireResourceOwnership`, `getDieticianIdForUser`). Defines SQL queries for patient/plan/note/progress. Used by almost every controller. Has its own test. |
| `foodDataCentralService.js`       | Calls USDA FoodData Central API, normalizes responses (macros), handles errors/timeouts. **Never call USDA from frontend.** |
| `getPDFFromPlan.js`               | Generates PDF using `pdf-lib` + Inter fonts. |
| `getPlanDataById.js`              | Fetches full plan (days + meals + products) for PDF or editing. |

#### `utils/`
Small helper modules.

| File                  | Content |
|-----------------------|---------|
| `validators.js`       | `validateEmail`, `validatePassword` (used in auth). |
| `patientGoals.js`     | `isValidPatientGoal` — validates goal values against DB CHECK constraint. |
| `time.js`             | `localNow()` for logging. |

#### `assets/fonts/`
- `Inter_18pt-Regular.ttf`, `Inter_18pt-Bold.ttf` — embedded in generated PDFs.

#### `migrations/`
- Versioned schema changes (currently only `002_patient_goal.sql`).  
  **Note:** Main schema still lives in `db/init-app.sql`. Production readiness requires proper migration system.

### `backend/test/`

- `helpers/testDatabase.js` — Utilities for safe test DB reset + marker check.
- `integration/resourceOwnership.test.js` — **Very important.** Tests BOLA/IDOR using two different dieticians.
- `unit/testDatabase.test.js`
- `sql/99-test-environment-marker.sql`

Tests are run with Node's built-in test runner.

### Other backend files
- `Dockerfile` — Simple `node:20`, dev mode with nodemon.
- `package.json` — Express 5, pg, jsonwebtoken, bcrypt, pdf-lib, etc.

---

## 4. Frontend (`frontend/`)

**Entry point:**
- `src/index.jsx` — Defines the entire React Router tree (using `createBrowserRouter` + loaders/actions). Contains all route definitions.

**Routing structure (authenticated under `<Layout/>`):**
- `/dashboard`
- `/patients` + nested (`/:id`, `/add`, `/:id/health`, `/:id/personal`, etc.)
- `/plans` + `/plans/create`, `/plans/:id` (edit uses same component)
- `/calcs` (Analysis)
- `/settings`

Auth routes are outside Layout (`/login`, `/register`).

### `frontend/src/api/`

**Thin HTTP client layer.** One file per domain. All calls use `credentials: "include"`.

| File                              | Calls |
|-----------------------------------|-------|
| `api/auth/auth.js`                | login, register, logout, isLoggedIn, profile |
| `api/app/patients.js`             | getPatients, getPatientsCount, add, update, delete, getById |
| `api/app/diet.js`                 | plans, save/edit, PDF download, dietician profile |
| `api/app/progress.js`             | create/get progress |
| `api/app/notes.js`                | create/get notes |
| `api/app/foodDataCentral.js`      | search foods, get food by fdcId |

**Rule:** Components/pages call these functions. No raw `fetch` scattered around.

### `frontend/src/pages/`

Organized by top-level route.

#### `pages/auth/`
- `Auth.jsx` — Layout wrapper for login/register.
- `LoginForm.jsx`, `RegisterForm.jsx` — Forms + loaders/actions.

#### `pages/App/`
- `Layout.jsx` — Main shell with navigation + `<Outlet/>`. Loader calls `getLoggedDietician()`.
- `Main.module.css` — Main layout styles.

**Feature areas:**

| Area | Main Files | Notes |
|------|------------|-------|
| Dashboard | `dashboard/Dashboard.jsx` | Overview with counts. |
| Patients | `patients/Patients.jsx`, `PatientAdd.jsx`, `PatientsInfo.jsx` + nested | `PatientsInfo` has tabs (analysis/health/personal). Patient-specific components live in `patients/components/`. |
| Plans | `plans/Plans.jsx`, `plans/PlanCreator.jsx` | Complex state managed by `planReducer.js`. Uses `data_template.json` for defaults. Plan UI split into many small components in `plans/components/`. Local styles in `plans/styles/`. |
| Analysis | `analysis/Analysis.jsx` | Calculations (BMI/BMR/TDEE). |
| Settings | `settings/Settings.jsx` | Dietician profile editing. |

**Important patterns:**
- `planReducer.js` + `useReducer` for the entire plan editor state (days, meals, products).
- Loaders for data fetching + auth protection (`requireAuth`).
- Actions for form submissions (especially plan save).

### `frontend/src/components/`

**Shared, reusable UI components** (not feature-specific).

- `Table.jsx`, `Cards.jsx`, `FormInput.jsx`, `Modal.jsx`, `BmiBar.jsx`, `LoadingCircle.jsx`, `ActionButton.jsx`
- All have accompanying `.module.css`

### `frontend/src/utils/`

- `utils.js` — `requireAuth()`, `sleep()`, `roundDec()`
- `calcs.js` — BMI, BMR, TDEE calculations

### Config & Build

- `vite.config.js` — React plugin + dev proxy: `/api` → `http://backend:5000`
- `index.html` (root of public)
- `eslint.config.js`
- `Dockerfile` — `node:20`, dev server with host binding.

---

## 5. Database (`db/`)

| Location                    | Content |
|-----------------------------|---------|
| `db/init-app.sql`           | **Canonical schema definition.** Mounted on first run of postgres container. Contains tables: `users`, `dieticians`, `patients`, `patient_progress`, `diet_plans`, `diet_days`, `diet_meals`, `diet_products`, `dietician_notes`. |
| `db/migrations/`            | Empty (or contains only the one from backend). Future home of versioned migrations. |
| `db/app-data/`              | Postgres data volume (persistent). Do **not** edit manually. |

**Current schema facts (important for ownership):**
- `dieticians.user_id → users.id`
- `patients.dietician_id`, `diet_plans.dietician_id`, `dietician_notes.dietician_id` link resources to dieticians.
- Progress links through patients.

---

## 6. Feature-to-Location Quick Map

| Feature                  | Backend Routes/Controller | Frontend Pages + API | Special Services / Notes |
|--------------------------|-----------------------------|----------------------|--------------------------|
| Auth (login/register)    | `authRoutes` + `authController` | `pages/auth/*`, `api/auth/auth.js` | bcrypt + JWT cookie |
| Patients CRUD            | `patientRoutes` + `patientController` | `pages/App/patients/*`, `api/app/patients.js` | Ownership via `resourceAuthorization` |
| Diet Plans + PDF         | `dietRoutes` + `dietController` | `pages/App/plans/*`, `api/app/diet.js` | `getPDFFromPlan`, `getPlanDataById`, planReducer |
| Notes                    | `notesRoutes` + `notesController` | `patients/components/PatientsNotes`, `api/app/notes.js` | Ownership on create + delete |
| Progress                 | `progressRoutes` + `progressController` | `patients/components/PatientsProgress`, `api/app/progress.js` | Transactional |
| USDA Food Search         | `foodDataCentralRoutes` + `foodDataCentralController` | `plans/components/PlanSearchProductsUSDA`, `api/app/foodDataCentral.js` | `foodDataCentralService.js` only |
| Calculations (BMI etc.)  | None (client-side)          | `pages/App/analysis/`, `utils/calcs.js` | - |
| Dietician profile        | `dietRoutes` (get/update dietician) | `settings/`, `api/app/diet.js` | - |

---

## 7. When to Create a New File vs. Extend Existing

**Extend existing when:**
- The functionality clearly belongs to one of the existing domains (patients, plans, notes, progress, auth, food data).
- You are adding a route/controller pair — follow the established pattern (routes + controller + update `app.js` if new top-level router).
- Adding a reusable component or utility.
- Adding tests for an existing service (e.g. next to `resourceAuthorization.test.js`).

**Create a new file / structure when:**
- You are introducing a completely new bounded context (e.g. "appointments", "reports", "ingredients custom library").
- You need new cross-cutting services (e.g. `services/audit.js`, `services/email.js`).
- New shared UI components that are not simple variants of existing ones.
- Database changes that require new migration files (put in `db/migrations/` or `backend/src/migrations/` consistently).
- New API domain area that doesn't fit `/api/app/*` or `/api/auth`.

**Never:**
- Put business logic in routes files.
- Scatter raw fetch calls outside `src/api/`.
- Store JWT or sensitive data in localStorage or component state.
- Bypass `requireResourceOwnership` for any resource that has an ID.

---

## 8. Development & Testing Notes

- **Running:** `docker compose up`
- **Backend tests:** `npm test` / `npm run test:integration` (inside backend or via compose).
- **Important security test file:** `backend/test/integration/resourceOwnership.test.js`
- Vite dev proxy makes `/api` calls work without CORS issues in development.
- Fonts for PDF are bundled inside backend.

---

**How to use this document as an agent:**

1. Read `AGENTS.md`
2. Read `PRODUCTION_READINESS_TODO.md` (if task is security/production related)
3. Read relevant section(s) of `architecture.md`
4. Go directly to the correct file(s)
5. If the change doesn't fit any described location → propose a clean extension or new module following the existing patterns.

This structure should allow you to work with high precision without repeated broad searches.