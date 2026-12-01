# 0001: Lock inventory rows during order creation

**Status:** Accepted (2026-11-30) · **Issue:** #10 · **Roadmap:** Phase 5

## Problem

Order creation read the stock, checked it in Python, subtracted, and wrote the result back. Two requests for the last unit could both read 1 and both write 0, creating two orders for one unit. The `quantity_available >= 0` constraint cannot catch this, because neither write is negative.

## Decision

Read the requested inventory rows with `SELECT ... FOR UPDATE` (`.with_for_update()`), and keep one transaction open through validation, deduction, and order creation.

## Why

- **The lock must be taken by the read.** Locking after the stock check would leave the decision based on a value another request could already be changing.
- **Commit releases the lock** on success. A flush does not, because the transaction stays open.
- **A `409` releases it too.** The request raises before committing, the session dependency closes the session, and the unfinished transaction is rolled back.
- **READ COMMITTED (the PostgreSQL default) gives the waiting request fresh data.** Once the first transaction commits, the second reads the new committed row. This relies on that request not having loaded the same inventory object earlier in its session; if it had, we would need to make sure SQLAlchemy refreshed it.

## Alternatives discussed

| Option | Outcome |
| --- | --- |
| Check the stock without locking | Rejected: this is the bug |
| REPEATABLE READ isolation | Not chosen: a conflicting row raises a serialization error, which needs retry handling |
| `NOWAIT` or `SKIP LOCKED` | Out of scope for issue #10 |
| Redis or distributed locks | Out of scope for issue #10 |

## Trade-offs and limitations

- Orders for the same product wait for each other on its inventory row, which costs throughput on popular products.
- Rows for other products are expected to stay independent. This is not yet tested.
- **Lock ordering is not settled.** Orders containing several products could deadlock if they lock the same rows in different orders. This is the next design discussion. Deadlock retry handling is out of scope for issue #10.

## Verification

- `test_concurrent_orders_cannot_oversell_last_unit` failed before the change with `[201, 201]` and passes after it with one `201` and one `409`.
- With the lock temporarily removed, the test failed again.
- The full suite (24 tests) passed in 20 consecutive runs.

## Interview version

> I locked the inventory rows as I read them and kept the transaction open through validation, deduction, and order creation. A competing order waits, then checks the committed stock. The trade-off is contention on popular products.
