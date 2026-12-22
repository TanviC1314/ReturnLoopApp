# Architecture

> Status: placeholder. The full system architecture, database schema and API
> specification are Phase 2 deliverables and are not written yet. This file
> is created now so the structure exists; it will be filled in during Phase 2.

## Planned shape

- **Backend** (`backend/`): Python, FastAPI, PostgreSQL, Alembic migrations.
  Single REST API serving both the mobile app and the dashboard, with
  role-based access control (customer vs. manager).
- **Customer mobile app** (`mobile/`): React Native + Expo + TypeScript.
- **Manager dashboard** (`dashboard/`): React + TypeScript, responsive web.
- **AI assistant** (Phase 7): LLM with tool-calling into authorised,
  read-mostly backend operations. The assistant can classify, summarise and
  recommend, but any action that approves a refund, rejects a return, or
  changes a financial/inventory record requires explicit manager
  confirmation — the assistant never calls those endpoints unilaterally.

## To be defined in Phase 2

- Database entities and relationships (users, roles, purchases, return
  requests, refunds/exchanges, resale listings, audit log, AI
  interaction/suggestion records).
- API specification (OpenAPI), including auth endpoints and RBAC scopes.
- Sequence of a return request from submission through manager decision to
  refund/exchange/resale listing.
