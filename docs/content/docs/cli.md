---
title: CLI Reference
linkTitle: CLI
description: Every ogsql subcommand and flag, verified against the clap definitions in src/bin/ogsql.rs.
icon: fa-solid fa-terminal
weight: 20
---

The `ogsql` binary is built with `--features cli`. Subcommands gated by other features are marked below; a build without `ibatis` / `java` / `serve` / `tui` / `mcp` simply does not expose them.

```
$ ogsql --help
openGauss/GaussDB SQL Parser

Usage: ogsql [OPTIONS] <COMMAND>

Commands:
  format        Format SQL statements with configurable options
  parse         Parse SQL into AST and print the abstract syntax tree
  json2sql      Convert JSON (from `parse -j`) back to SQL
  tokenize      Tokenize SQL into a list of tokens
  validate      Validate SQL syntax and report errors
  validate-xml  Validate iBatis/MyBatis XML mappers          [features: ibatis]
  validate-java Validate SQL extracted from Java sources     [features: java]
  parse-xml     Parse iBatis/MyBatis XML mapper              [features: ibatis]
  parse-java    Extract and parse SQL from Java sources      [features: java]
  serve         Start the HTTP API server                    [features: serve]
  serve-stdio   Start the stdio NDJSON server                (no extra features)
  playground    Launch the interactive terminal UI           [features: tui]
  mcp           Start the MCP server on stdio                [features: mcp]
```

## Global options {#global-options}

These options are global: they can appear before or after the subcommand.

| Option | Description |
|--------|-------------|
| `-f, --file <FILE>` | Read SQL from file instead of stdin; repeatable for multiple files |
| `-j, --json` | Output JSON |
| `-v, --verbose` | Verbose output |
| `--comments` | Include comments in output |
| `--mybatis` | Recognize MyBatis `#{param}` and `${expr}` placeholders in tokenizing and formatting |
| `--schema-json <FILE>` | Load a schema JSON file for schema-aware semantic analysis |
| `--lint` | Run the SQL anti-pattern linter on `parse`, `validate`, `parse-xml`, `parse-java`, `validate-xml`, `validate-java` output |
| `--min-level <LEVEL>` | Minimum lint level to report: `prohibition`, `performance`, `caution`, `suggestion` (default `suggestion`) |
| `--min-confidence <CONF>` | Minimum lint confidence: `full`, `partial` (default `partial`) |
| `--suppress <IDS>` | Disable rule IDs, comma-separated (e.g. `R001,S007`) |
| `--in-list-threshold <N>` | P003 IN-list size threshold (default 500) |
| `--subquery-depth-limit <N>` | P014 subquery nesting threshold (default 3) |
| `--non-equi-join-limit <N>` | P007 non-equi join count threshold (default 2) |
| `--lint-config <FILE>` | Path to a `.ogsql-lint.toml` file; see [linter configuration](/docs/linter/#config-file) |

## format {#format}

```bash
echo "select id,name from users where id=1" | ogsql format -u -i 4
ogsql -f query.sql format
```

Supports SELECT, INSERT, UPDATE, DELETE, MERGE, WITH (CTE), CREATE TABLE, and PL/pgSQL bodies.

| Option | Default | Description |
|--------|---------|-------------|
| `-i, --indent <N>` | `2` | Indentation width in spaces |
| `-k, --keyword-case <CASE>` | `preserve` | Keyword casing: `preserve`, `upper`, `lower` |
| `--comma <STYLE>` | `trailing` | Comma style: `trailing`, `leading` |
| `-w, --line-width <N>` | `120` | Maximum line width; `0` means unlimited |
| `-u, --uppercase` | off | Shorthand for `--keyword-case upper` |
| `--no-select-newline` | off | Keep SELECT target columns on one line |
| `--no-logical-newline` | off | Keep AND/OR on the current line |
| `--no-semicolon-newline` | off | Keep semicolons inline |

MyBatis placeholders survive formatting when the global `--mybatis` flag is set:

```bash
echo "SELECT * FROM users WHERE id = #{userId}" | ogsql format --mybatis
```

## parse {#parse}

```bash
echo "SELECT * FROM users" | ogsql parse -j
ogsql -f query.sql parse -j
ogsql parse -d ./sql-files -j -o ./output      # batch; mirrors directory layout
ogsql -f package.sql parse --procedure my_proc # scope errors to one routine
ogsql parse -d ./sql-files --csv --stats       # flat CSV, one row per statement
```

| Option | Description |
|--------|-------------|
| `-d, --dir <DIR>` | Recursively scan a directory for SQL files; repeatable |
| `-e, --ext <EXT>` | Comma-separated file extensions to scan (default `sql`) |
| `--csv` | Flat CSV output, one row per statement (packages are expanded) |
| `-o, --output-dir <DIR>` | Write per-file JSON output here, preserving directory structure; used with `--dir -j` |
| `--stats` | Print statistics after directory processing |
| `--procedure <NAME>` | Only report errors for the named procedure/function; requires `--file` |
| `--extract-sql` | Extract SQL statements from stored procedures, one row per SQL, with variables replaced by `__SQL_PARAM_Type_Name__` / `__SQL_RAW_Type_Name__` placeholders |

The JSON shape is `{ "statements": [ ... ], "errors": [ ... ] }`; each statement carries `sql_text` and `start_line` / `start_col` / `end_line` / `end_col` next to the AST (serialized flat). See the [AST JSON reference](https://github.com/c2j/ogsql-parser/blob/main/docs/ast-json-reference.md) in the repository.

## json2sql {#json2sql}

```bash
echo "SELECT id FROM users WHERE id = 1" | ogsql parse -j | ogsql json2sql
ogsql -f ast.json json2sql
```

Input is the full `parse -j` output (`{"statements": [...]}`). The result is semantically equivalent SQL; formatting and comments may differ. This subcommand takes no options.

## tokenize {#tokenize}

```bash
echo "SELECT * FROM users WHERE id = 1" | ogsql tokenize
echo "SELECT * FROM users" | ogsql tokenize -j
```

Prints each token with its kind, text, and line/column position. Takes no options beyond the globals.

## validate {#validate}

```bash
echo "SELECT * FROM users" | ogsql validate            # OK
echo "SELECT FROM" | ogsql validate                    # error with position
ogsql validate -d ./sql-files --csv --stats            # batch scan
ogsql -f proc.sql validate --strict                    # strict mode
ogsql validate -d ./sql-files --lint --stats           # with anti-pattern lint
```

| Option | Description |
|--------|-------------|
| `-d, --dir <DIR>` | Recursively scan a directory; repeatable |
| `-e, --ext <EXT>` | Comma-separated extensions to scan (default `sql`) |
| `--csv` | CSV output, one row per statement |
| `--stats` | Print a statistics summary (files, errors, statement mix) |
| `--strict` | Additionally flag calls to functions that are neither in the built-in registry (981 functions) nor defined in the parsed input |

`validate` runs the tokenizer, the parser (with error recovery), MERGE semantic validation, package-vs-package-body consistency checks, and PL variable validation. Parse warnings (for example, a reserved keyword used as an identifier) are reported but do not fail the run.

## parse-xml {#parse-xml}

Requires the `ibatis` feature. `--java-src` additionally requires `java`.

```bash
echo '<mapper namespace="test"><select id="find">SELECT * FROM t WHERE id = #{id}</select></mapper>' | ogsql parse-xml
ogsql parse-xml --csv -f mapper/UserMapper.xml
ogsql parse-xml -d ./mapper-xml --java-src ./src/main/java --csv
```

| Option | Description |
|--------|-------------|
| `-d, --dir <DIR>` | Recursively scan a directory for XML files |
| `--csv` | CSV output |
| `--java-src <DIR>` | Java source root used to infer parameter JDBC types |
| `--stats` | Print statistics after directory processing |
| `--structured` | Emit the structured dynamic-SQL AST (SqlNode tree) instead of the flattened SQL |

Dynamic tags are expanded: conditional tags (`<if>` and friends) expand every branch; looping tags (`<foreach>`) produce a representative expansion.

## validate-xml {#validate-xml}

Requires the `ibatis` feature; `--java-src` requires `java`.

```bash
ogsql validate-xml -d ./mapper-xml --stats
ogsql validate-xml -f mapper/UserMapper.xml --strict
```

Runs XML parsing plus the same semantic checks and lint as `validate`.

| Option | Description |
|--------|-------------|
| `-d, --dir <DIR>` | Recursively scan a directory for XML files |
| `--csv` | CSV output |
| `--java-src <DIR>` | Java source root for parameter type inference |
| `--stats` | Print statistics |
| `--strict` | Strict mode: flag undefined function calls in PL blocks |

## parse-java {#parse-java}

Requires the `java` feature.

```bash
ogsql parse-java -f src/main/java/com/example/UserDao.java
ogsql parse-java -d ./src/main/java --csv --stats
ogsql parse-java -d ./src --extra-sql-methods "executeUpdate,executeQuery" --csv
```

| Option | Description |
|--------|-------------|
| `--extra-sql-methods <LIST>` | Extra method names treated as SQL-bearing, comma-separated |
| `--extra-sql-var-patterns <LIST>` | Extra variable name patterns treated as SQL holders, comma-separated |
| `-d, --dir <DIR>` | Recursively scan a directory for Java files |
| `--csv` | CSV output |
| `--stats` | Print statistics |

## validate-java {#validate-java}

Requires the `java` feature.

```bash
ogsql validate-java -d ./src/main/java --stats --strict
```

Same options as [parse-java](#parse-java) plus `--strict` (flag undefined function calls in extracted PL blocks).

## playground {#playground}

Requires the `tui` feature.

```bash
ogsql playground
```

An interactive terminal UI: type SQL and see the AST, formatted output, and token stream live.

## mcp subcommand {#mcp-subcommand}

Requires the `mcp` feature. `ogsql mcp` starts the same MCP server as the standalone `ogsql-mcp` binary; see [MCP server](/docs/mcp/).

## Exit codes {#exit-codes}

- `0` — the command succeeded (warnings, including lint findings, do not affect the exit code).
- `1` — the command ran but reported errors: validation errors (parse errors, semantic errors, or `--strict` violations), or application-level usage errors such as a bad `--lint-config` file or a missing input file.
- `2` — command-line usage errors reported by clap before the command runs (unknown subcommand or flag, missing required argument, invalid argument value).

CI pipelines should treat any non-zero exit code as failure; use exit code `1` specifically to detect "SQL was processed but had errors", since `2` means the invocation itself was malformed.
