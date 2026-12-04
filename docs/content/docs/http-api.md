---
title: HTTP API
linkTitle: HTTP API
description: The ogsql serve REST endpoints, request bodies, and error format.
icon: fa-solid fa-server
weight: 40
---

`ogsql serve` exposes the parser over HTTP. Build with `--features serve` or `--features serve-minimal` (a smaller binary without the Swagger UI asset):

```bash
cargo build --release --features serve,utoipa-swagger-ui   # includes Swagger UI
cargo build --release --features serve-minimal             # no Swagger UI
ogsql serve
```

The `/api-docs/swagger-ui` route is gated behind the `utoipa-swagger-ui` feature, which `serve` alone does not enable.

## Starting the server {#start-server}

```bash
ogsql serve                       # default: 127.0.0.1:8080
ogsql serve --host 0.0.0.0 --port 8080
```

| Option | Default | Description |
|--------|---------|-------------|
| `--host` | `127.0.0.1` | Bind address |
| `--port` | `8080` | TCP port |

> [!WARNING]
> The API has no authentication and no rate limiting. The default binds to the loopback address `127.0.0.1`; if you expose it on a shared interface, put your own auth and network controls in front of it.

Endpoints for XML and Java are compiled in only when the corresponding feature is: `ibatis` adds `/api/parse-xml` and `/api/validate-xml`; `java` adds `/api/parse-java` and `/api/validate-java`.

## Endpoints {#endpoints}

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/health` | Health check, returns the crate version |
| POST | `/api/parse` | SQL → AST JSON |
| POST | `/api/json2sql` | AST JSON → SQL |
| POST | `/api/format` | SQL → formatted SQL |
| POST | `/api/tokenize` | SQL → token list |
| POST | `/api/validate` | Syntax + semantic checks + optional lint |
| POST | `/api/parse-xml` | iBatis/MyBatis XML → extracted SQL [feature: ibatis] |
| POST | `/api/validate-xml` | XML validation with lint [feature: ibatis] |
| POST | `/api/parse-java` | Java source → extracted SQL [feature: java] |
| POST | `/api/validate-java` | Java source validation with lint [feature: java] |
| GET | `/api-docs/openapi.json` | OpenAPI specification |
| GET | `/api-docs/swagger-ui` | Swagger UI (features: `serve` + `utoipa-swagger-ui`) |

Swagger UI assets are embedded at compile time — the server needs no internet access.

## Request examples {#request-examples}

```bash
curl -X POST http://127.0.0.1:8080/api/parse \
  -H "Content-Type: application/json" \
  -d '{"sql": "SELECT id, name FROM users WHERE id = 1"}'

curl -X POST http://127.0.0.1:8080/api/format \
  -H "Content-Type: application/json" \
  -d '{"sql": "select id,name from users", "indent": 4, "keyword_case": "upper"}'

curl -X POST http://127.0.0.1:8080/api/validate \
  -H "Content-Type: application/json" \
  -d '{"sql": "SELECT FROM"}'
```

`POST /api/parse` accepts `{"sql": "...", "lint": true, "lint_config": {...}}`; `POST /api/validate` accepts `{"sql": "...", "strict": true, "lint": true}`.

## Format parameters {#format-params}

`POST /api/format` request body fields:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `sql` | string | — | Required; the SQL to format |
| `indent` | number | `2` | Indentation width |
| `keyword_case` | string | `"preserve"` | `preserve`, `upper`, `lower` |
| `comma_style` | string | `"trailing"` | `trailing`, `leading` |
| `line_width` | number | `120` | Maximum line width |
| `uppercase` | boolean | `false` | Shorthand for `keyword_case: "upper"` |
| `mybatis` | boolean | `false` | Preserve MyBatis placeholders |
| `no_select_newline` | boolean | `false` | Keep SELECT columns on one line |
| `no_logical_newline` | boolean | `false` | Keep AND/OR inline |
| `no_semicolon_newline` | boolean | `false` | Keep semicolons inline |

## Lint configuration {#lint-config}

When `"lint": true` is set on `/api/parse` or `/api/validate`, a `lint_config` object customizes rule behavior:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `min_level` | string | `"suggestion"` | `prohibition`, `performance`, `caution`, `suggestion` |
| `min_confidence` | string | `"partial"` | `full`, `partial` |
| `suppress` | string[] | `[]` | Rule IDs to disable |
| `in_list_threshold` | number | `500` | P003 IN-list threshold |
| `subquery_depth_limit` | number | `3` | P014 nesting threshold |
| `non_equi_join_limit` | number | `2` | P007 non-equi join threshold |

See the [linter page](/docs/linter/#config-file) for the full configuration model.

## Error responses {#errors}

Errors use proper HTTP status codes with a JSON body:

| Status | Meaning |
|--------|---------|
| 400 | Invalid JSON or missing required field |
| 404 | Resource not found (for example, a `procedure` filter that matches nothing) |
| 422 | Tokenization or parse failure of the input |
| 500 | Internal server error |

Body shape: `{"error": "bad_request", "message": "..."}`.
