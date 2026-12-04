---
title: 架构
linkTitle: 架构
description: 解析流水线、设计决策、代码结构与性能数据。
icon: fa-solid fa-sitemap
weight: 90
---

## 流水线 {#pipeline}

```text
SQL 文本
   │
   ▼
Tokenizer ──▶ Vec<TokenWithSpan> ──▶ Parser（递归下降）──▶ Vec<Statement> / ParseOutput
   │                                                                        │
   │ 多编码解码                                                   serde ◀────┘
   ▼                                                                        ▼
Token 流（可复用）                                                  AST JSON ◀──▶ SQL
                                                                  （json2sql）
```

各消费端——CLI、HTTP API、MCP、stdio、TUI 与 Rust 库——调用同一个核心。feature 开关只决定编译哪些消费端。

## 设计决策 {#design-decisions}

1. **手写递归下降。** 语法直接用 Rust 实现，从源头掌控错误信息、错误恢复与 GaussDB 专有语法快速路径。
2. **表达式使用 Pratt 解析。** 运算符优先级由绑定权值处理，深层嵌套表达式在代码中依然可读。
3. **两段式 Tokenizer + Parser。** Token 流可复用：格式化器、分析器与 Linter 按任务选择基于 AST 或 Token 工作。
4. **AST 全量 serde。** 每个 AST 类型都派生 Serialize 与 Deserialize，这是 JSON 往返与所有 JSON 输出面的基础。
5. **编译期数据表。** 724 个关键字放在完美哈希表中；44 个域共 981 个内置函数以静态数据注册，并带开源/商用归属标记。
6. **单 crate 多二进制。** `ogsql`、`ogsql-mcp` 与测试用 `sqlsmith-harness` 共属同一 package，依赖由 feature 区分。

## 代码结构 {#project-layout}

```text
src/
├── token/            # 分词器、关键字表、编码检测
├── ast/              # AST 类型、PL/pgSQL 类型、访问者
├── parser/           # 分发、select/dml/ddl/plpgsql/expr、函数注册表、Hint 校验
├── formatter/        # 结构化 AST 格式化器
├── token_formatter.rs# 可配置 Token 级格式化器（FormatConfig）
├── analyzer/         # 语义分析、schema、返回游标
├── linter/           # 61 条反模式规则，4 个严重等级
├── ibatis/           # iBatis/MyBatis XML（feature: ibatis）
├── java/             # Java SQL 提取（feature: java）
├── mcp/              # MCP 工具（feature: mcp）
└── bin/              # ogsql（CLI）、ogsql-mcp、serve/（HTTP）、serve_stdio/
tests/                # 集成测试 + 回归 fixture（SQL/XML/Java）
examples/             # 回归执行器与长任务示例脚本
docs/                 # 本站点 + 仓库内参考文档
java-connector/       # Maven 模块 io.github.c2j:ogsql-parser-java
```

## 性能 {#performance}

基准报告（方法论、原始数据与复现步骤）在仓库的 `docs/reports/`；下表关键数据来自 Linux x86_64、Rust 1.96 环境，对 9,612 条 GaussDB 官方回归语句 × 5 次迭代的测量。注意：下表中 ogsql-parser 的数据来自 **v0.8.3**，并非当前 0.11.1——请视为历史基线。

| 解析器 | 运行时 | 吞吐 (q/s) | 中位延迟 | P99 延迟 | 内存 (RSS) |
|--------|--------|-----------|----------|----------|------------|
| **ogsql-parser** | Rust | 356,866 | 1.97 µs | 11.30 µs | 6.2 MB |
| sqlparser-rs 0.52 | Rust | 145,953 | 4.93 µs | 32.47 µs | 5.8 MB |
| pglast 7.14 | C + Python | 28,165 | 29.89 µs | 148.00 µs | 28.0 MB |
| JSqlParser 5.3 | JVM | 843 | 343.38 µs | 1,665.49 µs | 116.2 MB |

在同一语料上 ogsql-parser 的解析成功率为 100%；pglast 与 JSqlParser 在 `DISTRIBUTE BY`、范围分区、Hint 注释等 openGauss 扩展上解析失败。报告还包含压力测试（1 万行 INSERT、200 列 SELECT、50 层嵌套）与四个解析器的 AST 等价性对比。这些数字依赖具体环境：引用前请先在目标环境重跑 harness。
