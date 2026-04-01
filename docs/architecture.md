# Architecture

Core entrypoint: `main.py` launches `src.main:app` with uvicorn settings from `src/core/config.py`.

App composition in `src/main.py` wires:

`Database -> ProxyManager -> FlowClient -> TokenManager -> ConcurrencyManager -> LoadBalancer -> GenerationHandler`

Then injects dependencies into routers:
- `src/api/routes.py`
- `src/api/admin.py`

Persistent state:
- SQLite database: `data/flow.db`
- Cache files: `tmp/`

Static admin frontend:
- `static/login.html`
- `static/manage.html`
