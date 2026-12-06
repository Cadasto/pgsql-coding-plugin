# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-07

### Added
- Skills: `pgsql-indexing` `maintenance.md` lists the indexes PostgreSQL 18.7 asks to reindex (`bpchar` B-tree, `gist_trgm_ops`); `versions.md` records the 18.7 `ON CONFLICT` behaviour changes.
- Skills: `pgsql-query` `writes.md` shows get-or-create with `ON CONFLICT DO SELECT` and its required clauses (PostgreSQL 19).
- Skills: `pgsql-indexing` `types.md` finds the `btree_gist` `inet`/`cidr` indexes `pg_upgrade` to 19 refuses and rebuilds them with `inet_ops`.
- Evals: `query-get-or-create-pg18`, `query-get-or-create-pg19` and `coding-upgrade-to-19` check the PostgreSQL 19 labels and the upgrade route.

### Changed
- Skills: PostgreSQL 19 (released 2026-11-19) sections renamed from `## Newer in PostgreSQL 19 (hints)` to `## Needs PostgreSQL 19`; the floor stays PostgreSQL 18.
- Skills: PostgreSQL 19 behaviour changes that need no code change (defaults, planner, `JSON_ARRAY`, `inet`/`cidr` operator classes, reindex after `pg_upgrade`) move to `## Changes on PostgreSQL 19` sections; release dates leave rule text.
- Skills: `versions.md` gains the "Arrived in PostgreSQL 19" table and the final PG 19 incompatibilities; latest PG 18 minor is 18.7.
- Agents, Cursor rule `rules/pgsql-context.mdc`, Hooks: the banner and descriptions say PostgreSQL 19 additions are labelled, not hints.
- Skills: the router's description and routing table, the Cursor rule and `versions.md` route a server upgrade to `versions.md`, which lists every `## Changes on PostgreSQL 19` section.
- Agents: `pgsql-reviewer` and `pgsql-plan-analyst` find the server version before applying a PostgreSQL 19 rule.
- Docs: `docs/versioning.md` separates a major release from a floor move; `docs/authoring.md` source registry re-dated 2026-12-04 and documents `## Changes on PostgreSQL N`.

### Fixed
- Skills: `REPACK (CONCURRENTLY)` takes `ACCESS EXCLUSIVE` for its final swap, cannot run in a transaction block and is not MVCC-safe (`lock-levels.md`, `maintenance.md`).
- Skills: `versions.md` narrows the `JSON_ARRAY` and full-text-search reindex incompatibilities and adds `fuzzystrmatch`; parallel autovacuum covers indexes only (`diagnostics.md`).

## [0.1.0] - 2026-10-27

### Added
- Skills: `pgsql-coding` router with the `versions.md` reference (what needs PostgreSQL 17, 18 or 19).
- Skills: `pgsql-query`, `pgsql-jsonb`, `pgsql-schema`, `pgsql-indexing`, `pgsql-performance` and `pgsql-migrations`, each with cited `references/`.
- Skills: `/pgsql-lint-setup` writes the reference `.squawk.toml`.
- Agents: `pgsql-reviewer`, a report-only SQL reviewer.
- Agents: `pgsql-plan-analyst`, a report-only analyst of a long `EXPLAIN` plan or a before-and-after pair.
- Skills: `pgsql-performance` ships `scripts/plan-summary.py`, a TEXT and JSON plan summariser.
- Scripts: `scripts/plan-summary-test.py` with real PostgreSQL 18.6 plans in `scripts/testdata/plans/`.
- Hooks: `session-start.sh`, `lint-on-save.sh` (squawk, opt-in through `.squawk.toml`) and `skill-nudge.sh`, wired for Claude Code and Cursor.
- Cursor rule: `rules/pgsql-context.mdc` for `**/*.sql`.
- References: `references/squawk.toml`.
- Evals: one case per focused skill under `evals/`.
- Scripts: `scripts/validate.py` (with `--selftest` and `--check-links`), `scripts/validate.sh`, `scripts/hooks-test.sh`.
- Docs: `docs/install.md`, `docs/testing.md`, `docs/versioning.md`, `docs/authoring.md`; CI workflows `validate.yml` and `links.yml`.
