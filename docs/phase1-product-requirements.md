# Phase 1 — Product Requirements, User Stories & Acceptance Criteria

Status: complete. This document is the Phase 1 deliverable. No application
code exists yet — this is requirements only, used to drive Phase 2
(architecture/schema/API) and later phases.

## 1. Product summary

ReturnLoop is a returns, exchanges and resale management platform connecting
**customers** (who bought a product and want to return, exchange, or track a
refund) with **store managers** (who review and action those requests, manage
inventory, and run the resale channel for returned stock). An AI assistant
supports both sides but never takes an irreversible or financial action on
its own.

## 2. Personas

| Persona | Summary | Primary surface |
|---|---|---|
| **Customer** | Has made one or more purchases and may want to return, exchange, track, or browse resale stock. No special technical knowledge assumed. May rely on a screen reader or other assistive tech. | Mobile app |
| **Store Manager** | Reviews and decides on return requests, assesses returned product condition, manages resale listings and inventory, and monitors return trends. Works at a desk most of the day. | Web dashboard |
| **AI Assistant** | Not a human persona, but an actor in the system. Answers questions, classifies, summarises and recommends. Cannot approve/reject returns or touch financial records. | Embedded in both surfaces |

## 3. Scope

**In scope for v1 (Phases 1–10 of this roadmap):**
- Customer registration/login, profile management, purchase history.
- Return/exchange request creation (reason, photo/receipt upload), tracking,
  refund/exchange status, push notifications.
- Resale product browsing for customers.
- Manager login, dashboard with return statistics, request review/approval
  workflow, condition assessment, inventory + resale listing management,
  customer communication, reports/analytics, audit history.
- AI assistant: policy Q&A, eligibility explanation, request summarisation,
  return-reason classification, condition-category recommendation (manager
  must approve), anomaly/pattern spotting for managers.
- Accessibility (WCAG-informed) across both apps.
- Automated testing, CI, Docker-based dev environment.

**Explicitly out of scope for v1** (candidates for a later phase, not to be
silently implemented early):
- Real payment processing / refund disbursement integration (refund status is
  tracked, but no actual money movement integration).
- Multi-tenant / multi-store-chain support (single store/org assumed).
- Customer-to-customer resale marketplace features (resale browsing is
  read-only for customers in v1; managers list and price items).
- Native push notification infrastructure beyond Expo's push service.

## 4. Non-functional requirements

- **Security:** role-based authorisation (customer vs. manager scopes),
  hashed credentials, JWT-based auth, input validation on every endpoint, no
  secrets in source control.
- **Auditability:** every manager decision (approve/reject/request-info,
  condition assessment, resale listing change) is recorded in an audit log
  with who/when/what.
- **Accessibility:** WCAG 2.1 AA-informed; screen reader support (VoiceOver/
  TalkBack), adjustable text size, high-contrast theme, keyboard navigation
  (dashboard), reduced-motion support, clear validation errors.
- **Data:** development/test data is clearly-labelled synthetic data; no real
  customer or payment data in this repository at any phase.
- **AI guardrails:** the AI assistant may call read/suggest-only backend
  tools. Any tool that would approve a refund, reject a return, or mutate a
  financial/inventory record requires a manager's explicit confirmation in
  the same session — the assistant is never granted an unsupervised path to
  those operations.

## 5. Epics, user stories & acceptance criteria

Story format: *As a `<persona>`, I want to `<action>`, so that `<benefit>`.*
Acceptance criteria use Given/When/Then.

### Epic A — Customer account & profile

**A1.** As a customer, I want to register an account, so that I can place
and manage returns.
- Given a new user submits a valid email and password, when they submit the
  registration form, then an account is created and they are logged in.
- Given a user submits an email that's already registered, when they submit,
  then they see a clear error and no duplicate account is created.

**A2.** As a customer, I want to log in and stay signed in, so that I don't
have to re-authenticate every time I open the app.
- Given valid credentials, when the customer logs in, then they receive a
  session (access + refresh token) and reach their home screen.
- Given an invalid password, when the customer attempts login, then they see
  a clear, generic error (no hint as to which field was wrong).

**A3.** As a customer, I want to view and edit my profile (name, contact
details, notification preferences), so that my information stays current.
- Given a logged-in customer changes their display name, when they save,
  then the change is persisted and reflected immediately in the UI.

### Epic B — Purchases, returns & exchanges

**B1.** As a customer, I want to see my purchase history, so that I can find
the item I want to return.
- Given a customer has prior purchases, when they open "My Purchases", then
  they see each purchase's product, date, price and order reference.

**B2.** As a customer, I want to view a product's detail and order
information, so that I can confirm it's the right item before requesting a
return.
- Given a customer taps a purchase, when the detail screen loads, then they
  see product name, image, price, purchase date, and order status.

**B3.** As a customer, I want to start a return or exchange request and pick
a reason from a defined list, so that the manager understands why.
- Given a customer selects a purchase and taps "Return/Exchange", when they
  choose a reason and submit, then a return request is created with status
  "Pending" and is visible to managers.
- Given a customer tries to submit without selecting a reason, when they tap
  submit, then they see an inline validation error and nothing is submitted.

**B4.** As a customer, I want to attach photos and/or a receipt to my return
request, so that the manager can assess the product's condition remotely.
- Given a customer is filling out a return request, when they attach up to
  N photos (and optionally a receipt image/PDF), then the files are uploaded
  and linked to the request before submission.
- Given an unsupported file type or oversized file, when the customer
  attempts to attach it, then they see a clear error and the attach is
  rejected client-side before any upload attempt.

**B5.** As a customer, I want to track the status of my return/exchange
request, so that I know what's happening without contacting support.
- Given a submitted request, when the customer opens "My Returns", then they
  see its current status (Pending / Approved / Rejected / Info Requested /
  Refunded / Exchanged) and a short history of status changes.

**B6.** As a customer, I want to be notified when my request's status
changes, so that I don't have to keep checking the app.
- Given a manager changes a request's status, when the change is saved, then
  the customer receives a push notification summarising the new status.

### Epic C — Resale browsing

**C1.** As a customer, I want to browse resale products (returned items the
store has listed for resale), so that I can find discounted items.
- Given the store has active resale listings, when a customer opens
  "Resale", then they see listed items with price, condition category, and
  photos.

### Epic D — Customer AI assistant

**D1.** As a customer, I want to ask the AI assistant about return policy
(e.g. "can I return this after 30 days?"), so that I get an answer without
waiting for a manager.
- Given a customer asks a policy question, when the assistant responds, then
  it answers using the store's actual return policy data (not a guess) and
  states any conditions/exceptions.

**D2.** As a customer, I want the assistant to tell me whether a specific
purchase is eligible for return, so that I know before I start the process.
- Given a customer asks about a specific purchase, when the assistant checks
  eligibility, then it calls a read-only backend tool (purchase + policy
  lookup) and gives a concrete yes/no with the reason, rather than a
  general answer.

### Epic E — Manager authentication & dashboard

**E1.** As a manager, I want to log in securely with a manager-scoped
account, so that I can access manager-only features.
- Given valid manager credentials, when they log in, then they reach the
  manager dashboard; a customer-scoped account cannot log into the
  dashboard.

**E2.** As a manager, I want a dashboard summarising return volume, pending
requests, and refund/resale value, so that I can gauge business health at a
glance.
- Given return data exists, when the manager opens the dashboard, then they
  see at-a-glance stats (e.g. total returns, pending count, total refund
  value, resale revenue) sourced from live data, not placeholders.

### Epic F — Return request management

**F1.** As a manager, I want to see a queue of pending return requests with
the customer's reason, photos and receipt, so that I can make an informed
decision.
- Given pending requests exist, when the manager opens the queue, then each
  entry shows customer, product, reason, submitted photos/receipt, and age.

**F2.** As a manager, I want to approve, reject, or request more information
on a return request, so that I can resolve it appropriately.
- Given a pending request, when the manager chooses "Approve" (optionally
  selecting refund or exchange) or "Reject" (with a reason) or "Request
  info" (with a message to the customer), then the request's status updates
  accordingly and the customer is notified.
- Given a manager attempts to approve a request with no refund/exchange
  choice made, when they submit, then they see a validation error.

**F3.** As a manager, I want to assess and record the returned product's
condition (e.g. new/resalable, damaged, defective), so that downstream
resale/inventory decisions use accurate data.
- Given an approved return has been physically received, when the manager
  records a condition category, then it's saved on the request and
  available to the resale workflow.
- Given the AI assistant has suggested a condition category from submitted
  photos, when the manager reviews the request, then the suggestion is shown
  as a suggestion only, and the manager must explicitly confirm or override
  it before it is saved as the recorded condition.

### Epic G — Inventory & resale

**G1.** As a manager, I want to manage inventory levels for products, so
that stock reflects returns and resale activity.
- Given a return is finalised as restocked, when the manager confirms, then
  the product's inventory count is incremented accordingly.

**G2.** As a manager, I want to list a returned item for resale with a price
and condition category, so that it can be sold instead of discarded.
- Given an assessed, resalable returned item, when the manager creates a
  resale listing with a price, then it appears in the customer-facing
  resale catalog as active.

### Epic H — Customer communication

**H1.** As a manager, I want to send a message to a customer about their
return request (e.g. requesting more info or explaining a rejection), so
that the customer understands the outcome.
- Given an open request, when the manager sends a message, then the
  customer sees it attached to that request and (where applicable) receives
  a push notification.

### Epic I — Reports, analytics & audit

**I1.** As a manager, I want reports on return reasons, volumes, and refund
value over time, so that I can identify trends.
- Given historical return data, when the manager opens Reports, then they
  can filter by date range and see breakdowns by reason, status and
  sales channel.

**I2.** As a manager, I want an audit history of manager actions on each
return request, so that decisions are traceable.
- Given a request has had status changes, when the manager opens its audit
  history, then they see each change with the acting manager, timestamp,
  and before/after state.

### Epic J — AI assistant for managers

**J1.** As a manager, I want the AI assistant to summarise a long or
complex return request, so that I can decide faster.
- Given a request with a long customer explanation and multiple photos,
  when the manager asks the assistant to summarise it, then the assistant
  produces a short summary grounded in that request's actual data.

**J2.** As a manager, I want the assistant to flag unusual return patterns
(e.g. a customer with an abnormally high return rate, or a spike in one
reason code), so that I can investigate.
- Given return data for a period, when the manager asks the assistant to
  check for anomalies, then it surfaces specific, data-backed observations
  (not vague generalities) and never auto-acts on them.

**J3 (guardrail).** As a manager, I want certainty that the AI assistant
cannot approve, reject, or refund on its own, so that financial/decision
authority stays with accountable staff.
- Given any assistant conversation, when the assistant determines a refund
  should be approved or a return rejected, then it can only *propose* that
  outcome; the actual state change happens only via the manager's own
  approve/reject action, never directly from the assistant's tool call.

### Epic K — Accessibility (cross-cutting; applies to every screen in A–J)

**K1.** As a customer or manager using a screen reader, I want every
interactive element to have a meaningful accessible label, so that I can use
the app non-visually.
- Given any screen, when tested with VoiceOver (mobile) or a screen reader
  (dashboard), then every button/input/status has a correct, non-generic
  label and logical focus order.

**K2.** As a customer, I want to increase text size and use a high-contrast
theme, so that I can read the app comfortably.
- Given the OS/app text-size or contrast setting is increased, when the app
  renders, then text scales (no truncation/overlap) and contrast meets
  WCAG AA.

**K3.** As a manager, I want to operate the entire dashboard by keyboard, so
that I'm not dependent on a mouse.
- Given the dashboard, when navigating via Tab/Shift+Tab/Enter/Space only,
  then every action reachable by mouse is also reachable and operable by
  keyboard, with a visible focus indicator.

**K4.** As a user with motion sensitivity, I want animations reduced, so
that the UI doesn't trigger discomfort.
- Given the OS "reduce motion" preference is on, when the app renders
  transitions, then non-essential animation is disabled or reduced.

**K5.** As any user, I want clear, specific error messages on forms, so that
I know exactly what to fix.
- Given a form validation failure, when it's shown, then the message names
  the specific field and the specific problem (not a generic "error
  occurred").

## 6. Dependencies & implementation milestones

**Phase ordering dependencies:**
- Phase 2 (architecture/schema/API) depends on the entities implied by the
  stories above (users/roles, purchases, return requests, attachments,
  messages, inventory, resale listings, audit log, AI interaction records).
- Phase 4 (backend) depends on Phase 2's schema and API spec.
- Phases 5–6 (mobile app, dashboard) depend on Phase 4's live API.
- Phase 7 (AI assistant) depends on Phase 4 exposing the specific read/
  suggest-only tool endpoints the assistant will call (policy lookup,
  eligibility check, summarisation input, condition-category suggestion,
  anomaly data query) — these are new, purpose-built endpoints, not generic
  database access.
- Phase 8 (accessibility) is implemented alongside Phases 5–6, then
  specifically tested as its own phase.
- Phase 9 (testing) runs incrementally per phase, with a consolidated pass
  at the end.
- Phase 10 (Docker/CI/CD/deployment docs) is last, once the stack is stable.

**Key external dependencies to account for in Phase 2:**
- PostgreSQL (data store).
- An LLM provider with tool-calling support (Phase 7).
- Expo push notification service (customer notifications).
- Object storage for return-request photo/receipt uploads (local disk in
  dev; pluggable for cloud storage later).

**Milestone checkpoints** (one per phase, each gated on user approval before
the next starts, per the agreed process):
1. Phase 1 — this document. ✅
2. Phase 2 — architecture, ER diagram, OpenAPI spec draft.
3. Phase 3 — navigation maps + key screen wireframes (customer + manager).
4. Phase 4 — backend skeleton: auth, core entities, migrations, first
   endpoints, tests.
5. Phase 5 — mobile app MVP against the real API.
6. Phase 6 — dashboard MVP against the real API.
7. Phase 7 — AI assistant wired to its dedicated tool endpoints.
8. Phase 8 — accessibility audit + fixes across both apps.
9. Phase 9 — consolidated test pass (unit/integration/E2E).
10. Phase 10 — Docker Compose, CI (GitHub Actions), deployment docs.

## 7. Assumptions & constraints

- Single store/organisation in v1 — no multi-tenant modelling yet.
- All development and test data is synthetic and clearly labelled as such;
  no real customer or payment data is introduced at any phase.
- No functionality described in later phases is implemented early, and
  nothing here is marked done until it is actually built and tested.
