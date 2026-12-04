---
title: Crate Guide
linkTitle: Crate Guide
description: Use ogsql-parser as a Rust library — parsing, JSON round-trip, formatting, analysis, and visitors.
icon: fa-solid fa-cube
weight: 70
---

Add the dependency:

```toml
[dependencies]
ogsql-parser = "0.11"
# optional surfaces:
# ogsql-parser = { version = "0.11", features = ["ibatis", "java"] }
```

The core (tokenizer, parser, AST, formatter, analyzer, linter) has no feature requirement. `ibatis`, `java`, and `mcp` modules are compiled only when the matching feature is enabled.

All examples on this page are package-scoped and match the public API signatures in the 0.11 source.

## Parse {#parse}

Low-level, two-phase API:

```rust
use ogsql_parser::{Tokenizer, parser::Parser};

let sql = "SELECT id, name FROM users WHERE status = 'active'";
let tokens = Tokenizer::new(sql).tokenize().unwrap(); // Result<Vec<TokenWithSpan>, TokenizerError>
let statements = Parser::new(tokens).parse();          // Vec<Statement>, error recovery included
println!("Parsed {} statement(s)", statements.len());
```

`Parser::parse` returns a plain `Vec<Statement>`: parse problems surface as `ParserError` items in the higher-level API below, and the parser keeps going after a bad statement.

The high-level entry point mirrors the JSON output of `ogsql parse -j`:

```rust
use ogsql_parser::{Parser, ParseOptions};

let output = Parser::parse_sql_with_options(sql, ParseOptions::default());
// output.statements: Vec<StatementInfo> — each has sql_text, start/end line/col
//                     and the Statement serialized flat
// output.errors:     Vec<ParserError>   — errors and warnings
// output.comments:   Vec<CommentInfo>   — only with ParseOptions { preserve_comments: true, .. }
```

`ParseOptions` has two fields: `preserve_comments` and `mybatis_params` (MyBatis placeholder support).

## JSON round-trip {#json-round-trip}

Every AST type implements `serde::Serialize` and `serde::Deserialize`, so SQL → JSON → SQL is semantically lossless:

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

Preserved across the round trip: operators, expressions, subqueries, joins, special literal types (`E''`, `B''`, `X''`, `N''`, dollar-quoted strings), parameterized type casts, window frames, PL/pgSQL control flow, DDL constraints, and identifier quote styles.

Not preserved: comments, whitespace, original keyword casing, and layout. The output is semantically equivalent SQL, formatted by the structured formatter. See [SQL support: limitations](/docs/sql-support/#limitations).

## Formatting {#formatting}

Two formatters exist.

`SqlFormatter` pretty-prints from the AST with fixed structure (subqueries, JOINs, CASE, and scalar subqueries each on their own lines):

```rust
use ogsql_parser::SqlFormatter;
let text = SqlFormatter::new().format_statement(&stmt);
```

`TokenFormatter` applies a configurable style to a parsed statement:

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

`FormatConfig` fields: `indent_width`, `keyword_case`, `comma_style`, `line_width`, `uppercase_keywords`, `semicolon_newline`, `select_newline`, `logical_operator_newline`.

## Semantic analysis {#semantic-analysis}

| Function | Signature | Purpose |
|----------|-----------|---------|
| `compute_query_fingerprints` | `(&[Statement]) -> Vec<QueryFingerprint>` | Deterministic fingerprints for query identification |
| `validate_merge_semantics` | `(&[StatementInfo]) -> Vec<MergeSemanticError>` | Non-deterministic or invalid MERGE patterns |
| `validate_package_consistency` | `(&[StatementInfo]) -> Vec<PackageConsistencyError>` | PACKAGE vs PACKAGE BODY mismatches |
| `validate_pl_variables` | `(&PlBlock, &[RoutineParam]) -> Vec<UndefinedVariableError>` | Undeclared variables in a PL block |
| `analyze_transactions` | `(&PlBlock) -> TransactionReport` | COMMIT/ROLLBACK patterns in a PL block |
| `validate_statements` | exported from `analyzer::validate` | PL variable validation over parsed statements |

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

The analyzer also exposes dynamic-SQL analysis (`DynamicSqlReport`), return-cursor analysis (`analyze_return_cursors`), and schema loading/resolution (`load_schema`, `resolve_schema`, `collect_ddl_schema`).

## Visitor {#visitor}

Implement `Visitor` and walk statements; every method has a default that continues traversal:

```rust
use ogsql_parser::{Expr, Statement, visitor::{Visitor, VisitorResult, walk_statement}};

struct FunctionCollector {
    functions: Vec<String>,
}

impl Visitor for FunctionCollector {
    fn visit_expr(&mut self, expr: &Expr) -> VisitorResult {
        if let Expr::FunctionCall { name, .. } = expr {
            // ObjectName = Vec<Ident>; Ident.value holds the unquoted text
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

`walk_pl_block`, `walk_pl_statement`, and `walk_pl_declaration` traverse PL/pgSQL bodies the same way.

## iBatis and Java modules {#ibatis-java}

With `features = ["ibatis"]`:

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

With `features = ["ibatis", "java"]`, parameter JDBC types are inferred from Java sources:

```rust
let result = ibatis::parse_mapper_bytes_with_java_src(
    xml,
    None,
    vec![std::path::PathBuf::from("/project/src/main/java")],
);
```

`ibatis::parse_mapper_bytes_auto(xml, file_path, &scan_dir)` detects Java source roots under a directory automatically, and `parse_mapper_bytes_structured` returns the dynamic-SQL SqlNode tree instead of flattened text. The `java` module (`ogsql_parser::java`) exposes the SQL extractor used by `parse-java`.

## Where to read more {#more}

- The full AST JSON shape: `docs/ast-json-reference.md` in the repository.
- Design notes and crate internals: `docs/crate-guide.md` in the repository.
- Architecture overview: [architecture](/docs/architecture/).
