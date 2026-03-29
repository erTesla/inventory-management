# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Factory Inventory Management System Demo - Full-stack application with Vue 3 frontend, Python FastAPI backend, and in-memory mock data (no database). Built for a Claude Code workshop.

## Critical Tool Usage Rules

### Subagents
- **vue-expert**: Use for Vue 3 frontend features, UI components, styling, and client-side functionality
  - **MANDATORY: ANY time you need to create or significantly modify a .vue file, you MUST delegate to vue-expert**
- **code-reviewer**: Use after writing significant code to review quality and best practices
- **Explore**: Use for understanding codebase structure or searching for patterns
- **general-purpose**: Use for complex multi-step tasks or when other agents don't fit

### Skills
- **backend-api-test** skill: Use when writing or modifying tests in `tests/backend/` directory

### MCP Tools
- **ALWAYS use GitHub MCP tools** (`mcp__github__*`) for ALL GitHub operations
  - Exception: Local branches only - use `git checkout -b` instead of `mcp__github__create_branch`
- **ALWAYS use Playwright MCP tools** (`mcp__playwright__*`) for browser testing
  - Frontend: `http://localhost:3000` | API: `http://localhost:8001`

## Commands

```bash
# Start both servers (macOS/Linux only)
./scripts/start.sh
./scripts/stop.sh

# Backend (from repo root)
cd server && uv run python main.py              # Starts on :8001

# Frontend (from repo root)
cd client && npm install && npm run dev          # Starts on :3000

# Production build
cd client && npm run build                       # Output: client/dist/

# Tests (from repo root)
cd tests && uv run pytest backend/ -v            # All backend tests
cd tests && uv run pytest backend/test_inventory.py -v          # Single test file
cd tests && uv run pytest backend/test_inventory.py::test_name -v  # Single test

# API docs (interactive)
# http://localhost:8001/docs
```

Windows: Shell scripts in `scripts/` are macOS/Linux only. Use manual startup commands above, each in a separate terminal.

## Stack
- **Frontend**: Vue 3 + Composition API + Vite (port 3000), vue-router for navigation
- **Backend**: Python 3.11+ FastAPI (port 8001), Pydantic v2 for validation
- **Data**: JSON files in `server/data/` loaded at startup via `server/mock_data.py` (in-memory, no persistence)
- **Tests**: pytest + FastAPI TestClient + httpx (in `tests/backend/`)

## Architecture

### Data Flow
Vue filters (composable) → `client/src/api.js` (axios) → FastAPI query params → In-memory filtering (`apply_filters`/`filter_by_month`) → Pydantic model validation → JSON response → Vue computed properties

### Filter System
4 global filters managed by `client/src/composables/useFilters.js` (singleton pattern with module-level refs):
- Time Period (`month` param) - supports direct month (2025-01) and quarters (Q1-2025)
- Warehouse (`warehouse` param)
- Category (`category` param)
- Order Status (`status` param)

All filters use `'all'` as default/unfiltered value. Inventory endpoint does NOT support month filter (no time dimension).

### Routing
Defined in `client/src/main.js`: `/` (Dashboard), `/inventory`, `/orders`, `/demand`, `/spending`, `/reports`

### Reactivity Pattern
Raw API data stored in `ref()`, derived/displayed data in `computed()`. Filters are shared across views via the composable (module-level state acts as singleton).

## API Endpoints
- `GET /api/inventory` - Filters: warehouse, category
- `GET /api/inventory/{id}` - Single item
- `GET /api/orders` - Filters: warehouse, category, status, month
- `GET /api/orders/{id}` - Single order
- `GET /api/dashboard/summary` - All filters
- `GET /api/demand`, `/api/backlog` - No filters
- `GET /api/spending/summary`, `/monthly`, `/categories`, `/transactions` - Spending data
- `GET /api/purchase-orders` - Purchase orders

## Common Issues
1. Use unique keys in v-for (use `sku`, `id`, `month` - never array index)
2. Validate dates before `.getMonth()` calls
3. Update Pydantic models in `server/main.py` when changing JSON data structure
4. Revenue goals: $800K/month single, $9.6M YTD all months
5. Backend quarter mapping is hardcoded to 2025 in `QUARTER_MAP`
6. Test fixtures in `tests/backend/conftest.py` provide `client` and sample data objects

## File Locations
- Views: `client/src/views/*.vue`
- Components: `client/src/components/*.vue`
- Composables: `client/src/composables/` (useFilters, useAuth, useI18n)
- API Client: `client/src/api.js`
- Backend: `server/main.py` (endpoints + models), `server/mock_data.py` (data loading)
- Data: `server/data/*.json`
- Tests: `tests/backend/` (conftest.py has shared fixtures)
- Global Styles: `client/src/App.vue`

## Code Guidelines
- Always document non-obvious logic changes with comments

## Design System
- Colors: Slate/gray palette (#0f172a, #64748b, #e2e8f0)
- Status colors: green/blue/yellow/red
- Charts: Custom SVG, CSS Grid for layouts
- No emojis in UI
