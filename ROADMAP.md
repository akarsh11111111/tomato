# Tomato Live delivery roadmap

The project is organized as 35 incremental stages. Each stage corresponds to a
focused commit; together they deliver the current application, its deployment
assets, and its verification workflow.

## Backend foundation

- [x] **Stage 01 — Repository foundation:** package metadata, ignore rules, and source layout.
- [x] **Stage 02 — Runtime configuration:** environment settings and production validation.
- [x] **Stage 03 — API contracts:** request/response schemas and consistent error responses.
- [x] **Stage 04 — Domain persistence:** relational models, constraints, and operational events.
- [x] **Stage 05 — Database sessions:** asynchronous SQLAlchemy engine and session dependency.
- [x] **Stage 06 — Authentication:** signed access tokens, Supabase verification, and role checks.
- [x] **Stage 07 — Identity endpoint:** authenticated current-user API.
- [x] **Stage 08 — Restaurant catalog:** public browsing and administrator catalog management.
- [x] **Stage 09 — Order creation:** server-priced items, idempotency, and order audit events.
- [x] **Stage 10 — Order lifecycle:** role-scoped order access and validated status transitions.

## Delivery operations

- [x] **Stage 11 — Rider location:** Redis-backed location, liveness, and nearby-order indexing.
- [x] **Stage 12 — Rider API:** authenticated location updates and dispatch offer operations.
- [x] **Stage 13 — Dispatch engine:** offer assignment, capacity enforcement, expiry, and recovery.
- [x] **Stage 14 — Live tracking:** ETA calculation and Server-Sent Events updates.
- [x] **Stage 15 — Payment services:** provider order creation and webhook verification.
- [x] **Stage 16 — Payment API:** Razorpay checkout orders and signed webhook processing.
- [x] **Stage 17 — Support services:** order context, delay classification, and persisted support facts.
- [x] **Stage 18 — Support API:** authenticated customer order assistance.
- [x] **Stage 19 — Demand and supply:** geohash aggregation and bounded surge estimates.
- [x] **Stage 20 — Zone API:** delivery-area surge snapshots.
- [x] **Stage 21 — Evaluation tools:** controlled actor provisioning for local evaluation.
- [x] **Stage 22 — API application:** middleware, route composition, and health endpoint.
- [x] **Stage 23 — Worker runtime:** migration-aware API startup and standalone background worker.
- [x] **Stage 24 — Initial database migration:** versioned core schema and migration environment.
- [x] **Stage 25 — Catalog and payment migration:** menu pricing and provider payment references.

## Verification and frontend

- [x] **Stage 26 — Service test foundation:** asynchronous database fixtures and domain behavior tests.
- [x] **Stage 27 — API contract tests:** authentication, authorization, and catalog coverage.
- [x] **Stage 28 — Configuration tests:** deployment validation and browser CORS behavior.
- [x] **Stage 29 — Concurrency tests:** PostgreSQL rider capacity and single-assignment races.
- [x] **Stage 30 — Local simulator:** repeatable order, payment, dispatch, and location exercise.
- [x] **Stage 31 — Frontend integration:** typed API client and Supabase authentication.
- [x] **Stage 32 — Customer experience:** application shell and food-delivery workflows.
- [x] **Stage 33 — Live delivery experience:** rider map, production interface, and order tracking.
- [x] **Stage 34 — Container deployment:** API and frontend images, Nginx, and Compose services.
- [x] **Stage 35 — Release readiness:** CI checks, setup guidance, and this delivery roadmap.

## Verification

The continuous integration workflow runs the Python test suite and the production
frontend build. PostgreSQL-specific race tests run when
`POSTGRES_TEST_DATABASE_URL` is configured; they are skipped otherwise.
