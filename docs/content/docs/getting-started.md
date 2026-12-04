---
title: Getting Started
linkTitle: Getting Started
description: Build the OGSQL Parser from source and run your first parse.
icon: fa-solid fa-rocket
weight: 10
---

OGSQL Parser is a single-crate Rust project with several binary targets. Everything is built with Cargo from the repository root; there is no separate docs or server package.

## Prerequisites {#prerequisites}

- Rust 1.71 or newer for the core library (the MSRV is 1.71). Feature-gated binaries need more: `cli` requires Rust 1.74+ (clap 4.x) and `serve` requires 1.75+ (axum 0.8). A plain `stable` toolchain is used for all development and CI gates.
- No database connection is needed at any point: the parser works on SQL text only and never opens files, sockets, or network connections by itself.

## Install {#install}

Build from source:

```bash
git clone https://github.com/c2j/ogsql-parser.git
cd ogsql-parser
cargo build --release --features cli
# binary: target/release/ogsql
```

Or install the CLI directly from a checkout:

```bash
cargo install --path . --features cli
```

Windows 7 targets use a separate nightly-based build; see [contributing](/docs/contributing/#windows-7).

## Feature flags {#features}

Capabilities are selected at compile time. The core library (tokenizer, parser, AST, formatter, analyzer, linter) is always included; each integration surface is behind a feature:

| Feature | Enables |
|---------|---------|
| `cli` | `ogsql` binary with `parse`, `format`, `validate`, `tokenize`, `json2sql`, `serve-stdio` |
| `ibatis` | iBatis/MyBatis XML mapper parsing (`parse-xml`, `validate-xml`) |
| `java` | Java source SQL extraction (`parse-java`, `validate-java`) |
| `serve` | HTTP API server (Swagger UI needs `utoipa-swagger-ui` too) |
| `serve-minimal` | HTTP API server without the Swagger UI asset |
| `utoipa-swagger-ui` | `/api-docs/swagger-ui` route (add to `serve`; `full` does not include it) |
| `tui` | `playground` terminal UI |
| `mcp` | `ogsql-mcp` binary and the `ogsql mcp` subcommand (implies `ibatis` and `java`) |
| `lint-config` | TOML lint configuration file support (implied by `cli`) |
| `full` | `cli` + `ibatis` + `java` + `mcp` + `serve` + `tui` |

The default feature set is the library only. `ogsql` requires `--features cli` (or any feature that implies it, such as `serve` or `full`).

## First command {#first-command}

```bash
echo "SELECT id, name FROM users WHERE status = 'active'" | ogsql parse -j
```

This prints the AST as JSON. A quick tour of the other surfaces:

```bash
# Format with uppercase keywords and 4-space indent
echo "select id,name from users where id=1" | ogsql format -u -i 4

# Validate; prints OK, or errors with line/column positions
echo "SELECT FROM" | ogsql validate

# SQL -> JSON -> SQL round trip
echo "SELECT id FROM users WHERE id = 1" | ogsql parse -j | ogsql json2sql
```

> [!NOTE]
> Round trips preserve semantics exactly. The output text differs from the input in comments, original keyword casing, and layout. See [SQL support](/docs/sql-support/#limitations).

## Next steps {#next-steps}

- Browse the [CLI reference](/docs/cli/) for every command and flag.
- Turn on the [linter](/docs/linter/) with `ogsql validate --lint`.
- Wire the parser into Claude Desktop or Cursor with the [MCP server](/docs/mcp/).
- Use the crate from Rust with the [crate guide](/docs/library/).
