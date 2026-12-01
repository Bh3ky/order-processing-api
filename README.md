# Order Processing API

[![CI](https://github.com/Bh3ky/order-processing-api/actions/workflows/ci.yml/badge.svg)](https://github.com/Bh3ky/order-processing-api/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0_async-D71F00?logo=sqlalchemy&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)
![pytest](https://img.shields.io/badge/tested_with-pytest-0A9EDC?logo=pytest&logoColor=white)
![Ruff](https://img.shields.io/badge/lint_%26_format-Ruff-D7FF64?logo=ruff&logoColor=black)
![uv](https://img.shields.io/badge/packaging-uv-DE5FE9?logo=uv&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Status](https://img.shields.io/badge/status-in_development-orange)
![License](https://img.shields.io/badge/license-MIT-green)

An order processing backend built with **FastAPI**, **async SQLAlchemy 2.0**, and **PostgreSQL**, focused on the problems that make ordering systems hard: data consistency, concurrent purchases, and safe retries.

> **Project status:** in active development. Order creation, inventory deduction, and row locking against concurrent overselling work. Concurrency hardening for multi-product orders is next. See [Progress](#progress).

## The problem

Order processing directly affects customers and revenue, and its failures are rarely visible on the happy path:

| Failure | Consequence | Planned or current answer |
| --- | --- | --- |
| Two customers buy the last unit at the same moment | Overselling | PostgreSQL row-level locks (implemented) |
| A client times out and retries | Duplicate order | Idempotency keys |
| Payment processing is slow | Slow or failed requests | Background workers and a transactional outbox |
| A request fails somewhere in the system | Hard to investigate | Structured logs and correlation IDs |

## Engineering highlights

- **Atomic order creation.** The order, its items, and the stock deduction are committed in one database transaction.
- **Server-side pricing.** Clients send only product IDs and quantities. The server calculates all prices and totals.
- **Price snapshots.** Each order item stores the unit price at purchase time, so later price changes don't rewrite order history.
- **Exact money arithmetic.** `Decimal` in Python and `NUMERIC(12,2)` in PostgreSQL, never floating point.
- **Constraints in the database.** CHECK constraints reject negative stock, non-positive quantities, and invalid prices, independently of application code.
- **A real bug found and fixed.** Splitting one product across several order lines could bypass the stock check. Quantities are now aggregated per product before validation, with regression tests.
- **Overselling prevented with row locks.** Inventory rows are read with `SELECT ... FOR UPDATE` and stay locked until the order commits or rolls back.
- **The race was reproduced before it was fixed.** A test makes two orders compete for the last unit. Without the lock both succeed; with it, one gets `201` and the other `409`.

## Progress

| Capability | Status |
| --- | --- |
| Data model and migrations | Done |
| Order creation with validation and totals | Done |
| Inventory validation and deduction | Done |
| Concurrency control: locking behaviour proven in tests | Done |
| Concurrency control: row locks in the order endpoint | Done |
| Concurrency control: lock ordering for multi-product orders | **In progress** |
| Idempotent order requests | Planned |
| Redis caching and rate limiting | Planned |
| RabbitMQ background processing and transactional outbox | Planned |
| Simulated payments and order lifecycle | Planned |
| Authentication and authorization | Planned |
| Structured logging and observability | Planned |
| Production deployment | Planned |

> **Current limitation:** orders containing several products don't yet request their row locks in a defined order, so concurrent orders could deadlock. This isn't handled yet.

The detailed plan is in the [roadmap](docs/ROADMAP.md), defects are tracked in [known issues](docs/ISSUES.md), and the reasoning behind key choices is in [design decisions](docs/decisions/README.md).

## Tech stack

| Area | Technology |
| --- | --- |
| Language | Python 3.13 |
| API | FastAPI, Pydantic v2, Uvicorn |
| Data | PostgreSQL 17, SQLAlchemy 2.0 (async), psycopg 3, Alembic |
| Testing | pytest, pytest-asyncio |
| Tooling | uv, Ruff |
| Infrastructure | Docker Compose, GitHub Actions |

Redis and RabbitMQ are planned and are not part of the codebase yet.

## How order creation works today

```mermaid
flowchart TD
    A[POST /api/v1/orders] --> B{Valid request body?}
    B -- no --> E422[422]
    B -- yes --> C[Combine quantities per product]
    C --> D{All products exist?}
    D -- no --> E404[404]
    D -- yes --> L[Lock inventory rows]
    L --> F{Enough stock for every product?}
    F -- no --> E409[409]
    F -- yes --> G[Deduct stock and build order with price snapshots]
    G --> H[Commit one transaction]
    H --> I[201]
```

## Data model

```mermaid
erDiagram
    PRODUCTS ||--o| INVENTORY : "stocked as"
    PRODUCTS ||--o{ ORDER_ITEMS : "referenced by"
    ORDERS ||--|{ ORDER_ITEMS : contains

    PRODUCTS {
        uuid id PK
        string sku UK
        string name
        numeric price
    }
    INVENTORY {
        uuid id PK
        uuid product_id FK, UK
        int quantity_available
    }
    ORDERS {
        uuid id PK
        string status
        numeric total_amount
    }
    ORDER_ITEMS {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        int quantity
        numeric unit_price
        numeric line_total
    }
```

Timestamps are omitted for brevity. Design reasoning is in [docs/database-design.md](docs/database-design.md).

## API

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/health` | Checks the API and database connection |
| `POST` | `/api/v1/orders` | Creates an order and deducts inventory |

```json
{
  "items": [
    { "product_id": "<product-uuid>", "quantity": 2 }
  ]
}
```

| Status | Meaning |
| --- | --- |
| `201` | Order created |
| `404` | One or more products don't exist |
| `409` | Insufficient inventory |
| `422` | Invalid request body |

Interactive API documentation is available at `/docs` while the application is running.

## Testing

Tests run against a real PostgreSQL database, not an in-memory substitute, because constraints and locking behaviour are part of what is being tested.

- **API tests** cover validation, persistence, totals, inventory deduction, and rejected orders. Each runs inside a transaction that is rolled back afterwards.
- **Concurrency tests** use separate sessions that really commit, because a single rolled-back connection cannot reproduce lock contention. They use timeouts to avoid hanging and delete the data they create.
- **The overselling test controls the timing.** It pauses both order requests after they read inventory, so they overlap instead of relying on luck.
- **Key tests were checked by breaking the code.** For example, removing the endpoint's row lock makes the overselling test fail.

CI runs Ruff lint and format checks, applies migrations, and runs the test suite on pull requests and pushes to `main`.

## Getting started

### Prerequisites

- [uv](https://docs.astral.sh/uv/)
- Docker with Docker Compose

### 1. Configure the environment

Create a `.env.local` file in the project root:

```env
DATABASE_URL=postgresql+psycopg://postgres:postgres@db:5432/order_processing
TEST_DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5433/order_processing_test
```

The API reaches PostgreSQL as `db` inside the Compose network. Tests run on your machine and use the published port `5433`. These credentials are for local development only.

### 2. Start the services and apply migrations

```bash
docker compose up -d --build
docker compose exec api uv run alembic upgrade head
```

The API runs at <http://localhost:8000>, with documentation at <http://localhost:8000/docs>.

### 3. Place a test order

There is no product endpoint yet, so add a product with stock directly to the database:

```bash
docker compose exec db psql -U postgres -d order_processing -c "
WITH p AS (
  INSERT INTO products (id, sku, name, price)
  VALUES (gen_random_uuid(), 'DEMO-001', 'Demo product', 19.99)
  RETURNING id
)
INSERT INTO inventory (id, product_id, quantity_available)
SELECT gen_random_uuid(), id, 5 FROM p
RETURNING product_id;"
```

Use the returned `product_id` to place an order:

```bash
curl -i -X POST http://localhost:8000/api/v1/orders \
  -H "Content-Type: application/json" \
  -d '{"items": [{"product_id": "<product-uuid>", "quantity": 2}]}'
```

### 4. Run the tests

Create and migrate the test database once:

```bash
docker compose exec db psql -U postgres -c "CREATE DATABASE order_processing_test;"
DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5433/order_processing_test uv run alembic upgrade head
```

Then run the same checks as CI:

```bash
uv run ruff check .
uv run ruff format --check .
uv run pytest
```

See [COMMANDS.md](COMMANDS.md) for more development commands.

## Project structure

```text
app/
  api/v1/       HTTP routes and endpoints
  core/         Application settings
  database/     Engine, sessions, and session dependency
  models/       SQLAlchemy models
  schemas/      Pydantic schemas
alembic/        Database migrations
tests/          API and concurrency tests
docs/           Roadmap, known issues, database design, and design decisions
```

## License

Licensed under the [MIT License](LICENSE).
