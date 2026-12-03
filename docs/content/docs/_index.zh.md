---
title: 文档
linkTitle: 文档
description: OGSQL Parser 的用户与开发者文档。
icon: fa-solid fa-book-open
weight: 10
cascade:
  type: docs
---

OGSQL Parser（crate 名 `ogsql-parser`）将 openGauss/GaussDB SQL 解析为强类型 AST，并在同一解析核心之上提供格式化、校验与反模式检测。从[快速开始](/zh/docs/getting-started/)入手，再按使用方式选择对应页面：

- [CLI 参考](/zh/docs/cli/) — `ogsql` 命令行工具
- [反模式检测](/zh/docs/linter/) — 61 条规则的 SQL 反模式引擎
- [HTTP API](/zh/docs/http-api/) — `serve` 子命令的 REST 接口
- [MCP 服务器](/zh/docs/mcp/) — 面向 Claude Desktop、Cursor 等 MCP 客户端
- [stdio 协议](/zh/docs/stdio/) — 以子进程方式嵌入解析器
- [Crate 指南](/zh/docs/library/) — 将 `ogsql-parser` 作为 Rust 依赖使用
- [SQL 支持范围](/zh/docs/sql-support/) — 语法覆盖、编码与限制
- [架构](/zh/docs/architecture/) — 设计、代码结构与性能
- [参与贡献](/zh/docs/contributing/) — 构建、测试与 CI 门禁
