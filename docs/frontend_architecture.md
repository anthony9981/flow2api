# Frontend Architecture

## 1) Overview
Flow2API frontend is a **server-served, static HTML + inline JavaScript** admin console.

- No React/Vue/Next build pipeline.
- UI is delivered from FastAPI routes in `src/main.py`:
  - `/` -> `static/login.html`
  - `/login` -> `static/login.html`
  - `/manage` -> `static/manage.html`
- Styling uses Tailwind via CDN (`https://cdn.tailwindcss.com`) with small inline custom CSS.

Frontend entry files:
- `static/login.html`
- `static/manage.html`

---

## 2) Runtime Composition

### Login page (`static/login.html`)
Responsibilities:
- Render admin login form.
- Call `POST /api/login` with `username/password` JSON.
- Save returned admin session token to `localStorage.adminToken`.
- Redirect to `/manage` after successful login.
- On page load, if token exists, validate quickly via `GET /api/stats` and redirect to `/manage` if valid.

### Management page (`static/manage.html`)
Responsibilities:
- Single-page admin console with tabbed sections:
  - Token management
  - System settings
  - Request logs
- Contains all UI structure and behavior inline in one large script block.
- Uses a lightweight helper set:
  - `checkAuth()`
  - `apiRequest()`
  - `showToast()`
  - many feature-specific loaders/savers.

---

## 3) Auth & Session Model (Frontend)

Session storage strategy:
- Token is stored in browser local storage under `adminToken`.

Request auth behavior:
- `apiRequest()` injects `Authorization: Bearer <adminToken>` for admin APIs.
- If any API returns `401`, frontend removes token and redirects to `/login`.

Important note:
- This is a token-in-localStorage model (simple and effective for this internal admin UI), not cookie-based session management.

---

## 4) Data Flow & State Pattern

State management is **manual, in-script state**, not framework-driven:

- Primary shared state:
  - `allTokens` array for token table rendering.
  - `window.allLogs`, `window.logDetailCache`, `window.logListMeta` for log panel caching.
- Rendering model:
  - Fetch data -> assign global variable -> render HTML string templates into DOM.
- UI interactions:
  - Buttons trigger async action handlers.
  - Handlers call API -> parse JSON -> refresh affected views.
- Notifications:
  - `showToast()` dynamically creates/removes toast nodes.

This is a classic imperative dashboard pattern with direct DOM updates.

---

## 5) API Integration Surface Used by Frontend

### Auth
- `POST /api/login`
- `POST /api/logout`

### Dashboard / Tokens
- `GET /api/stats`
- `GET /api/tokens`
- `POST /api/tokens`
- `PUT /api/tokens/{token_id}`
- `DELETE /api/tokens/{token_id}`
- `POST /api/tokens/{token_id}/enable`
- `POST /api/tokens/{token_id}/disable`
- `POST /api/tokens/{token_id}/refresh-credits`
- `POST /api/tokens/{token_id}/refresh-at`
- `POST /api/tokens/st2at`
- `POST /api/tokens/import`
- `POST /api/tokens/{token_id}/sora2/activate`

### Admin / Security
- `GET /api/admin/config`
- `POST /api/admin/config`
- `POST /api/admin/password`
- `POST /api/admin/apikey`
- `POST /api/admin/debug`

### Proxy / Cache / Generation / Call Logic
- `GET /api/proxy/config`
- `POST /api/proxy/config`
- `POST /api/proxy/test`
- `GET /api/cache/config`
- `POST /api/cache/enabled`
- `POST /api/cache/config`
- `POST /api/cache/base-url`
- `GET /api/generation/timeout`
- `POST /api/generation/timeout`
- `GET /api/call-logic/config`
- `POST /api/call-logic/config`

### Captcha / Plugin / Token Refresh / Logs
- `GET /api/captcha/config`
- `POST /api/captcha/config`
- `POST /api/captcha/score-test`
- `GET /api/plugin/config`
- `POST /api/plugin/config`
- `GET /api/token-refresh/config`
- `POST /api/token-refresh/enabled`
- `GET /api/logs`
- `GET /api/logs/{log_id}`
- `DELETE /api/logs`

---

## 6) UI Architecture Characteristics

Strengths:
- Very low deployment complexity (no JS build toolchain).
- Fast to iterate for admin workflows.
- Tight coupling with backend API contracts makes behavior straightforward.

Trade-offs:
- `manage.html` is a large monolith (UI + data + behavior in one file).
- No modular boundaries (components/services/modules).
- No frontend type system, bundling, or unit tests.
- Global mutable state may become harder to maintain as features grow.

---

## 7) Suggested Evolution Path (Optional)

If future maintenance cost rises, refactor incrementally while keeping behavior stable:

1. Split inline script into static JS modules (`static/js/`) by domain:
   - `auth.js`, `api.js`, `tokens.js`, `settings.js`, `logs.js`, `ui-toast.js`.
2. Centralize API client/error handling and response normalization.
3. Move long template strings into small rendering helpers per table/card.
4. Gradually add lightweight test coverage for pure formatting/render helpers.
5. Optionally migrate to a typed frontend stack later only if complexity demands it.

This phased approach preserves current UX while reducing risk.
