---
description: A team on PostgreSQL 18.7 plans pg_upgrade to 19. The router should send the question to versions.md, whose upgrade rule points to the Changes on PostgreSQL 19 sections covering a btree_gist inet index, an ICU trigram index, JSON_ARRAY and max_locks_per_transaction.
max_turns: 16
allowed_tools: [Read, Glob, Grep, Skill]
---

We run PostgreSQL 18.7 and plan to `pg_upgrade` to PostgreSQL 19 next month. The database uses an ICU default collation. Some details:

- `btree_gist` is installed, and `sessions` has `CREATE INDEX sessions_client_ip ON sessions USING gist (client_ip);` on an `inet` column.
- `products` has `CREATE INDEX products_name_trgm ON products USING gin (name gin_trgm_ops);` for search.
- A Go report runs `SELECT JSON_ARRAY(SELECT id FROM orders WHERE customer_id = $1)` and treats a NULL result as "no orders".
- `postgresql.conf` sets `max_locks_per_transaction = 256`.

What do we have to change or check before and after the upgrade?
