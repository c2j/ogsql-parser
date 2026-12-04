---
title: Crate 指南
linkTitle: Crate 指南
description: 将 ogsql-parser 作为 Rust 库使用——解析、JSON 往返、格式化、语义分析与访问者模式。
icon: fa-solid fa-cube
weight: 70
---

添加依赖：

```toml
[dependencies]
ogsql-parser = "0.11"
# 可选能力：
# ogsql-parser = { version = "0.11", features = ["ibatis", "java"] }
```

核心功能（分词器、解析器、AST、格式化器、分析器、Linter）无需任何 feature。`ibatis`、`java`、`mcp` 模块仅在启用对应 feature 时编译。

本页所有示例都限定在 crate 公开 API 范围内，与 0.11 源码中的函数签名一致。

## 解析 {#parse}

底层两段式 API：

```rust
use ogsql_parser::{Tokenizer, parser::Parser};

let sql = "SELECT id, name FROM users WHERE status = 'active'";
let tokens = Tokenizer::new(sql).tokenize().unwrap(); // Result<Vec<TokenWithSpan>, TokenizerError>
let statements = Parser::new(tokens).parse();          // Vec<Statement>，自带错误恢复
println!("Parsed {} statement(s)", statements.len());
```

`Parser::parse` 直接返回 `Vec<Statement>`：解析问题以 `ParserError` 形式出现在下文的高层 API 里，解析器遇到错误语句后会继续解析后续语句。

高层入口与 `ogsql parse -j` 的 JSON 输出一致：

```rust
use ogsql_parser::{Parser, ParseOptions};

let output = Parser::parse_sql_with_options(sql, ParseOptions::default());
// output.statements: Vec<StatementInfo> —— 每项含 sql_text、起止行列，
//                     Statement 以扁平方式序列化在内
// output.errors:     Vec<ParserError>   —— 错误与警告
// output.comments:   Vec<CommentInfo>   —— 仅在 ParseOptions { preserve_comments: true, .. } 时填充
```

`ParseOptions` 有两个字段：`preserve_comments` 与 `mybatis_params`（MyBatis 占位符支持）。

## JSON 往返 {#json-round-trip}

所有 AST 类型都实现 `serde::Serialize` 与 `serde::Deserialize`，SQL → JSON → SQL 在语义上无损：

```rust
use ogsql_parser::{Tokenizer, Parser, SqlFormatter, Statement};

let sql = "SELECT id, name FROM users WHERE status = 'active'";
let tokens = Tokenizer::new(sql).tokenize().unwrap();
let stmts: Vec<Statement> = Parser::new(tokens).parse();

// AST -> JSON
let json = serde_json::to_string(&stmts).unwrap();

// JSON -> AST
let restored: Vec<Statement> = serde_json::from_str(&json).unwrap();

// AST -> SQL
let formatter = SqlFormatter::new();
let out: Vec<String> = restored.iter().map(|s| formatter.format_statement(s)).collect();
```

往返保留的内容：运算符、表达式、子查询、JOIN、特殊字面量类型（`E''`、`B''`、`X''`、`N''`、dollar-quoted 字符串）、带参数的类型转换、窗口帧、PL/pgSQL 控制流、DDL 约束，以及标识符引号风格。

不保留的内容：注释、空白、原始关键字大小写与排版。输出是与原文语义等价的 SQL，由结构化格式化器排版。详见 [SQL 支持范围：限制](/zh/docs/sql-support/#limitations)。

## 格式化 {#formatting}

有两个格式化器。

`SqlFormatter` 从 AST 做结构化排版（子查询、JOIN、CASE、标量子查询各自独立成行）：

```rust
use ogsql_parser::SqlFormatter;
let text = SqlFormatter::new().format_statement(&stmt);
```

`TokenFormatter` 对解析后的语句应用可配置风格：

```rust
use ogsql_parser::Tokenizer;
use ogsql_parser::token_formatter::{CommaStyle, FormatConfig, KeywordCase, TokenFormatter};

let sql = "select id,name from users where id=1";
let tokens = Tokenizer::new(sql).tokenize().unwrap();
let config = FormatConfig {
    indent_width: 4,
    keyword_case: KeywordCase::Upper,
    comma_style: CommaStyle::Leading,
    line_width: 100,
    ..Default::default()
};
let formatted = TokenFormatter::with_config(sql, tokens, config).format();
```

`FormatConfig` 字段：`indent_width`、`keyword_case`、`comma_style`、`line_width`、`uppercase_keywords`、`semicolon_newline`、`select_newline`、`logical_operator_newline`。

## 语义分析 {#semantic-analysis}

| 函数 | 签名 | 用途 |
|------|------|------|
| `compute_query_fingerprints` | `(&[Statement]) -> Vec<QueryFingerprint>` | 用于 SQL 识别的确定性指纹 |
| `validate_merge_semantics` | `(&[StatementInfo]) -> Vec<MergeSemanticError>` | 检测非确定或非法的 MERGE 模式 |
| `validate_package_consistency` | `(&[StatementInfo]) -> Vec<PackageConsistencyError>` | PACKAGE 与 PACKAGE BODY 不一致 |
| `validate_pl_variables` | `(&PlBlock, &[RoutineParam]) -> Vec<UndefinedVariableError>` | PL 块中未声明的变量 |
| `analyze_transactions` | `(&PlBlock) -> TransactionReport` | PL 块中的 COMMIT/ROLLBACK 模式 |
| `validate_statements` | 导出自 `analyzer::validate` | 对解析结果整体做 PL 变量校验 |

```rust
use ogsql_parser::{Parser, ParseOptions, compute_query_fingerprints, validate_merge_semantics};

let output = Parser::parse_sql_with_options(sql, ParseOptions::default());

for fp in compute_query_fingerprints(
    &output.statements.iter().map(|si| si.statement.clone()).collect::<Vec<_>>(),
) {
    println!("fingerprint: {}", fp.fingerprint);
}

for err in validate_merge_semantics(&output.statements) {
    println!("MERGE problem: {err:?}");
}
```

分析器还提供动态 SQL 分析（`DynamicSqlReport`）、返回游标分析（`analyze_return_cursors`），以及 schema 加载与解析（`load_schema`、`resolve_schema`、`collect_ddl_schema`）。

## 访问者模式 {#visitor}

实现 `Visitor` 并遍历语句；每个方法都有继续遍历的默认实现：

```rust
use ogsql_parser::{Expr, Statement, visitor::{Visitor, VisitorResult, walk_statement}};

struct FunctionCollector {
    functions: Vec<String>,
}

impl Visitor for FunctionCollector {
    fn visit_expr(&mut self, expr: &Expr) -> VisitorResult {
        if let Expr::FunctionCall { name, .. } = expr {
            // ObjectName = Vec<Ident>；Ident.value 是去引号后的文本
            let full = name.iter().map(|i| i.value.as_str()).collect::<Vec<_>>().join(".");
            self.functions.push(full);
        }
        VisitorResult::Continue
    }
}

let mut collector = FunctionCollector { functions: vec![] };
for stmt in &statements {
    walk_statement(&mut collector, stmt);
}
```

`walk_pl_block`、`walk_pl_statement`、`walk_pl_declaration` 以同样方式遍历 PL/pgSQL 函数体。

## iBatis 与 Java 模块 {#ibatis-java}

启用 `features = ["ibatis"]` 后：

```rust
use ogsql_parser::ibatis;

let xml = br#"<mapper namespace="com.example.UserMapper">
    <select id="findById">SELECT * FROM users WHERE id = #{id}</select>
</mapper>"#;

let result = ibatis::parse_mapper_bytes(xml);
// result: ParsedMapper { namespace, statements, errors, .. }
for stmt in &result.statements {
    println!("{}: {}", stmt.id, stmt.flat_sql);
    for param in &stmt.parameters {
        println!("  param {} jdbc_type={:?}", param.name, param.jdbc_type);
    }
}
```

启用 `features = ["ibatis", "java"]` 后，参数 JDBC 类型可从 Java 源码推断：

```rust
let result = ibatis::parse_mapper_bytes_with_java_src(
    xml,
    None,
    vec![std::path::PathBuf::from("/project/src/main/java")],
);
```

`ibatis::parse_mapper_bytes_auto(xml, file_path, &scan_dir)` 自动探测目录下的 Java 源码根；`parse_mapper_bytes_structured` 返回动态 SQL 的 SqlNode 树而非平坦文本。`java` 模块（`ogsql_parser::java`）暴露 `parse-java` 背后的 SQL 提取器。

## 延伸阅读 {#more}

- AST JSON 完整结构：仓库中的 `docs/ast-json-reference.md`。
- 设计说明与 crate 内部细节：仓库中的 `docs/crate-guide.md`。
- 架构总览：[架构](/zh/docs/architecture/)。
