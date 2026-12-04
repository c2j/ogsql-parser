---
title: stdio 协议
linkTitle: stdio 协议
description: serve-stdio 的 NDJSON 协议，用于以子进程方式嵌入解析器。
icon: fa-solid fa-plug
weight: 60
---

`ogsql serve-stdio`（属 `cli` feature，无额外依赖）在 stdin/stdout 上提供长连接的换行分隔 JSON（NDJSON）请求/响应通道。Java、Python、Node 宿主以子进程方式嵌入解析器；设计对齐 MCP stdio 与 LSP，同时保留进程隔离——解析器子进程崩溃不影响宿主 JVM。权威协议规范在仓库的 `docs/stdio-protocol.md`；本页概述 protocol v1。`hello` 返回的 `version` 字段是运行中二进制的 crate 版本，会随每次发布变化——下例显示 `0.11.1`。

## 传输与帧 {#transport}

- stdin 每行一个请求 JSON 对象；stdout 每行一个响应 JSON 对象（UTF-8，LF 结尾）。
- JSON 字符串内的换行由序列化器转义，"一行一对象"没有歧义。
- 单行上限 16 MiB；超限响应 `LINE_TOO_LONG`（id = -1）。
- 服务端严格按序处理；响应顺序等于请求顺序。
- stdin 关闭（EOF）时服务正常退出（退出码 0）。
- 所有日志输出到 stderr，不污染协议通道。

## 请求与响应 {#request-response}

```json
{"id": 1, "op": "parse", "sql": "SELECT 1", "mybatis": true}
```

成功：

```json
{"id": 1, "ok": true, "result": { ... }}
```

仅协议层故障：

```json
{"id": 1, "ok": false, "error": {"code": "BAD_PARAM", "message": "missing required param: sql"}}
```

未知字段忽略；字段缺失或类型错误按各 op 的规则处理。

> [!IMPORTANT]
> SQL 层面的问题不属于协议错误。`parse` 对非法 SQL 返回 `ok: true` 且 `result.errors` 非空（解析器带错误恢复继续解析）；`validate` 返回 `ok: true` 且 `result.valid: false`。`ok: false` 仅用于下表的协议错误。

## 操作一览 {#ops}

| op | 必需参数 | 可选参数 | `result` |
|----|----------|----------|----------|
| `hello` | — | `client_version` | `version`（crate 版本）、`protocol`（= 1）、`ops` |
| `ping` | — | — | `pong: true` |
| `shutdown` | — | — | `bye: true`，随后进程退出 0 |
| `parse` | `sql` | `preserve_comments`、`mybatis`、`procedure` | `statements`、`errors`、`query_fingerprints`、`comments` |
| `format` | `sql` | `indent`、`keyword_case`、`comma_style`、`line_width`、`uppercase`、`mybatis`、`no_select_newline`、`no_logical_newline`、`no_semicolon_newline` | `sql` |
| `tokenize` | `sql` | `preserve_comments`、`mybatis` | `tokens`（`{type, value, line, column}`） |
| `validate` | `sql` | `mybatis`、`strict` | `valid`、`statements`、`errors`、`package_errors`、`undefined_variable_errors` |
| `json2sql` | `json` | — | `sql`（多条语句以 `;\n` 连接） |

`parse.statements` 是 StatementInfo 数组（含 `sql_text`），可以原样回传给 `json2sql`。

## 错误码 {#error-codes}

| 错误码 | 含义 |
|--------|------|
| `PROTOCOL_ERROR` | 请求不是合法 JSON（id = -1） |
| `LINE_TOO_LONG` | 请求行超过 16 MiB（id = -1） |
| `UNKNOWN_OP` | 未知 op |
| `BAD_PARAM` | 缺少必需参数 |
| `NOT_FOUND` | `parse.procedure` 指定的过程/函数不存在 |
| `INVALID_SQL` | `format` 分词失败 |
| `TOKENIZE_ERROR` | `tokenize` 分词失败 |
| `BAD_JSON` | `json2sql` 输入 JSON 无效 |
| `TOO_DEEP` | 括号嵌套超过 32 层（防止递归下降解析器栈溢出） |
| `INTERNAL_ERROR` | 请求处理发生 panic；服务循环继续运行 |

## 示例会话 {#example-session}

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

## 客户端要求 {#client-requirements}

- 以行缓冲 + 每请求 flush 的方式写入 stdin；用独立线程持续读取 stdout，防止管道缓冲区满导致死锁。
- 启动后先发 `hello`，校验 `protocol` 与二进制版本兼容。
- 进程退出（stdout EOF）视为崩溃并重启子进程（建议指数退避），将在途请求标记失败。
- 关闭时先发 `shutdown`；超时未退出再 `destroyForcibly`。

服务端内置的健壮性保障：解析前做括号深度检查，超过 32 层直接返回 `TOO_DEEP`；每个请求包在 `catch_unwind` 中（panic 转为 `INTERNAL_ERROR`，循环继续）；16 MiB 行上限约束内存占用。
