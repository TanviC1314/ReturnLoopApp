# Contributing to ReturnLoop

## Project status

ReturnLoop is being built in explicit phases (see
[`docs/roadmap.md`](docs/roadmap.md)). Each phase is implemented, tested and
documented before moving to the next — please don't jump ahead of the current
phase in a PR without discussion.

## Branching

- `main` is always deployable/buildable at the latest completed phase.
- Create a feature branch per change: `phase-<n>-<short-description>` or
  `feature/<short-description>` for work after the initial phases.
- Open a pull request into `main`; avoid pushing directly to `main` once
  branch protection is enabled (Phase 10).

## Commit messages

Use short, descriptive, imperative-mood commit messages (e.g.
`Add return request schema and migration`). Reference the phase or feature
when useful.

## Before opening a PR

- Run the relevant test suite for the part of the codebase you touched:
  - `backend/`: `pytest` (once the backend exists)
  - `dashboard/`: `npm test` / `npm run build`
  - `mobile/`: `npm test`
- Update the relevant README/docs if behaviour, setup steps, or the API
  surface changed.
- Do not commit `.env`, secrets, API keys, or real customer data. Sample data
  used for development must be clearly synthetic.

## Code style

- Backend: Python, type-hinted, formatted with `black`/`ruff` (configured in
  Phase 4).
- Dashboard/mobile: TypeScript, formatted with Prettier/ESLint (configured in
  Phase 5/6).

## Accessibility

Accessibility is not a follow-up task — changes to customer- or
manager-facing UI should consider screen reader labels, contrast, focus order
and keyboard navigation as part of the same PR, not a later cleanup pass.
