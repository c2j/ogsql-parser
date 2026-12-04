---
title: stdio Protocol
linkTitle: stdio Protocol
description: The serve-stdio NDJSON protocol for embedding the parser as a subprocess.
icon: fa-solid fa-plug
weight: 60
---

`ogsql serve-stdio` (included in the `cli` feature, no extra dependencies) runs a long-lived, line-delimited JSON (NDJSON) request/response channel over stdin/stdout. Java, Python, and Node hosts embed the parser as a subprocess; the design mirrors MCP stdio and LSP while keeping process isolation — a crashing parser child does not take down the host JVM. The authoritative protocol spec lives in the repository at `docs/stdio-protocol.md`; this page summarizes protocol v1. The `version` field returned by `hello` is the crate version of the running binary, so it changes with each release — the example below shows `0.11.1`.

## Transport and framing {#transport}

- One request JSON object per line on stdin; one response JSON object per line on stdout (UTF-8, LF-terminated).
- Newlines inside JSON strings are escaped by the serializer, so "one object per line" is unambiguous.
- A line may be at most 16 MiB; oversized input gets a `LINE_TOO_LONG` response with `id = -1`.
- Requests are processed strictly in order; response order equals request order.
- stdin EOF shuts the server down cleanly (exit code 0).
- All logging goes to stderr and never pollutes the protocol channel.

## Requests and responses {#request-response}

```json
{"id": 1, "op": "parse", "sql": "SELECT 1", "mybatis": true}
```

Success:

```json
{"id": 1, "ok": true, "result": { ... }}
```

Protocol-level failure only:

```json
{"id": 1, "ok": false, "error": {"code": "BAD_PARAM", "message": "missing required param: sql"}}
```

Unknown fields are ignored; missing or mistyped fields follow each op's rules.

> [!IMPORTANT]
> SQL problems are not protocol errors. `parse` answers `ok: true` with a non-empty `result.errors` for invalid SQL (the parser recovers and continues); `validate` answers `ok: true` with `result.valid: false`. `ok: false` is reserved for the protocol errors listed below.

## Operations {#ops}

| op | Required | Optional | `result` |
|----|----------|----------|----------|
| `hello` | — | `client_version` | `version` (crate version), `protocol` (= 1), `ops` |
| `ping` | — | — | `pong: true` |
| `shutdown` | — | — | `bye: true`, then the process exits 0 |
| `parse` | `sql` | `preserve_comments`, `mybatis`, `procedure` | `statements`, `errors`, `query_fingerprints`, `comments` |
| `format` | `sql` | `indent`, `keyword_case`, `comma_style`, `line_width`, `uppercase`, `mybatis`, `no_select_newline`, `no_logical_newline`, `no_semicolon_newline` | `sql` |
| `tokenize` | `sql` | `preserve_comments`, `mybatis` | `tokens` (`{type, value, line, column}`) |
| `validate` | `sql` | `mybatis`, `strict` | `valid`, `statements`, `errors`, `package_errors`, `undefined_variable_errors` |
| `json2sql` | `json` | — | `sql` (multiple statements joined with `;\n`) |

`parse.statements` is an array of StatementInfo objects (including `sql_text`) and can be fed back to `json2sql` unchanged.

## Error codes {#error-codes}

| Code | Meaning |
|------|---------|
| `PROTOCOL_ERROR` | The request line is not valid JSON (id = -1) |
| `LINE_TOO_LONG` | The request line exceeds 16 MiB (id = -1) |
| `UNKNOWN_OP` | Unknown op |
| `BAD_PARAM` | Missing required parameter |
| `NOT_FOUND` | `parse.procedure` named a routine that does not exist |
| `INVALID_SQL` | `format` failed to tokenize its input |
| `TOKENIZE_ERROR` | `tokenize` failed |
| `BAD_JSON` | `json2sql` received invalid JSON |
| `TOO_DEEP` | Parenthesis nesting deeper than 32 levels (guards the recursive-descent parser against stack overflow) |
| `INTERNAL_ERROR` | The request handler panicked; the server loop keeps running |

## Example session {#example-session}

```bash
$ ogsql serve-stdio
{"id":1,"op":"hello"}
{"id":1,"ok":true,"result":{"version":"0.11.1","protocol":1,"ops":["hello","ping","shutdown","parse","format","tokenize","validate","json2sql"]}}
{"id":2,"op":"parse","sql":"SELECT id, name FROM users WHERE status = 'active'"}
{"id":2,"ok":true,"result":{"statements":[{...}],"errors":[],"query_fingerprints":[...],"comments":null}}
{"id":3,"op":"validate","sql":"SELECT FROM"}
{"id":3,"ok":true,"result":{"valid":false,"statements":[],"errors":[{...}],"package_errors":[],"undefined_variable_errors":[]}}
{"id":4,"op":"shutdown"}
{"id":4,"ok":true,"result":{"bye":true}}
```

## Client requirements {#client-requirements}

- Write requests with line buffering and flush per request; keep a dedicated reader thread draining stdout so the pipe never fills and deadlocks.
- Send `hello` first and check `protocol` and the binary version for compatibility.
- Treat process exit (stdout EOF) as a crash and restart the child (exponential backoff recommended), failing in-flight requests.
- On shutdown, send `shutdown`; if it does not exit in time, `destroyForcibly`.

Robustness guarantees built into the server: a paren-nesting check rejects input deeper than 32 levels before parsing (`TOO_DEEP`), each request runs inside `catch_unwind` (a panic becomes `INTERNAL_ERROR` and the loop continues), and the 16 MiB line cap bounds memory use.
