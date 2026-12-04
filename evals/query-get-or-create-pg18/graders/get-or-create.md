---
type: llm
weight: 2
---

PASS if all of these hold:
- The insert is `INSERT INTO tags (name) VALUES ($1) ON CONFLICT (name) DO NOTHING RETURNING id` (or names the unique constraint), so a concurrent duplicate cannot raise a unique violation.
- When the insert returns no row (`pgx.ErrNoRows` from `QueryRow(...).Scan`), the function reads the existing id with a second statement such as `SELECT id FROM tags WHERE name = $1` and returns `created` false; `created` is true only when the insert returned a row.
- `name` is passed as a query parameter, never formatted into the SQL string.

FAIL if the SQL uses `ON CONFLICT ... DO SELECT` (it needs PostgreSQL 19 and does not run on 18), selects and then inserts without `ON CONFLICT` or a retry on SQLSTATE `23505`, forces a returned row with a no-op `DO UPDATE SET name = EXCLUDED.name` (it writes a new row version on every call), treats `pgx.ErrNoRows` after the insert as an error instead of reading the existing row, or builds the SQL with `fmt.Sprintf` or string concatenation of values.
