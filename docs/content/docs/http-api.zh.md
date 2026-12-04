---
title: HTTP API
linkTitle: HTTP API
description: ogsql serve 的 REST 端点、请求体与错误格式。
icon: fa-solid fa-server
weight: 40
---

`ogsql serve` 通过 HTTP 暴露解析器能力。使用 `--features serve` 或 `--features serve-minimal`（不含 Swagger UI 资源的精简二进制）构建：

```bash
cargo build --release --features serve,utoipa-swagger-ui   # 含 Swagger UI
cargo build --release --features serve-minimal             # 无 Swagger UI
ogsql serve
```

`/api-docs/swagger-ui` 路由由 `utoipa-swagger-ui` feature 控制，`serve` 本身并不启用它。

## 启动服务 {#start-server}

```bash
ogsql serve                       # 默认：127.0.0.1:8080
ogsql serve --host 0.0.0.0 --port 8080
```

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `--host` | `127.0.0.1` | 监听地址 |
| `--port` | `8080` | TCP 端口 |

> [!WARNING]
> 该 API 没有认证，也没有限流。默认只监听回环地址 `127.0.0.1`；若要暴露到共享网卡，请自行在前面加上认证与网络控制。

XML 与 Java 端点随 feature 编译：`ibatis` 提供 `/api/parse-xml` 与 `/api/validate-xml`；`java` 提供 `/api/parse-java` 与 `/api/validate-java`。

## 端点列表 {#endpoints}

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/health` | 健康检查，返回 crate 版本号 |
| POST | `/api/parse` | SQL → AST JSON |
| POST | `/api/json2sql` | AST JSON → SQL |
| POST | `/api/format` | SQL → 格式化 SQL |
| POST | `/api/tokenize` | SQL → token 列表 |
| POST | `/api/validate` | 语法 + 语义检查 + 可选 lint |
| POST | `/api/parse-xml` | iBatis/MyBatis XML → 提取的 SQL [feature: ibatis] |
| POST | `/api/validate-xml` | XML 校验 + lint [feature: ibatis] |
| POST | `/api/parse-java` | Java 源码 → 提取的 SQL [feature: java] |
| POST | `/api/validate-java` | Java 源码校验 + lint [feature: java] |
| GET | `/api-docs/openapi.json` | OpenAPI 规范 |
| GET | `/api-docs/swagger-ui` | Swagger UI（feature：`serve` + `utoipa-swagger-ui`） |

Swagger UI 资源在编译期嵌入二进制，服务运行无需外网。

## 请求示例 {#request-examples}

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

`POST /api/parse` 接受 `{"sql": "...", "lint": true, "lint_config": {...}}`；`POST /api/validate` 接受 `{"sql": "...", "strict": true, "lint": true}`。

## format 参数 {#format-params}

`POST /api/format` 请求体字段：

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `sql` | string | — | 必填；待格式化的 SQL |
| `indent` | number | `2` | 缩进空格数 |
| `keyword_case` | string | `"preserve"` | `preserve`、`upper`、`lower` |
| `comma_style` | string | `"trailing"` | `trailing`、`leading` |
| `line_width` | number | `120` | 最大行宽 |
| `uppercase` | boolean | `false` | `keyword_case: "upper"` 的快捷方式 |
| `mybatis` | boolean | `false` | 保留 MyBatis 占位符 |
| `no_select_newline` | boolean | `false` | SELECT 列不逐列换行 |
| `no_logical_newline` | boolean | `false` | AND/OR 不换行 |
| `no_semicolon_newline` | boolean | `false` | 分号不单独成行 |

## Lint 配置 {#lint-config}

在 `/api/parse` 或 `/api/validate` 上设置 `"lint": true` 时，可用 `lint_config` 对象自定义规则行为：

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `min_level` | string | `"suggestion"` | `prohibition`、`performance`、`caution`、`suggestion` |
| `min_confidence` | string | `"partial"` | `full`、`partial` |
| `suppress` | string[] | `[]` | 禁用的规则 ID |
| `in_list_threshold` | number | `500` | P003 IN 列表阈值 |
| `subquery_depth_limit` | number | `3` | P014 嵌套深度阈值 |
| `non_equi_join_limit` | number | `2` | P007 非等值 JOIN 阈值 |

完整配置模型见[反模式检测](/zh/docs/linter/#config-file)。

## 错误响应 {#errors}

错误使用正确的 HTTP 状态码与 JSON 响应体：

| 状态码 | 含义 |
|--------|------|
| 400 | 无效 JSON 或缺少必填字段 |
| 404 | 资源不存在（例如 `procedure` 过滤没有匹配） |
| 422 | 输入分词或解析失败 |
| 500 | 服务器内部错误 |

响应体形如 `{"error": "bad_request", "message": "..."}`。
