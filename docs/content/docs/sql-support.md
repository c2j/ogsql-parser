---
title: SQL Support
linkTitle: SQL Support
description: Syntax coverage, character encodings, and the limits of what a parser can do.
icon: fa-solid fa-database
weight: 80
---

OGSQL Parser targets the openGauss/GaussDB dialect (openGauss is PostgreSQL-based; the grammar reference is openGauss's `gram.y`). Standard PostgreSQL syntax is covered along with openGauss/GaussDB extensions and Oracle-compatibility syntax.

## DML {#dml}

| Statement | Coverage |
|-----------|----------|
| `SELECT` | Full syntax: CTEs (WITH), subqueries, window functions, PIVOT/UNPIVOT |
| `INSERT` | VALUES, INSERT SELECT, ON CONFLICT, `ON DUPLICATE KEY UPDATE NOTHING` |
| `UPDATE` | SET, FROM, WHERE, RETURNING |
| `DELETE` | WHERE, RETURNING |
| `MERGE` | WHEN MATCHED / NOT MATCHED, plus semantic validation |
| `VALUES` lists | Yes |
| Oracle multi-table insert | `INSERT ALL` / `INSERT FIRST` |
| Oracle `(+)` outer-join marker | Preserved in the AST |

## DDL {#ddl}

CREATE / ALTER / DROP are supported for the object families below; TRUNCATE, COMMENT ON, and GRANT/REVOKE are covered as well.

- Tables: CREATE TABLE (columns, constraints, options, partitioning, distribution), CREATE TABLE AS, indexes including GLOBAL INDEX, views, materialized views with REFRESH
- Routines: CREATE FUNCTION, PROCEDURE, Oracle-compatible PACKAGE / PACKAGE BODY, TRIGGER, AGGREGATE, OPERATOR
- Types: TYPE (composite/enum/range), DOMAIN, CAST, EXTENSION
- Catalog: SCHEMA, DATABASE, DATABASE LINK, TABLESPACE, SEQUENCE, ROLE / USER / GROUP, SYNONYM (Oracle-compatible), FOREIGN TABLE / SERVER / FDW, PUBLICATION / SUBSCRIPTION
- GaussDB-specific: NODE, NODE GROUP, RESOURCE POOL, WORKLOAD GROUP, AUDIT / MASKING / RLS POLICY, DATA SOURCE, EVENT, OPERATOR CLASS / FAMILY, STREAM, KEY, DIRECTORY, LANGUAGE, WEAK PASSWORD DICTIONARY, TEXT SEARCH CONFIG / DICTIONARY, CONT QUERY, APP WORKLOAD GROUP MAPPING, MODEL (AI, PREDICT BY)

## PL/pgSQL {#plpgsql}

DO blocks and anonymous blocks (`DECLARE ... BEGIN ... END`), variable/constant/cursor/RECORD/TYPE declarations with `%TYPE` and `%ROWTYPE`, assignment, IF/ELSIF/ELSE, searched and simple CASE, LOOP/WHILE/FOR/FOREACH with labels, EXIT/CONTINUE with WHEN, RETURN, RAISE at all levels, EXECUTE/PERFORM, cursor operations (OPEN/FETCH/CLOSE/MOVE), GET DIAGNOSTICS (incl. STACKED), exception handlers, GOTO, in-block transaction control, FORALL and PIPE ROW.

## Utility statements {#utility}

EXPLAIN (incl. ANALYZE), transactions (BEGIN/COMMIT/ROLLBACK/SAVEPOINT), COPY, VACUUM/REINDEX/CLUSTER/ANALYZE, SET/SHOW/RESET, CALL, PREPARE/EXECUTE/DEALLOCATE, LOCK, DECLARE CURSOR/FETCH/CLOSE, CHECKPOINT, DISCARD, LISTEN/NOTIFY/UNLISTEN, and more openGauss/GaussDB-specific statements (TIMECAPSULE, PURGE, SHRINK, EXECUTE DIRECT, SECURITY LABEL, EXPDP/IMPDP, PREDICT BY, COMPILE, and others).

## Character encodings {#encodings}

The tokenizer auto-detects and converts input files; no configuration is needed on the CLI:

| Encoding | Notes |
|----------|-------|
| UTF-8 | Default |
| UTF-16 | |
| GB18030 | Chinese (covers GB2312 and GBK) |
| BIG5 | Traditional Chinese |
| EUC-JP | Japanese |
| EUC-KR | Korean |

## Keywords and built-in functions {#keywords-and-functions}

- 724 keywords in the compile-time keyword table (`src/token/keyword.rs`).
- 981 built-in functions across 44 function domains in the registry (`src/parser/function_registry.rs`), with per-function markers distinguishing open-source openGauss from commercial GaussDB. The registry backs `validate --strict` (undefined function detection). The C001 unknown-hint rule is separate: it checks hint names against the `KNOWN_HINTS` table in `src/parser/hint_validator.rs`, not the function registry.

## Limitations {#limitations}

Honest boundaries of the tool:

- **Static analysis only.** The tool never connects to a database. Validation and linting are static analysis over text plus an optional schema JSON; they cannot verify real plans, indexes, or data volumes, and "validate passes" is not a guarantee the statement would run.
- **Round-trip preserves semantics; text formatting changes.** Comments, whitespace, keyword casing, and original layout are not preserved through SQL → JSON → SQL.
- **Dynamic tag expansion is representative.** iBatis `<if>` branches are all expanded; `<foreach>` produces one representative expansion — the output is intended for analysis and migration review.
- **Strict mode can produce false positives.** `validate --strict` flags any function call outside the built-in registry and the current input; SQL referencing functions from other modules needs `--schema-json` or a pre-scan of dependency files.
- **Nesting-depth guard.** The recursive-descent parser stack-overflows on extremely deep parenthesis nesting; `serve-stdio` therefore rejects input nested deeper than 32 levels with `TOO_DEEP` before parsing.
- **Dialect scope.** The parser targets openGauss/GaussDB. MySQL-specific or other-dialect syntax is accepted only where GaussDB itself accepts it.
- **Stdin protocol line cap.** `serve-stdio` rejects request lines over 16 MiB (`LINE_TOO_LONG`).
