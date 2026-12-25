<div align="center">

# 🍅 Tomato Live

**Async food-delivery order dispatch and real-time tracking API.**

[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white)](https://www.python.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Redis](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)](https://redis.io)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-D71F00)](https://www.sqlalchemy.org)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Docs](https://img.shields.io/badge/API%20Docs-%2Fdocs-85EA2D)](http://localhost:8000/docs)

Built with **FastAPI**, **SQLAlchemy**, **PostgreSQL** and **Redis**.
The deployment target is Python 3.12+, PostgreSQL 16 and Redis 7.
The project is delivered in 35 reviewable stages; see the [delivery roadmap](ROADMAP.md).

</div>

## Live deployment

- Frontend: [Tomato Live](https://tomato-frontend-v1r1.onrender.com)
- Backend API: [Tomato API](https://tomato-api-gi88.onrender.com)

---

## 📚 Table of contents

- [Architecture](#-architecture)
- [Quickstart](#-quickstart)
- [Production setup](#-production-setup)
- [Tests](#-tests)
- [Local development helpers](#-local-development-helpers)
- [Environment](#-environment)
- [Tracking and dispatch invariants](#-tracking-and-dispatch-invariants)
- [API outline](#-api-outline)
- [35-stage delivery roadmap](ROADMAP.md)

---

## 🏗 Architecture

```mermaid
flowchart LR
  Client --> API[FastAPI API]
  API --> PG[(PostgreSQL)]
  API --> Redis[(Redis: GEO, queue, Pub/Sub, rate limits)]
  Redis --> Worker[Dispatch / expiry / offline worker]
  Worker --> PG
  Worker --> Rider
  Redis --> SSE[SSE tracking subscribers]
```
| Store | Holds |
|---|---|
| **PostgreSQL** | Orders, state transitions, idempotency records, webhook event deduplication, and audit events. |
| **Redis** | Ephemeral rider locations, dispatch jobs, rider assignments, and tracking messages. |

The worker is a separate service in Compose.
Set `RUN_EMBEDDED_WORKER=true` to run it in the API process for a single-service deployment.

### Repository layout

- `backend/` contains the FastAPI application, migrations, tests, and Python project configuration.
- `frontend/` contains the Vite application.
- `docker-compose.yml` at the repository root runs the local services.

---

## 🚀 Quickstart

```sh
cp backend/.env.example backend/.env
docker compose --env-file backend/.env up --build
```

- The local Compose API container applies database migrations before starting.
- The production Docker image does **not** run migrations at startup. Run this once from `backend/` as a release step before starting the API:

  ```sh
  alembic upgrade head
  ```

### Endpoints

| Service | URL |
|---|---|
| API | <http://localhost:8000> |
| OpenAPI docs | <http://localhost:8000/docs> |

### Frontend

The local frontend is the sandbox console. You can start it in two ways:

```sh
# With Docker Compose
docker compose --env-file backend/.env --profile frontend up --build
```

```sh
# Or with Vite
cd frontend && npm install && npm run dev
```

---

## 🌐 Production setup

### Render static site

To deploy the frontend as a Render Static Site:

1. Connect the GitHub repository and select the `main` branch.
2. Set the root directory to `frontend`.
3. Use `npm ci && npm run build` as the build command and `dist` as the publish directory.
4. Add `VITE_API_BASE_URL`, `VITE_SUPABASE_URL`, and `VITE_SUPABASE_ANON_KEY` as build-time environment variables.

`VITE_API_BASE_URL` must be the public HTTPS URL of the API, unless the frontend host is configured to proxy `/api` to the API service. The Supabase anon key is public; never add service-role or payment secrets to frontend variables. Update the API's `CORS_ORIGINS` to include the deployed frontend origin.

### Frontend image

The production frontend image builds static assets and serves them with unprivileged Nginx.

```sh
docker build -t tomato-live-frontend \
  --build-arg VITE_API_BASE_URL=https://api.example.com \
  --build-arg VITE_SUPABASE_URL=https://your-project.supabase.co \
  --build-arg VITE_SUPABASE_ANON_KEY=your-public-anon-key \
  ./frontend
```

For production builds, set `VITE_API_BASE_URL`, `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` at build time.
The frontend refuses production builds without those values.
Only HTTPS API URLs, or `/` for same-origin API routing, are accepted.

> [!WARNING]
> The Supabase anon key is public.
> Do **not** put Supabase service-role credentials, Razorpay secrets, or database credentials in frontend build variables.

### Backend environments

| | `APP_ENV=staging` | `APP_ENV=production` |
|---|---|---|
| Razorpay keys | Test credentials | Live keys (required) |
| PostgreSQL | Required | Required |
| Non-local Redis | Required | Required |
| Explicit HTTPS CORS origins | Required | Required |
| Rate limiting | Enabled | Enabled |
| Evaluation hooks / bypass | Disabled | Disabled |
| Interactive API documentation | Enabled | Disabled |

Configure the backend with `APP_ENV=staging` and Razorpay test credentials first.
`APP_ENV=production` requires live Razorpay keys.

The API listens on `PORT` when supplied by the hosting platform.
The API container defaults to `APP_ENV=production`; local Compose explicitly uses development settings.

### Supabase auth

- Set `SUPABASE_URL` to the project URL.
- The API validates Supabase access tokens against the project's JWKS.
- It requires the `authenticated` audience and the `app_metadata.tomato_role` claim.
- Assign `customer`, `restaurant`, `rider`, or `admin` using a trusted server-side Supabase Admin API process or auth hook.
- A role change takes effect after the user refreshes their token or signs in again.

> [!IMPORTANT]
> Never let users set this role in `user_metadata` or from the browser.

### Razorpay payments

Razorpay orders are created by the backend from database menu prices in INR.
The current amount is the menu subtotal; delivery fees, taxes, and discounts are not modeled yet.

| Setting | Value |
|---|---|
| Backend secrets | `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET` |
| Webhook URL | `/api/payments/webhook` |
| Subscribed events | `payment.captured`, `order.paid` |

The backend verifies the raw request body signature and deduplicates using `X-Razorpay-Event-Id`.
Only a verified webhook marks an order paid.

### First admin steps

After an admin user has the `admin` role claim, use the admin UI to add:

- restaurants,
- menu items,
- rider profiles.

Restaurant and rider IDs must be the corresponding Supabase user UUIDs.
Customers can then browse available menu items, place orders, and pay through Razorpay Checkout.
New signups must be assigned a server-managed application role before they can use the API.

---

## 🧪 Tests

Tests use an in-memory SQLite database for fast service-level verification.
PostgreSQL race-condition tests additionally require `POSTGRES_TEST_DATABASE_URL`.

```sh
cd backend
pip install -e '.[test]'
pytest
```

---

## 🛠 Local development helpers

In development, local evaluation tokens are enabled only when `ENABLE_EVAL_HOOKS=true`.
Staging and production use Supabase JWT verification.

The moving-rider/payment/dispatch simulator is:

```sh
cd backend && python scripts/simulate.py
```

> [!NOTE]
> For local webhook demonstrations only, `VITE_WEBHOOK_SECRET` may be set in `frontend/.env.local` and must match the backend `WEBHOOK_SECRET`.
> This legacy simulator is development-only; never use its secret as a production payment flow.

---

## ⚙️ Environment

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Async SQLAlchemy DSN; production uses `postgresql+asyncpg` |
| `REDIS_URL` | Redis connection URL |
| `APP_ENV` | `development`, `staging`, or `production`; non-development modes validate deployment settings |
| `SUPABASE_URL` | Supabase project URL used for JWKS token verification |
| `SUPABASE_JWT_AUDIENCE` | Expected JWT audience (default `authenticated`) |
| `RAZORPAY_KEY_ID` / `RAZORPAY_KEY_SECRET` | Backend credentials for creating INR payment orders |
| `RAZORPAY_WEBHOOK_SECRET` | Razorpay webhook HMAC secret |
| `JWT_SECRET` / `JWT_ALGORITHM` | Local development evaluation-token signing only |
| `WEBHOOK_SECRET` | Local development webhook simulator only |
| `OPENAI_API_KEY` / `GEMINI_API_KEY` | Optional support assistant provider credentials |
| `ENABLE_EVAL_HOOKS` | Enables `/api/eval/actors` |
| `RUN_EMBEDDED_WORKER` | Runs queue and sweeper loops inside the API |
| `CORS_ORIGINS` | Comma-separated browser origins allowed by the API |
| `RATE_LIMIT_ENABLED` | Enables Redis sliding-window request limits |
| `RATE_LIMIT_EVAL_BYPASS` | Bypasses rate limiting for eval routes |
| `RATE_LIMIT_DEFAULT`, `RATE_LIMIT_ORDERS`, `RATE_LIMIT_WEBHOOK`, `RATE_LIMIT_RIDERS` | Per-route window ceilings |
| `RATE_LIMIT_WINDOW_SECONDS` | Sliding-window duration in seconds |

---

## 🔄 Tracking and dispatch invariants

### Live tracking

`GET /api/orders/{id}/track` sends a `snapshot` immediately, then Redis Pub/Sub events (`location_update`, `status_update`, `eta_update`) and 15-second keepalive comments.
EventSource clients may pass their JWT as `?token=...`.

### Dispatch safety

- **No double assignment:** the order row is locked before rider and offer rows during acceptance, plus the partial unique index on accepted offers.
- **Rider capacity:** checked and incremented in that same transaction.
- **Offer expiry:** offers expire after 30 seconds; late acceptance returns `OFFER_EXPIRED` and requeues a still-unassigned ready order.
- **Recovery:** ready orders are indexed in Redis GEO and retried when a nearby rider reports a location.
- **Reconciliation:** the worker periodically reconciles ready, unassigned orders against PostgreSQL, so a lost Redis queue item is recovered after a worker restart or Redis interruption.
- **Duplicate dispatch:** an active offer prevents duplicate dispatch attempts.

### Location writes

Location writes go to Redis in a single pipeline (`GEOADD`, alive TTL, location hash and supply-cell counters) and do not write each heartbeat to PostgreSQL.
Active order ETA updates are published to the order tracking channel.

---

## 🔌 API outline

| Method | Route | Notes |
|---|---|---|
| `GET` | `/api/me` | Returns the verified Supabase user ID and server-managed role. |
| `POST` | `/api/orders` | Requires an `Idempotency-Key` and customer JWT. In staging/production, send menu item IDs and quantities; the server calculates the INR subtotal from its catalog. |
| `GET` | `/api/orders` | Returns orders visible to the authenticated role. |
| `GET` | `/api/restaurants`, `/api/restaurants/{id}/menu` | List restaurants and available items. |
| `POST` | `/api/admin/restaurants`, `/api/admin/restaurants/{id}/menu` | Create restaurants and menu items. |
| `PATCH` | `/api/admin/menu/{id}` | Manage restaurants and server-priced menus. |
| `POST` | `/api/admin/riders` | Provisions a rider profile for a Supabase user ID. |
| `POST` | `/api/orders/{id}/status` | Applies the explicit order state machine. |
| `POST` | `/api/riders/{id}/location`, `/offers`, `/offers/{offer_id}/accept` | Support rider operations. |
| `POST` | `/api/payments/orders` | Creates a Razorpay order for an authenticated customer's server-priced order. |
| `POST` | `/api/payments/webhook` | Verifies Razorpay raw-body HMAC signatures, deduplicates events, and checks the captured INR amount against the order. |
| `POST` | `/api/support/ask` | Returns live order facts and a persisted delay reason. |
| `GET` | `/api/zones/surge?lat=...&lng=...` | Returns local demand/supply estimates. |

### Error format

Every API error uses this shape:

```json
{
  "error": {
    "code": "...",
    "message": "...",
    "details": null
  }
}
```
