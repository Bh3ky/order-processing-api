# 0003: Test rollback after writes reach the database

**Status:** Proposed. Discussed and tried outside the codebase; not yet added. · **Tracks:** ISS-006 · **Roadmap:** Phases 4 and 12

## Problem

The existing "no partial order" tests fail validation before anything is written, so there is nothing to roll back.

## Proposed decision

Give the request its own session and replace `commit` on that session with a function that flushes, records the stock inside the transaction, and then raises. Afterwards, check from a new session that the stock is unchanged and no order items exist.

## Why

- **Flush before failing**, so the writes have reached PostgreSQL. SQLAlchemy would also autoflush before the stock query, but an explicit flush does not depend on that side effect.
- **Check inside the transaction** that the stock was deducted, to prove there was something to undo.
- **Check from a new session**, because a transaction sees its own uncommitted writes. This shows nothing was committed; on its own it does not show that the rollback has finished.
- **Do not use the `client` fixture.** Its override shares a session and does not close it per request.
- **Cleanup must handle broken code.** If a commit slips through, the committed order has to be deleted too. The first draft missed this.

## Trade-offs and limitations

The test's session override imitates `get_db_session` and does not run it, so a change to the real function's transaction handling could go unnoticed.

## Verification so far

A draft run outside the codebase passed. With a real commit in place of the flush, it failed with `assert 2 == 5`.
