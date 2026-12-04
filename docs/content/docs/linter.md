---
title: SQL Anti-pattern Linter
linkTitle: Linter
description: 61 rules across four severity levels, with TOML configuration and schema-aware checks.
icon: fa-solid fa-list-check
weight: 30
---

The linter (`SqlLinter`) statically inspects parsed SQL for anti-patterns. It runs in-process wherever `--lint` is set: `parse`, `validate`, `parse-xml`, `validate-xml`, `parse-java`, and `validate-java`. There are 61 rules; most target GaussDB migration and performance pitfalls.

> [!NOTE]
> Lint results are advisory. They never change the CLI exit code, and the linter is a heuristic tool: several rules need schema context to be certain, and results can be incomplete without it.

## Quick start {#quick-start}

```bash
# Lint a directory of SQL files with statistics
ogsql validate -d ./sql-files --lint --stats

# Only Prohibition and Performance findings
ogsql validate -d ./sql-files --lint --min-level performance

# Only findings the linter is fully confident about
ogsql validate -d ./sql-files --lint --min-confidence full

# Disable specific rules
ogsql validate -d ./sql-files --lint --suppress R001,S007

# Use a configuration file
ogsql validate -d ./sql-files --lint --lint-config ./.ogsql-lint.toml
```

Rules that inspect WHERE clauses for index-hostile patterns (R005, R006, S007) and rules that check object properties (P012, P017) use the schema loaded via `--schema-json` or auto-extracted DDL when available; without schema context they are skipped or reported at lower confidence.

## Severity levels {#severity-levels}

Findings carry one of four levels, ordered highest first:

| Level | Meaning |
|-------|---------|
| Prohibition | Violates GaussDB coding standards; potential correctness or safety risk |
| Performance | A recognizable performance trap with a concrete fix |
| Caution | Legal syntax that is easy to get wrong; judge in context |
| Suggestion | Maintainability or robustness improvement; correctness unaffected |

Each finding is reported with its level, rule ID, rule name, position, and a message; JSON and CSV outputs carry the same fields.

## CLI options {#cli-options}

Lint options are global flags (see the [CLI reference](/docs/cli/#global-options)). Thresholds that are configurable:

| Flag | Default | Affects |
|------|---------|---------|
| `--in-list-threshold` | `500` | P003 |
| `--subquery-depth-limit` | `3` | P014 |
| `--non-equi-join-limit` | `2` | P007 |

The remaining thresholds exist only in the [configuration file](#config-file). Precedence: command-line flags override the config file, which overrides defaults.

## Config file {#config-file}

`LintConfig` is loaded from the first file found:

1. `.ogsql-lint.toml` in the current working directory
2. `~/.config/ogsql/lint.toml` (XDG convention)

```toml
# .ogsql-lint.toml
min_level = "caution"        # report Caution and above
min_confidence = "full"      # drop partial-confidence findings
suppress = ["R001", "S007"]  # disable SELECT * and literal-casting suggestions
in_list_threshold = 200      # P003
subquery_depth_limit = 5     # P014
sql_length_limit = 4096      # S008
non_equi_join_limit = 3      # P007
group_by_column_limit = 10   # R002
max_insert_values_rows = 65535  # C018
foreach_estimated_rows = 1000   # C018 (iBatis <foreach> variant)
```

## Rule list {#rule-list}

All 61 rules, grouped by rule-ID prefix. The level of each rule is visible in lint output; IDs are not contiguous because some numbers are reserved for future rules.

### R-series rules {#rules-r}

GaussDB coding-standard and index-hostile patterns.

| ID | Name | Description |
|----|------|-------------|
| R001 | `select-star` | `SELECT *` in nested queries only; the outermost SELECT * is accepted, nested subqueries must list columns |
| R002 | `large-column-sort` | Large GROUP BY or ORDER BY column counts may cause performance problems |
| R003 | `lock-table` | LOCK TABLE may cause deadlock risks |
| R004 | `drop-cascade` | `DROP ... CASCADE` may accidentally drop dependent objects |
| R005 | `implicit-type-conversion` | Implicit type conversion in WHERE may invalidate indexes (schema-aware) |
| R006 | `function-on-where-column` | Functions wrapped around WHERE columns defeat index usage |
| R007 | `like-leading-wildcard` | LIKE with a leading wildcard prevents index usage and triggers a full scan |
| R008 | `same-table-column-compare` | Same-table column comparison in WHERE may not use indexes correctly |
| R009 | `scalar-subquery-in-select` | Scalar subqueries in the SELECT list execute once per row |
| R010 | `function-side-effect` | Functions should not contain DML or transaction control statements |
| R011 | `order-by-distinct-mismatch` | With DISTINCT, ORDER BY columns must appear in the SELECT list |
| R012 | `order-by-group-by-mismatch` | With GROUP BY, ORDER BY columns must appear in the SELECT list |
| R013 | `implicit-join` | Oracle-style comma-separated FROM hurts readability; use ANSI JOIN |

### P-series rules {#rules-p}

Performance traps with concrete rewrites.

| ID | Name | Description |
|----|------|-------------|
| P001 | `union-without-all` | UNION without ALL performs unnecessary deduplication sorting |
| P002 | `not-in-subquery` | NOT IN (subquery) performs poorly and NULL values make results unexpected; consider NOT EXISTS |
| P003 | `in-list-too-large` | Oversized IN lists parse slowly; consider JOIN or a temp table |
| P004 | `or-to-union-all` | Top-level OR in WHERE may make the optimizer abandon indexes; consider UNION ALL |
| P005 | `now-function-non-pushable` | now() and similar timestamp functions are non-pushable in distributed queries |
| P006 | `count-star-large-table` | COUNT(*) on large tables is slow; consider approximate statistics |
| P007 | `too-many-non-equi-joins` | Excessive non-equi join conditions degrade query performance |
| P008 | `group-by-without-hashagg` | GROUP BY without a hash_agg hint may need work_mem tuning |
| P009 | `function-instead-of-case` | NVL/NVL2/DECODE/IIF can be replaced with CASE for better performance |
| P010 | `multi-column-update-subquery` | Multi-column UPDATE from subquery is inefficient; consider JOIN-based UPDATE |
| P011 | `correlated-subquery` | Correlated subqueries may execute once per row; rewrite as equi-joins |
| P012 | `unnecessary-distinct` | DISTINCT may be unnecessary when the result is already unique (schema-aware) |
| P013 | `cartesian-product` | Missing join condition or explicit CROSS JOIN produces a Cartesian product |
| P014 | `deeply-nested-subquery` | Deeply nested subqueries degrade performance; consider CTE or temp tables |
| P015 | `range-equals-same-value` | BETWEEN with equal bounds should be simplified to equality |
| P016 | `update-from-no-join-condition` | UPDATE FROM without WHERE may update a Cartesian product |
| P017 | `merge-without-unique-index` | MERGE ON conditions need a unique index for deterministic behavior (schema-aware) |
| P018 | `insert-select-no-columns` | INSERT ... SELECT without a target column list relies on column order |
| P019 | `multi-table-update` | Multi-table UPDATE may produce unexpected results; split into single-table UPDATEs |
| P020 | `insert-all-multi-table` | INSERT ALL/FIRST multi-table inserts should be evaluated for simplification |
| P021 | `row-by-row-insert-in-loop` | Row-by-row INSERT inside PL/pgSQL loops should use FORALL bulk operations |
| P022 | `explain-in-production` | EXPLAIN statements should not appear in production code |
| P023 | `connect-by-performance` | CONNECT BY may degrade severely with large data or deep recursion; consider WITH RECURSIVE |
| P024 | `rownum-pagination` | ROWNUM is Oracle-only; use LIMIT/OFFSET or FETCH FIRST |
| P025 | `in-subquery-to-exists` | Positive IN (subquery) may perform worse than EXISTS or JOIN |

### C-series rules {#rules-c}

Legal syntax that deserves context.

| ID | Name | Description |
|----|------|-------------|
| C001 | `hint-unknown` | Unknown hints are silently ignored by GaussDB |
| C005 | `hint-contradictory` | Contradictory or mutually exclusive hints may behave unexpectedly |
| C006 | `hint-table-not-in-from` | Hint references a table absent from the FROM clause |
| C007 | `update-without-where` | UPDATE without WHERE may affect the entire table |
| C008 | `delete-without-where` | DELETE without WHERE removes all table data |
| C009 | `insert-no-column-list` | INSERT without a column list relies on table definition order |
| C010 | `unlogged-table` | UNLOGGED TABLE data is lost on crash or failover |
| C011 | `goto-statement` | GOTO violates structured programming; use IF/EXIT/CONTINUE |
| C012 | `execute-concat-sql-injection` | EXECUTE IMMEDIATE with string concatenation risks SQL injection; use USING |
| C013 | `exception-swallow` | WHEN OTHERS without re-raise silently swallows errors |
| C014 | `pl-commit-rollback` | COMMIT/ROLLBACK inside PL/pgSQL blocks complicates transaction control |
| C015 | `select-for-update-blocking` | FOR UPDATE without NOWAIT/SKIP LOCKED may block for a long time |
| C016 | `autonomous-transaction` | PRAGMA AUTONOMOUS_TRANSACTION creates high-overhead independent transactions |
| C017 | `raise-in-exception-clears-variables` | RAISE in an EXCEPTION block clears local variables including OUT parameters |
| C018 | `excessive-insert-values` | INSERT VALUES rows × columns over threshold (default 65535); split batches or use COPY |
| C019 | `commit-inside-loop` | COMMIT/ROLLBACK inside a PL/pgSQL loop breaks atomicity and harms performance |

### S-series rules {#rules-s}

Maintainability and robustness suggestions.

| ID | Name | Description |
|----|------|-------------|
| S001 | `delete-full-table-use-truncate` | Full-table DELETE can be replaced with TRUNCATE |
| S002 | `limit-offset-use-cursor` | OFFSET pagination degrades with large offsets; consider cursors |
| S005 | `prefer-percent-type` | PL/pgSQL variables should anchor with %TYPE / %ROWTYPE |
| S006 | `limit-without-order-by` | LIMIT without ORDER BY produces non-deterministic results |
| S007 | `explicit-type-for-literals` | String literals in WHERE should cast explicitly (schema-aware) |
| S008 | `complex-sql-consider-split` | SQL text over the length threshold (default 4096) should be split or rewritten with CTEs |
| S009 | `tautological-condition` | Tautologies such as `1=1` in WHERE are redundant |

## Confidence and limits {#confidence-and-limits}

- `full` confidence: the linter has all context it needs (for example, plain DML without dynamic SQL).
- `partial` confidence: findings derived from heuristics or dynamic SQL expansion (iBatis `<if>` branches). The default `--min-confidence partial` includes them; set `full` to exclude.
- Linting is static analysis. It can only see what the text and loaded schema express; it does not connect to a database and cannot verify actual plans, indexes, or data volumes.
- Rules stored-program aware: since v0.11.0, PL walk rules also descend into `CREATE FUNCTION` / `CREATE PROCEDURE` / `PACKAGE BODY` bodies.
