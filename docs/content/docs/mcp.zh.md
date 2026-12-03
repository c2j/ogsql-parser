---
title: MCP 服务器
linkTitle: MCP
description: 将 OGSQL Parser 作为 Model Context Protocol 服务器供 AI 编辑器调用。
icon: fa-solid fa-robot
weight: 50
---

OGSQL Parser 内置 MCP（Model Context Protocol）服务器，Claude Desktop、Cursor 等 AI 工具可以直接解析、格式化、校验 SQL 并执行 lint。`mcp` feature 隐含 `ibatis` 与 `java`，因此 MCP 构建中 XML 与 Java 工具始终可用。

## 构建与运行 {#build}

```bash
cargo build --release --features mcp
./target/release/ogsql-mcp        # stdio 传输
# 或者：ogsql mcp                  （同一个服务器，经 ogsql 二进制启动）
```

服务器通过 stdio 通信：从 stdin 读取请求，向 stdout 写入响应，日志输出到 stderr。

## 可用工具 {#tools}

| 工具 | 说明 | 参数 |
|------|------|------|
| `parse` | 将 SQL 解析为结构化 AST JSON，含错误报告与查询指纹 | `sql` 或 `file_path`（互斥）；可选 `preserve_comments`、`lint` |
| `tokenize` | 将 SQL 分词为带行列位置的类型化 token | `sql`；可选 `summary`（输出聚合统计代替完整列表） |
| `format` | 按关键字大小写与缩进格式化 SQL | `sql` 或 `file_path`；可选 `indent`（2）、`keyword_case`（`preserve`）、`comma_style`（`trailing`）、`line_width`（120）、`uppercase` |
| `validate` | 校验 SQL 语法并报告错误与警告 | `sql` 或 `file_path`；可选 `lint` |
| `json2sql` | 将 AST JSON（`parse` 的输出）还原为 SQL 文本 | `json` |
| `parse_xml` | 解析 iBatis/MyBatis Mapper 并提取 SQL 语句 | `xml`；可选 `java_src`（目录）或 `java_sources`（内联映射）用于参数类型推断、`lint` |
| `parse_java` | 从 Java 源码（字符串字面量、注解、方法调用）提取内嵌 SQL | `source`；可选 `extra_sql_methods`、`extra_sql_var_patterns`、`lint` |

以下行为对照 `src/mcp/mod.rs` 中的工具定义核验：

- `parse`、`format`、`validate` 接受内联文本（`sql`）或文件路径（`file_path`）；支持的扩展名为 `.sql`、`.pck`、`.fnc`、`.prc`。两者必须且只能设置一个。
- `parse_xml` 从 `xml` 参数读取 Mapper 内容（是内容而非路径）；仅在提供 `java_src` 或 `java_sources` 做参数类型推断时才访问文件系统。
- `parse_java` 从 `source` 参数读取 Java 源码文本；不读取文件。
- `format` 同时接受 `keyword_case` 与旧式 `uppercase` 布尔值；`uppercase: true` 优先于 `keyword_case`。

## Claude Desktop 配置 {#claude-desktop}

在 `claude_desktop_config.json` 中添加：

```json
{
  "mcpServers": {
    "ogsql": {
      "command": "/path/to/ogsql-mcp"
    }
  }
}
```

重启后，AI 即可调用上述工具分析与改写 SQL。

## 行为说明 {#behavior-notes}

- 解析错误不会中断会话：`parse` 同时返回 statements 与 `errors` 数组，部分合法的输入依然产出可用的 AST。
- MCP 工具与 CLI、HTTP API 共享同一解析核心；相同输入与选项产生相同结果。
- 服务器本身没有认证——它通过 stdio 在本地运行，继承启动它的宿主进程的权限。
