# Economy Simulator — Claude Code Instructions

These instructions apply whenever Claude is making changes in this repo.

## Read-first context

- Primary implementation guide: `codex.md`
- Design notes and brainstorming: `Economy Simulator Ideas/`
  - `02-Design/Core/Project Overview.md`
  - `02-Design/Core/AI review.md`
  - `05-Archive/Gemini Summary - 12-19.md`

## Hard requirements

- **Test-driven**: write a failing test before implementing logic (engine + API). UI changes must include component tests where feasible.
- **UI-first workflow**: build UI mock (fixtures + mocked API) → implement backend/engine → wire UI → verify E2E.
- **Determinism**: simulation must be fully reproducible via `(config, seed)`.
- **Explicit market clearing**: define rationing and inventory rules; do not hand-wave demand≠supply.
- **Stability**: price update must be bounded/clipped; prices must never go negative/NaN/Inf.

## Codebase architecture expectations

Implement as three layers (even if initially minimal):

1. `packages/engine/`: pure sim engine (no HTTP, no UI)
2. `apps/api/`: FastAPI service for simulation sessions
3. `apps/web/`: React UI (Vite) for interactive visualization + control

## Definition of done (per feature)

- Tests added and passing (engine/API/UI as relevant)
- Feature is reachable and usable in the browser dev server
- Updated docs/config examples if new concepts are introduced
- No silent behavior changes (log important model decisions in code/config)

## Preferred implementation choices (defaults; can be changed if justified)

- Backend: Python + FastAPI
- Engine: Python (pure functions) with clear data models; seedable RNG
- Frontend: React + Vite
- Charts: Recharts (or similarly lightweight)
- E2E: Playwright

