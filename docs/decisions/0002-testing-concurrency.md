# 0002: Test concurrency against real PostgreSQL

**Status:** Accepted (2026-11-30) · **Roadmap:** Phases 5 and 12

## Problem

The `db_session` and `client` fixtures run everything on one connection inside a transaction that is rolled back. That isolates ordinary tests, but a row lock only blocks *other* transactions, so these fixtures cannot reproduce contention. Sending two requests at once also does not guarantee that they overlap where it matters.

## Decision

1. **Separate sessions.** Concurrency tests use sessions that really commit. A `concurrent_client` fixture (`httpx.AsyncClient` with `ASGITransport`) gives each request its own session. The original fixtures are unchanged.
2. **A time window for "still blocked".** To show that something has not happened, first confirm that the other transaction is about to ask for the lock, then require that it has not received it within 0.5 seconds.
3. **A pause that gives up.** The overselling test pauses each request after its inventory read, waiting up to 0.5 seconds for the other one.
4. **Cleanup in `finally`.** Release locks first, then delete test data, child rows before the rows they reference.
5. **See every important test fail.** Break the behaviour on purpose and confirm that the test goes red.

## Why

- Checking "B has no lock" immediately passes even without a lock, because B has had no turn to run. `asyncio` switches tasks only at `await` points. An early version of the lock test had this flaw.
- A strict barrier would trap the *correct* code: request A would wait in the test for B to read, while B waits in PostgreSQL for A's lock. PostgreSQL cannot detect this as a deadlock, because A's wait is outside the database. The timeout lets A continue.
- A `DELETE` run while another transaction still holds the row lock would wait for it, which is why locks are released before cleanup.
- Stock alone is not enough evidence. With the bug, both requests calculate `1 - 1 = 0`, so the test also checks the responses and the number of order items.

## Trade-offs and limitations

- **Timing windows can pass falsely** on a very slow machine, if the second transaction is delayed past the window for reasons unrelated to the lock. Polling `pg_stat_activity` for a lock wait would be more deterministic.
- The overselling test depends on the endpoint reading `Inventory` through `session.execute`.
- These tests are slower, commit real data, and need careful cleanup. A crash that skips cleanup can leave rows that break later tests.
- Parallel test runs would need isolation, such as a database per worker.

## Verification

| Test | Broken on purpose | Result |
| --- | --- | --- |
| Advisory lock | First transaction releases at once, or second skips the lock | Failed |
| Row lock | `.with_for_update()` removed | Failed: `DID NOT RAISE` |
| Row lock | First transaction does not update the stock | Failed: `assert 5 == 3` |
| Separate sessions | Both requests share one session | Failed: concurrent operations not permitted |
| Overselling | Endpoint lock removed | Failed: `[201, 201]` |

## Interview version

> My concurrency tests give each request its own committing session. To reproduce overselling, I pause both requests after they read the stock. The pause has a timeout, because a correct row lock stops the second read until the first transaction finishes.
