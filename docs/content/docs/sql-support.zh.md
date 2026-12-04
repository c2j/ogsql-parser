---
title: SQL 支持范围
linkTitle: SQL 支持范围
description: 语法覆盖、字符编码，以及解析器能力的边界。
icon: fa-solid fa-database
weight: 80
---

OGSQL Parser 面向 openGauss/GaussDB 方言（openGauss 基于 PostgreSQL，语法参考 openGauss 的 `gram.y`）。标准 PostgreSQL 语法与 openGauss/GaussDB 扩展、Oracle 兼容语法都在覆盖范围内。

## DML {#dml}

| 语句 | 覆盖情况 |
|------|----------|
| `SELECT` | 完整语法：CTE（WITH）、子查询、窗口函数、PIVOT/UNPIVOT |
| `INSERT` | VALUES、INSERT SELECT、ON CONFLICT、`ON DUPLICATE KEY UPDATE NOTHING` |
| `UPDATE` | SET、FROM、WHERE、RETURNING |
| `DELETE` | WHERE、RETURNING |
| `MERGE` | WHEN MATCHED / NOT MATCHED，附语义校验 |
| `VALUES` 列表 | 支持 |
| Oracle 多表插入 | `INSERT ALL` / `INSERT FIRST` |
| Oracle `(+)` 外连接标记 | 在 AST 中保留 |

## DDL {#ddl}

以下对象家族的 CREATE / ALTER / DROP 均已支持；TRUNCATE、COMMENT ON、GRANT/REVOKE 同样覆盖。

- 表：CREATE TABLE（列、约束、表选项、分区、分布）、CREATE TABLE AS、索引含 GLOBAL INDEX、视图、物化视图及 REFRESH
- 例程：CREATE FUNCTION、PROCEDURE、Oracle 兼容 PACKAGE / PACKAGE BODY、TRIGGER、AGGREGATE、OPERATOR
- 类型：TYPE（复合/枚举/范围）、DOMAIN、CAST、EXTENSION
- 目录对象：SCHEMA、DATABASE、DATABASE LINK、TABLESPACE、SEQUENCE、ROLE / USER / GROUP、SYNONYM（Oracle 兼容）、FOREIGN TABLE / SERVER / FDW、PUBLICATION / SUBSCRIPTION
- GaussDB 专有：NODE、NODE GROUP、RESOURCE POOL、WORKLOAD GROUP、AUDIT / MASKING / RLS POLICY、DATA SOURCE、EVENT、OPERATOR CLASS / FAMILY、STREAM、KEY、DIRECTORY、LANGUAGE、WEAK PASSWORD DICTIONARY、TEXT SEARCH CONFIG / DICTIONARY、CONT QUERY、APP WORKLOAD GROUP MAPPING、MODEL（AI，PREDICT BY）

## PL/pgSQL {#plpgsql}

DO 语句与匿名块（`DECLARE ... BEGIN ... END`）、变量/常量/游标/RECORD/TYPE 声明（含 `%TYPE`、`%ROWTYPE`）、赋值、IF/ELSIF/ELSE、搜索型与简单 CASE、带标签的 LOOP/WHILE/FOR/FOREACH、带 WHEN 的 EXIT/CONTINUE、RETURN、各级别 RAISE、EXECUTE/PERFORM、游标操作（OPEN/FETCH/CLOSE/MOVE）、GET DIAGNOSTICS（含 STACKED）、异常处理器、GOTO、块内事务控制、FORALL 与 PIPE ROW。

## 工具语句 {#utility}

EXPLAIN（含 ANALYZE）、事务（BEGIN/COMMIT/ROLLBACK/SAVEPOINT）、COPY、VACUUM/REINDEX/CLUSTER/ANALYZE、SET/SHOW/RESET、CALL、PREPARE/EXECUTE/DEALLOCATE、LOCK、DECLARE CURSOR/FETCH/CLOSE、CHECKPOINT、DISCARD、LISTEN/NOTIFY/UNLISTEN，以及更多 openGauss/GaussDB 专有语句（TIMECAPSULE、PURGE、SHRINK、EXECUTE DIRECT、SECURITY LABEL、EXPDP/IMPDP、PREDICT BY、COMPILE 等）。

## 字符编码 {#encodings}

分词器自动检测并转换输入文件编码，CLI 无需配置：

| 编码 | 说明 |
|------|------|
| UTF-8 | 默认 |
| UTF-16 | |
| GB18030 | 中文（涵盖 GB2312 与 GBK） |
| BIG5 | 繁体中文 |
| EUC-JP | 日语 |
| EUC-KR | 韩语 |

## 关键字与内置函数 {#keywords-and-functions}

- 编译期关键字表（`src/token/keyword.rs`）含 724 个关键字。
- 函数注册表（`src/parser/function_registry.rs`）含 44 个函数域共 981 个内置函数，并逐函数标注开源 openGauss 与商用 GaussDB 的归属。注册表支撑 `validate --strict`（未定义函数检测）。C001 未知 Hint 规则与注册表无关：它对照 `src/parser/hint_validator.rs` 中的 `KNOWN_HINTS` 表校验 Hint 名称。

## 能力边界 {#limitations}

如实说明工具的边界：

- **仅静态分析。** 本工具从不连接数据库。校验与 lint 是基于文本与可选 schema JSON 的静态分析：无法验证真实执行计划、索引或数据量，"validate 通过"也不保证语句能实际执行。
- **往返保留语义，文本排版会变。** 注释、空白、关键字大小写与原始排版在 SQL → JSON → SQL 中不保留。
- **动态标签展开是代表性的。** iBatis 的 `<if>` 分支全部展开；`<foreach>` 只生成一次代表性展开——输出面向分析与迁移评审。
- **严格模式可能误报。** `validate --strict` 会标记一切不在内置注册表与当前输入中的函数调用；引用了外部模块函数的 SQL 需要 `--schema-json` 或预先扫描依赖文件。
- **嵌套深度守卫。** 递归下降解析器对极深括号嵌套会栈溢出；`serve-stdio` 因此在解析前拒绝超过 32 层的输入并返回 `TOO_DEEP`。
- **方言范围。** 解析器面向 openGauss/GaussDB。MySQL 专有或其他方言语法只在 GaussDB 本身接受的范围内被接受。
- **stdio 协议行上限。** `serve-stdio` 拒绝超过 16 MiB 的请求行（`LINE_TOO_LONG`）。
