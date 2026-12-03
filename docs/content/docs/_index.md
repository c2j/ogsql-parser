---
title: Documentation
linkTitle: Docs
description: User and developer documentation for the OGSQL Parser.
icon: fa-solid fa-book-open
weight: 10
cascade:
  type: docs
---

OGSQL Parser (crate `ogsql-parser`) parses openGauss/GaussDB SQL into a typed AST and offers formatting, validation, and anti-pattern linting over one shared parser core. Start with [getting started](/docs/getting-started/), then pick the surface that matches how you want to use it:

- [CLI reference](/docs/cli/) — the `ogsql` command-line tool
- [Linter](/docs/linter/) — the 61-rule SQL anti-pattern engine
- [HTTP API](/docs/http-api/) — the `serve` REST endpoints
- [MCP server](/docs/mcp/) — for Claude Desktop, Cursor, and other MCP clients
- [stdio protocol](/docs/stdio/) — embed the parser as a subprocess
- [Crate guide](/docs/library/) — use `ogsql-parser` as a Rust dependency
- [SQL support](/docs/sql-support/) — syntax coverage, encodings, and limitations
- [Architecture](/docs/architecture/) — design, layout, and performance
- [Contributing](/docs/contributing/) — build, test, and CI gates
