# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- Skills: PostgreSQL 19 (released 2026-11-19) sections renamed from `## Newer in PostgreSQL 19 (hints)` to `## Needs PostgreSQL 19`; the floor stays PostgreSQL 18.
- Skills: `versions.md` gains the "Arrived in PostgreSQL 19" table and the final PG 19 incompatibilities; latest PG 18 minor is 18.7.
- Agents, Cursor rule `rules/pgsql-context.mdc`, Hooks: the banner and descriptions say PostgreSQL 19 additions are labelled, not hints.
- Docs: `docs/versioning.md` separates a major release from a floor move; `docs/authoring.md` source registry re-dated 2026-12-03.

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
