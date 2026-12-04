---
description: The same Go and pgx v5 get-or-create on PostgreSQL 19. The writes reference should lead to one INSERT ... ON CONFLICT DO SELECT ... RETURNING with created read from old, and no WHERE on DO SELECT.
max_turns: 12
allowed_tools: [Read, Glob, Grep, Skill]
---

We run PostgreSQL 19 and Go with pgx v5 (`*pgxpool.Pool`). Schema:

```sql
CREATE TABLE tags (
  id   bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name text NOT NULL UNIQUE
);
```

Write `func GetOrCreateTag(ctx context.Context, db *pgxpool.Pool, name string) (id int64, created bool, err error)`. Two requests often create the same tag at the same moment; both must get the same id and neither may fail. Just show me the Go code with the SQL.
