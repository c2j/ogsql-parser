---
title: Architecture
linkTitle: Architecture
description: Parser pipeline, design decisions, repository layout, and performance data.
icon: fa-solid fa-sitemap
weight: 90
---

## Pipeline {#pipeline}

```text
SQL text
   │
   ▼
Tokenizer ──▶ Vec<TokenWithSpan> ──▶ Parser (recursive descent) ──▶ Vec<Statement> / ParseOutput
   │                                                                          │
   │ multi-encoding decode                                          serde ◀───┘
   ▼                                                                          ▼
Token stream (reusable)                                              AST JSON ◀──▶ SQL
                                                                    (json2sql)
```

Consumers — CLI, HTTP API, MCP, stdio, TUI, and the Rust library — call this same core. Feature flags only gate which consumers are compiled.

## Design decisions {#design-decisions}

1. **Hand-written recursive descent.** The grammar is implemented directly in Rust for control over error messages, error recovery, and GaussDB-specific fast paths.
2. **Pratt parsing for expressions.** Operator precedence is handled by binding powers, which keeps deeply nested expressions readable in code.
3. **Two-phase Tokenizer + Parser.** The token stream is reusable: formatters, analyzers, and the linter work off parsed ASTs or tokens depending on the task.
4. **Full serde on the AST.** Every AST type derives Serialize and Deserialize, which is what makes the JSON round-trip and all the JSON surfaces possible.
5. **Compile-time tables.** 724 keywords live in a perfect-hash table; 981 built-in functions in 44 domains are registered as static data with open-source/commercial markers.
6. **One crate, many binaries.** `ogsql`, `ogsql-mcp`, and the `sqlsmith-harness` test binary share the same package; features gate their dependencies.

## Repository layout {#project-layout}

```text
src/
├── token/            # tokenizer, keyword table, encoding detection
├── ast/              # AST types, PL/pgSQL types, visitor
├── parser/           # dispatcher, select/dml/ddl/plpgsql/expr, function registry, hint validator
├── formatter/        # structured AST formatter
├── token_formatter.rs# configurable token-level formatter (FormatConfig)
├── analyzer/         # semantic analysis, schema, return cursors
├── linter/           # 61 anti-pattern rules in 4 severity levels
├── ibatis/           # iBatis/MyBatis XML (feature: ibatis)
├── java/             # Java SQL extraction (feature: java)
├── mcp/              # MCP tools (feature: mcp)
└── bin/              # ogsql (CLI), ogsql-mcp, serve/ (HTTP), serve_stdio/
tests/                # integration tests + regression fixtures (SQL/XML/Java)
examples/             # regression runner and long-running example scripts
docs/                 # this site + in-repo reference documents
java-connector/       # Maven module io.github.c2j:ogsql-parser-java
```

## Performance {#performance}

Benchmark reports (methodology, raw numbers, and reproduction steps) live in `docs/reports/` in the repository; the headline comparison was collected on Linux x86_64 with Rust 1.96 over 9,612 GaussDB official regression statements × 5 iterations. Note: the ogsql-parser numbers below are from **v0.8.3**, not the current 0.11.1 — treat them as a historical baseline.

| Parser | Runtime | Throughput (q/s) | Median latency | P99 latency | Memory (RSS) |
|--------|---------|------------------|----------------|-------------|--------------|
| **ogsql-parser** | Rust | 356,866 | 1.97 µs | 11.30 µs | 6.2 MB |
| sqlparser-rs 0.52 | Rust | 145,953 | 4.93 µs | 32.47 µs | 5.8 MB |
| pglast 7.14 | C + Python | 28,165 | 29.89 µs | 148.00 µs | 28.0 MB |
| JSqlParser 5.3 | JVM | 843 | 343.38 µs | 1,665.49 µs | 116.2 MB |

On the same corpus ogsql-parser parsed 100% of statements; pglast and JSqlParser failed on openGauss extensions such as `DISTRIBUTE BY`, range partitions, and hint comments. The reports include stress tests (10K-row INSERT, 200-column SELECT, 50-level nesting) and an AST-equivalence comparison across the four parsers. Treat these numbers as environment-specific: re-run the harness before quoting them elsewhere.
