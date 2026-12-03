---
title: MCP Server
linkTitle: MCP
description: Run OGSQL Parser as a Model Context Protocol server for AI editors.
icon: fa-solid fa-robot
weight: 50
---

OGSQL Parser ships an MCP (Model Context Protocol) server so AI tools such as Claude Desktop or Cursor can parse, format, validate, and lint SQL directly. The `mcp` feature implies `ibatis` and `java`, so the XML and Java tools are always present in MCP builds.

## Build and run {#build}

```bash
cargo build --release --features mcp
./target/release/ogsql-mcp        # stdio transport
# or: ogsql mcp                   (same server, via the ogsql binary)
```

The server speaks MCP over stdio; it reads requests from stdin and writes responses to stdout. Logs go to stderr.

## Tools {#tools}

| Tool | Description | Parameters |
|------|-------------|------------|
| `parse` | Parse SQL into structured AST JSON with error reports and query fingerprints | `sql` or `file_path` (mutually exclusive); optional `preserve_comments`, `lint` |
| `tokenize` | Tokenize SQL into typed tokens with line/column positions | `sql`; optional `summary` (aggregated statistics instead of the full list) |
| `format` | Format SQL with keyword casing and indentation | `sql` or `file_path`; optional `indent` (2), `keyword_case` (`preserve`), `comma_style` (`trailing`), `line_width` (120), `uppercase` |
| `validate` | Validate SQL syntax and report errors and warnings | `sql` or `file_path`; optional `lint` |
| `json2sql` | Convert AST JSON (from `parse` output) back to SQL text | `json` |
| `parse_xml` | Parse an iBatis/MyBatis mapper and extract SQL statements | `xml`; optional `java_src` (directory) or `java_sources` (inline map) for parameter type inference, `lint` |
| `parse_java` | Extract embedded SQL from Java source (string literals, annotations, method calls) | `source`; optional `extra_sql_methods`, `extra_sql_var_patterns`, `lint` |

Notes verified against the tool definitions in `src/mcp/mod.rs`:

- `parse`, `format`, and `validate` accept either inline text (`sql`) or a file path (`file_path`); the supported extensions are `.sql`, `.pck`, `.fnc`, `.prc`. Exactly one of the two must be set.
- `parse_xml` reads the mapper from the `xml` parameter (mapper content, not a path) and only touches the filesystem when `java_src` or `java_sources` is provided for parameter type inference.
- `parse_java` takes Java source text in `source`; it does not read files.
- `format` accepts both `keyword_case` and a legacy `uppercase` boolean; `uppercase: true` overrides `keyword_case`.

## Claude Desktop configuration {#claude-desktop}

Add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "ogsql": {
      "command": "/path/to/ogsql-mcp"
    }
  }
}
```

After restarting, the AI can call the tools above to analyze and rewrite SQL.

## Behavior notes {#behavior-notes}

- Parsing errors do not abort the conversation: `parse` returns statements plus an `errors` array, so partially valid input still yields usable ASTs.
- The MCP tools share the same parser core as the CLI and HTTP API; results are identical for identical inputs and options.
- The server has no authentication by design — it runs locally over stdio with the privileges of the host process that launched it.
