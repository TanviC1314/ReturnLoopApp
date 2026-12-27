# ReturnLoop

AI-powered returns, exchanges and resale management platform.

ReturnLoop connects **customers** and **store managers** through two role-based
experiences that share one backend and one data model:

- A **customer mobile app** for requesting returns/exchanges, tracking refunds,
  and browsing resale inventory.
- A **manager dashboard** for reviewing and actioning return requests, managing
  inventory and resale listings, and monitoring return trends.

An AI assistant supports both sides (policy questions, return-reason
classification, request summarisation, condition-category suggestions, and
anomaly spotting for managers) but never approves refunds, rejects returns, or
changes financial records on its own — every money- or inventory-affecting
action requires a human decision from an authorised manager.

> **Status:** Phase 1 (product requirements, user stories & acceptance
> criteria) is complete — see
> [`docs/phase1-product-requirements.md`](docs/phase1-product-requirements.md).
> No application code has been written yet. See
> [`docs/roadmap.md`](docs/roadmap.md) for the phased build plan and current
> progress.

## Why a separate repository

This project explores the same "returns management" problem space as
[ReturnLoop (the original Java/Spring Boot + React web app)](https://github.com/TanviC1314/ReturnLoop),
but with a different architecture — a native mobile customer app, a dedicated
manager web dashboard, a Python/FastAPI backend, and an AI assistant layer.
The two are independent, unrelated codebases; nothing is shared between them.

## Architecture

Three connected applications:

| App | Stack | Purpose |
|---|---|---|
| `mobile/` | React Native + Expo + TypeScript | Customer-facing mobile app |
| `dashboard/` | React + TypeScript | Manager-facing web dashboard |
| `backend/` | Python + FastAPI + PostgreSQL | Shared REST API, auth, business logic, AI integration |

All three talk to the same backend over a versioned JSON REST API, documented
with OpenAPI. See [`docs/architecture.md`](docs/architecture.md) for the full
system design, data model and API shape once Phase 2 is complete.

## Repository layout

```
ReturnLoop-App/
├── backend/          Python/FastAPI service, PostgreSQL migrations, AI integration
├── dashboard/        React + TypeScript manager web dashboard
├── mobile/           React Native + Expo customer mobile app
├── docs/             Architecture, requirements, roadmap, ADRs
├── .github/          CI workflows (added in Phase 10)
├── docker-compose.yml  Local dev environment (added once backend exists)
├── .env.example
└── CONTRIBUTING.md
```

## Development process

This project is being built in explicit, reviewable phases rather than all at
once — see [`docs/roadmap.md`](docs/roadmap.md):

1. Product requirements, user stories & acceptance criteria
2. System architecture, database schema & API specification
3. UI/UX design & navigation (customer + manager)
4. Backend implementation & authentication
5. Customer mobile application
6. Manager dashboard
7. AI assistant & integrations
8. Accessibility implementation & testing
9. Unit, integration & end-to-end testing
10. Docker, CI/CD, deployment & documentation

Each phase is implemented, tested and documented before the next begins.

## Data

Development and testing use realistic, clearly-labelled **synthetic** sample
data (no real customer, payment or personal data). Seed data generation is
documented in `backend/README.md` once the backend exists.

## Getting started

No runnable code exists yet. Setup instructions for each app
(`backend/README.md`, `dashboard/README.md`, `mobile/README.md`) will be added
as each is implemented.

## License

TBD.
