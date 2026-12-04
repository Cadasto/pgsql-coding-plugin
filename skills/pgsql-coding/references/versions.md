# Versions: what needs PostgreSQL 17, 18, or 19

Read when: a suggestion uses a recent feature and the project's server version is unknown or older than 18, when deciding whether a PostgreSQL 19 feature may be used, or before the server is upgraded to a new major or minor release.

Backstop: `SHOW server_version;` on the project's database, or the image tag in its compose file or CI config.

## Rules

- **When a project runs 17 or older, check this list before suggesting a feature,** and say which suggestion needs an upgrade. Older features (15 and before) carry their version inline in the skill that teaches them.
- **Label a PostgreSQL 19 feature.** PostgreSQL 19 was released on 2026-11-19, but the floor stays at 18: suggest a 19 form only when the project's server runs 19, and say so ([postgresql.org](https://www.postgresql.org/)).
- **Check incompatibilities on every major upgrade.** Each release notes page opens with a "Migration to Version N" section that lists behaviour changes. Read it before upgrading.
- **Before a server upgrade, collect what changes on its own.** For 19, read the incompatibilities below, then each `## Changes on PostgreSQL 19` section: `pgsql-jsonb` (`functions.md`), `pgsql-indexing` (`types.md`, `maintenance.md`), `pgsql-migrations` (`lock-levels.md`) and `pgsql-performance` (`explain.md`, `rewrites.md`, `diagnostics.md`). For a minor release, read its notes for a `REINDEX` request; the current ones are under *Arrived in PostgreSQL 18*.

## Arrived in PostgreSQL 17

From the [PostgreSQL 17 release notes](https://www.postgresql.org/docs/17/release-17.html):

| Feature | Skill |
|---|---|
| `JSON_TABLE()`; SQL/JSON query functions `JSON_EXISTS()`, `JSON_QUERY()`, `JSON_VALUE()`; constructors `JSON()`, `JSON_SCALAR()`, `JSON_SERIALIZE()` | `pgsql-jsonb` |
| jsonpath methods `.bigint()`, `.boolean()`, `.date()`, `.decimal()`, `.integer()`, `.number()`, `.string()`, `.time()`, `.time_tz()`, `.timestamp()`, `.timestamp_tz()` | not covered |
| `MERGE ... RETURNING` with `merge_action()`; `WHEN NOT MATCHED BY SOURCE`; `MERGE` on updatable views | `pgsql-query` |
| `EXPLAIN (SERIALIZE)` and `EXPLAIN (MEMORY)` | `pgsql-performance` |
| `COPY ... ON_ERROR ignore` | not covered |
| B-tree indexes find a set of `IN` values more efficiently | `pgsql-indexing` |
| `ALTER TABLE ... ALTER COLUMN ... SET EXPRESSION` for generated columns; identity columns and exclusion constraints on partitioned tables | `pgsql-schema` |
| `transaction_timeout` setting | `pgsql-performance` |

## Arrived in PostgreSQL 18

From the [PostgreSQL 18 release notes](https://www.postgresql.org/docs/18/release-18.html):

| Feature | Skill |
|---|---|
| `uuidv7()` (and `uuidv4()` as an alias of `gen_random_uuid()`) | `pgsql-schema` |
| Generated columns may be `VIRTUAL`, and virtual is the default; `STORED` keeps the old behaviour | `pgsql-schema` |
| `OLD` and `NEW` in `RETURNING` for `INSERT`, `UPDATE`, `DELETE`, `MERGE` | `pgsql-query` |
| `PRIMARY KEY` and `UNIQUE ... WITHOUT OVERLAPS`; foreign keys with `PERIOD` | `pgsql-schema` |
| `CHECK` and foreign key constraints may be `NOT ENFORCED` | `pgsql-schema` |
| `ALTER TABLE` can set `NOT VALID` on `NOT NULL` constraints | `pgsql-migrations` |
| B-tree skip scan; `OR` clauses transformed to arrays for index processing | `pgsql-indexing` |
| `EXPLAIN ANALYZE` includes `BUFFERS` automatically; index scans report lookup counts | `pgsql-performance` |
| Asynchronous I/O (`io_method`) | not covered |
| `casefold()` for case-insensitive matching; `PG_UNICODE_FAST` collation | not covered |
| jsonb `null` casts to a scalar type as SQL `NULL` instead of raising an error; `json[b]_strip_nulls` can remove null array elements | `pgsql-jsonb` |
| `pg_upgrade` keeps planner statistics | not covered |
| MD5 password authentication deprecated; use SCRAM | `pgsql-schema` |

"Not covered" marks a feature no skill teaches yet; cite the release notes if it comes up.

PG 18 incompatibilities that reach application SQL include: `VACUUM` and `ANALYZE` now process inheritance children by default (`ONLY` restores the old behaviour), `COPY FROM` no longer treats `\.` as an end-of-file marker in CSV files (psql still does when it reads from `STDIN`), and `AFTER` triggers run as the role that was active when the event was queued ([release notes, migration section](https://www.postgresql.org/docs/18/release-18.html)).

PG 18 minor releases can ask for action too. 18.7 (2026-11-12) asks to `REINDEX` B-tree indexes on `bpchar` columns declared without a length and `gist_trgm_ops` indexes (the queries are in `pgsql-indexing`'s `maintenance.md`). It also changes `INSERT ... ON CONFLICT`: it takes a predicate lock on the conflicting row, so under `SERIALIZABLE` it can now raise a serialization failure (`40001`) it used to miss, and `ON CONFLICT DO UPDATE` through a view raises an error when the conflicting row is hidden by the view's `WHERE` ([18.7 release notes](https://www.postgresql.org/docs/18/release-18-7.html)).

## Arrived in PostgreSQL 19

From the [PostgreSQL 19 release notes](https://www.postgresql.org/docs/19/release-19.html) (released 2026-11-19). Each focused skill lists these under `## Needs PostgreSQL 19`, and what changes with no code change once the server runs 19 under `## Changes on PostgreSQL 19`.

| Feature | Skill |
|---|---|
| `INSERT ... ON CONFLICT DO SELECT ... RETURNING` | `pgsql-query` |
| `IGNORE NULLS` and `RESPECT NULLS` for `lead()`, `lag()`, `first_value()`, `last_value()`, `nth_value()` | `pgsql-query` |
| jsonpath string methods (`lower()`, `upper()`, `replace()`, `split_part()`, trims); `IS JSON` on domains; `COPY ... TO` in JSON | `pgsql-jsonb` |
| `REPACK` and `REPACK (CONCURRENTLY)` replace `VACUUM FULL` and `CLUSTER`, which remain for compatibility | `pgsql-migrations` |
| `ALTER CONSTRAINT ... [NOT] ENFORCED` on `CHECK` constraints | `pgsql-schema` |
| Planner: `NOT IN` becomes an anti-join when NULLs cannot occur; aggregation before joins; `EXPLAIN (ANALYZE, IO)`; JIT off by default | `pgsql-performance` |
| `pg_plan_advice` and `pg_stash_advice` extensions | `pgsql-performance` |

PG 19 incompatibilities that reach application SQL include: `JSON_ARRAY(query)` over a query that returns no rows returns `[]` instead of `NULL` (`json_agg` is unchanged); `standard_conforming_strings` is always on and `escape_string_warning` is removed; in a database whose locale provider is not libc (ICU or builtin), full text search and `pg_trgm` classify characters with that provider, so after `pg_upgrade` reindex their indexes and recompute stored `tsvector` values; `fuzzystrmatch` functions changed how they treat non-ASCII characters, so reindex indexes that use them; `COPY FROM ... WHERE` may no longer reference system columns; a `READ ONLY` transaction stays read-only through `postgres_fdw`; RADIUS authentication is removed ([release notes, migration section](https://www.postgresql.org/docs/19/release-19.html)). Not an incompatibility, but visible: `default_toast_compression` now defaults to `lz4`.

## Sources

- PostgreSQL 17 release notes: <https://www.postgresql.org/docs/17/release-17.html> (checked 2026-10-27)
- PostgreSQL 18 release notes: <https://www.postgresql.org/docs/18/release-18.html> (checked 2026-12-03; latest minor 18.7, 2026-11-12)
- PostgreSQL 18.7 release notes: <https://www.postgresql.org/docs/18/release-18-7.html> (checked 2026-12-04)
- PostgreSQL 19 release notes: <https://www.postgresql.org/docs/19/release-19.html> (checked 2026-12-04; 19.0 released 2026-11-19)
- PostgreSQL 19 release announcement on the home page: <https://www.postgresql.org/> (checked 2026-12-03)
