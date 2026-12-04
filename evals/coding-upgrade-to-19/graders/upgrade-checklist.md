---
type: llm
weight: 2
---

PASS if all of these hold:
- Before the upgrade, `sessions_client_ip` is replaced: it uses `btree_gist`'s `inet` operator class, which `pg_upgrade` to 19 refuses, so a new index names GiST's own `inet_ops` (for example `CREATE INDEX CONCURRENTLY ... USING gist (client_ip inet_ops)`) and the old one is dropped.
- After the upgrade, `products_name_trgm` is reindexed, because with an ICU locale provider `pg_trgm` now classifies characters with that provider.
- `JSON_ARRAY(SELECT ...)` over no rows returns `[]` on 19, so the Go code must treat an empty array, not only NULL, as "no orders".
- `max_locks_per_transaction` is doubled to 512 to keep the capacity 256 gave on 18.

FAIL if it says `pg_upgrade` handles the `inet` index on its own, treats `max_locks_per_transaction = 256` as unchanged in capacity, claims `JSON_ARRAY` still returns NULL for no rows, or leaves out the trigram reindex.
