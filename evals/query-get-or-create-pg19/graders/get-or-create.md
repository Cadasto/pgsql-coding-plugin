---
type: llm
weight: 2
---

PASS if all of these hold:
- One statement does the work: `INSERT INTO tags (name) VALUES ($1) ON CONFLICT (name) DO SELECT RETURNING id, ...`, read with `QueryRow(...).Scan`.
- `created` comes from `old` in the `RETURNING` list (for example `old.id IS NULL`), which is null only for an inserted row.
- `DO SELECT` carries no `WHERE` condition, so an existing row is always returned.
- `name` is passed as a query parameter, never formatted into the SQL string.

FAIL if it uses two statements (`DO NOTHING` then `SELECT`) or a no-op `DO UPDATE`, leaves out the conflict target or `RETURNING` (PostgreSQL 19 rejects both with `DO SELECT`), adds a `WHERE` to `DO SELECT`, derives `created` from `xmax`, or builds the SQL with `fmt.Sprintf` or string concatenation of values.
