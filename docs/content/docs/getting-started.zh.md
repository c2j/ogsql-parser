---
title: 快速开始
linkTitle: 快速开始
description: 从源码构建 OGSQL Parser 并完成第一次解析。
icon: fa-solid fa-rocket
weight: 10
---

OGSQL Parser 是单 crate 的 Rust 项目，附带多个二进制目标。所有构建都从仓库根目录用 Cargo 完成，没有独立的文档或服务端子包。

## 环境要求 {#prerequisites}

- Rust 1.71 或更新版本用于核心库（MSRV 为 1.71）。feature 化二进制要求更高：`cli` 需要 Rust 1.74+（clap 4.x），`serve` 需要 1.75+（axum 0.8）。日常开发与 CI 门禁统一使用 `stable` 工具链。
- 全程无需连接数据库：解析器只处理 SQL 文本，自身从不打开文件、套接字或网络连接。

## 安装 {#install}

从源码构建：

```bash
git clone https://github.com/c2j/ogsql-parser.git
cd ogsql-parser
cargo build --release --features cli
# 二进制位于 target/release/ogsql
```

也可以在检出目录中直接安装 CLI：

```bash
cargo install --path . --features cli
```

Windows 7 目标使用另一套基于 nightly 的构建方式，见[参与贡献](/zh/docs/contributing/#windows-7)。

## Feature 开关 {#features}

各能力在编译期选择。核心库（分词器、解析器、AST、格式化器、分析器、Linter）始终包含；每个集成面由独立 feature 控制：

| Feature | 启用内容 |
|---------|---------|
| `cli` | `ogsql` 二进制，含 `parse`、`format`、`validate`、`tokenize`、`json2sql`、`serve-stdio` |
| `ibatis` | iBatis/MyBatis XML Mapper 解析（`parse-xml`、`validate-xml`） |
| `java` | Java 源码 SQL 提取（`parse-java`、`validate-java`） |
| `serve` | HTTP API 服务（Swagger UI 还需 `utoipa-swagger-ui`） |
| `serve-minimal` | 不含 Swagger UI 资源的 HTTP API 服务 |
| `utoipa-swagger-ui` | `/api-docs/swagger-ui` 路由（叠加在 `serve` 上；`full` 不含此 feature） |
| `tui` | `playground` 终端界面 |
| `mcp` | `ogsql-mcp` 二进制与 `ogsql mcp` 子命令（隐含 `ibatis` 与 `java`） |
| `lint-config` | TOML lint 配置文件支持（`cli` 隐含启用） |
| `full` | `cli` + `ibatis` + `java` + `mcp` + `serve` + `tui` |

默认 feature 只包含库本身。`ogsql` 需要 `--features cli`（或任何隐含 `cli` 的 feature，如 `serve`、`full`）。

## 第一条命令 {#first-command}

```bash
echo "SELECT id, name FROM users WHERE status = 'active'" | ogsql parse -j
```

该命令以 JSON 输出 AST。其他接入方式速览：

```bash
# 关键字大写 + 4 空格缩进格式化
echo "select id,name from users where id=1" | ogsql format -u -i 4

# 语法校验；正确时输出 OK，错误时给出行列位置
echo "SELECT FROM" | ogsql validate

# SQL -> JSON -> SQL 往返
echo "SELECT id FROM users WHERE id = 1" | ogsql parse -j | ogsql json2sql
```

> [!NOTE]
> 往返完整保留语义。输出的文本在注释、原始关键字大小写与排版上与输入不同。详见 [SQL 支持范围](/zh/docs/sql-support/#limitations)。

## 下一步 {#next-steps}

- 浏览 [CLI 参考](/zh/docs/cli/)，了解每个子命令与选项。
- 用 `ogsql validate --lint` 开启[反模式检测](/zh/docs/linter/)。
- 通过 [MCP 服务器](/zh/docs/mcp/)把解析器接入 Claude Desktop 或 Cursor。
- 按 [Crate 指南](/zh/docs/library/)在 Rust 项目中使用本库。
