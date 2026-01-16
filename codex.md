# Economy Simulator — Coding Agent Implementation Guide

This repo currently contains **design notes** (see `Economy Simulator Ideas/`). This file defines how a coding agent should implement the simulator as a real, interactive web app with a test-driven workflow.

## Product goal

Build a **toy, micro-founded economy simulator** that:
- Runs in **turns** (“ticks”) and can be stepped/auto-run.
- Lets you **interact in the browser** while developing (hot reload).
- Keeps core systems **swappable** (settlement, demand, supply), but delivers an MVP quickly.

## Non-goals (for MVP)

- Full general equilibrium, continuous-time solvers, or “perfect” market clearing everywhere.
- A full finance/government/geography system. Those are extensions (see `04-Parking-Lot.md`).

## Core constraints (must-haves)

- **Deterministic & replayable**: same config + same seed → same results.
- **Explicit accounting**: every transfer of money/goods is recorded; no hidden “magic”.
- **Stable dynamics**: price updates must not explode to ±∞ or go negative.
- **Test-driven**: tests first for engine + API; UI built first with mocks, then wired to backend.

## Model gaps you must pin down early (decisions, not “nice-to-haves”)

Your existing notes correctly identify these as pain points (`AI review.md`). The implementation MUST pick defaults:

1. **Turn timeline**: who moves when (firms vs households), and what info they observe.
2. **Price granularity**: one price per market vs firm-specific posted prices vs product SKU prices.
3. **When \(D \neq S\)**: rationing + unsold inventory + backlogs.
4. **Income generation**: exogenous income vs wages via labor market vs transfers/profits.
5. **Entry/exit rule**: what triggers it and what costs exist.

Write these decisions down in code as defaults (configurable later).

## Recommended MVP model (simple, explicit, extensible)

### Entities
- **Household**: cash balance, preferences, optional labor endowment (later).
- **Firm**: produces one output good (MVP), has inventory, sets price and production quantity (heuristic first).
- **Market**: one market per good; tracks prices, inventories, trades, and last-turn imbalance.
- **World**: contains all markets + agents + global config + RNG seed + time \(t\).

### State vs events
- **WorldState**: what exists “now” (cash, inventories, prices).
- **EventLog**: what happened (orders, trades, taxes, wage payments). This is key for debugging and UI inspection.

### Turn timeline (MVP default)

Within one tick:
1. **Firms post offers**: choose price \(p_t\) and planned supply \(s_t\) for their good(s).
2. **Households compute demand**: choose desired quantities \(d_t\) given posted prices and budget.
3. **Market clearing (with rationing)**:
   - If \(D > S\): allocate supply **pro-rata** (or configurable random lottery).
   - If \(S > D\): unsold inventory **carries** (or perishable spoilage configurable).
4. **Accounting**: execute trades, update cash/inventory, emit events.
5. **Price update**: update next tick prices using a stable rule (see below).
6. **Income update (MVP)**: apply exogenous income process (later replaced by labor market).
7. Increment time.

### Price update (stability requirements)

Avoid the naive linear update \(p_{t+1}=p_t+\lambda(D-S)\) unless you clip hard; it easily:
- Goes **negative**
- Diverges when units/scales change

Use a **multiplicative / log-price** adjustment with clipping:
- Let \(g = \text{clip}(\lambda \cdot (D-S)/\max(S,\epsilon),\ -g_{max},\ g_{max})\)
- Update \(p_{t+1} = \max(p_{min},\ p_t \cdot e^{g})\)

Keep \(\epsilon, g_{max}, p_{min}\) in config. Add tests that prices never go NaN/inf/negative.

### Demand models (MVP)
- Start with **Cobb-Douglas / CES** for continuous goods.
- If you implement discrete goods (cars), use **multinomial logit** with an “outside option”, then allocate remaining budget to continuous goods (as in `Gemini Summary - 12-19.md`).

### Supply models (MVP)
- Start with a heuristic “plan supply based on last demand” plus a capacity cap.
- Add micro-founded profit maximization later (CES + factor prices) once labor/capital are in scope.

## Architecture recommendation (so this stays sane)

Use a **monorepo** layout with a shared engine:

```
apps/
  web/        # React UI (Vite). Hot reload. UI tests + E2E.
  api/        # FastAPI backend. Exposes simulation sessions.
packages/
  engine/     # Pure simulation engine (no web). Deterministic. Most tests live here.
docs/         # Optional: decisions, ADRs, diagrams (later)
```

### Engine boundary

The engine should be a pure library:
- Inputs: `(state, config, actions, rng_seed)`
- Outputs: `(new_state, events)`

No HTTP, no DB, no globals. Determinism is enforced here.

### Backend role (FastAPI)

The API manages sessions and transport:
- `POST /api/sim/new` → create a simulation from config + seed
- `POST /api/sim/{id}/step` → advance one tick, return new state + events
- `POST /api/sim/{id}/run` → advance N ticks, return summary + last state
- `GET /api/sim/{id}/state` → current state
- `GET /api/sim/{id}/events?since=...` → incremental events
- (Optional) WebSocket `/api/sim/{id}/stream` → push state/events for “autoplay”

Backend tests should assert **schema stability** and **determinism** for a fixed seed.

### Frontend role (React)

UI components (MVP):
- **Controls**: step, autoplay, reset, seed/config editor (God Mode).
- **Charts**: price, inventory, “happiness/utility proxy”.
- **Inspectors**: event log, per-agent balances, per-market clearing.

## Required development workflow (UI → backend → wire → verify)

For each feature:

1. **Build the UI mock first**
   - Create screens/components using a **mock client** that returns fixture state/events.
   - Add UI tests (component tests) to lock expected behavior.
2. **Implement backend + engine**
   - Write failing tests for engine and API.
   - Implement minimal engine logic to satisfy tests.
3. **Wire UI to backend**
   - Replace mock client with real API client; keep types/schemas aligned.
4. **Verify end-to-end**
   - Add/extend Playwright tests that run the UI against the real backend.

## Testing strategy (what “test-driven” means here)

- **Engine (highest priority)**:
  - Unit tests for each mechanism (demand, clearing, price update).
  - Property/invariant tests:
    - No negative inventories or cash unless explicitly allowed
    - No NaN/Inf prices
    - Trades conserve goods; money flows balance (double-entry check)
    - Determinism: same seed/config ⇒ same event log hash
- **API**:
  - Contract tests: request/response schemas, error cases
  - “Golden” tests: known config/seed produces expected summary metrics
- **UI**:
  - Component tests for controls and render logic
  - E2E tests: step + autoplay + config tweaks update charts consistently

## Local dev loop (must be fast)

The implementation MUST support:
- `web` hot reload
- `api` reload on code changes
- One command to run both, so you can keep the browser open while iterating

When the codebase exists, provide a single `make dev` (or equivalent) that starts both services.

## MVP acceptance criteria

The MVP is “done” when:
- You can open the UI in a browser and **step/autoplay** a simulation.
- You can tweak **at least two** parameters (e.g., \(\lambda\), technology \(A\), substitution \(\rho\)) and see the effect.
- The engine is deterministic under seed.
- Tests cover the price update stability and market clearing invariants.

