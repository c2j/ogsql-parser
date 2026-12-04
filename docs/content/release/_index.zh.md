---
title: 发布
linkTitle: 发布
description: ogsql-parser 的版本历史与升级说明。
icon: fa-solid fa-tags
weight: 20
cascade:
  type: release
---

## 当前版本 {#current}

**0.11.1** — `Cargo.toml` 中的当前源码版本。尚未发布到 crates.io 或 Maven Central；发布通过 [`docs/java-developer-guide.md`](https://github.com/c2j/ogsql-parser/blob/main/docs/java-developer-guide.md) 描述的发布流程进行。权威且带版本记录的变更日志是仓库中的 [`CHANGELOG.md`](https://github.com/c2j/ogsql-parser/blob/main/CHANGELOG.md)。

0.11.0 近期亮点：

- Linter：新增 `P024 rownum-pagination`、`C019 commit-inside-loop`、`R013 implicit-join`、`P025 in-subquery-to-exists`、`S009 tautological-condition`。
- Linter 规则现已深入 `CREATE FUNCTION` / `CREATE PROCEDURE` / `PACKAGE BODY` 函数体。
- 解析器：`CREATE PROCEDURE ... LANGUAGE plpgsql AS $$...$$` 在选项先于 AS/IS 时保留函数体；`LIKE`/`ILIKE`/`SIMILAR TO` 模式停止吞掉尾随 `AND`/`OR`。

## 版本策略 {#versioning}

crate 遵循语义化版本；版本号在 `Cargo.toml` 中维护，发布时递增。新增 lint 规则与新增解析能力属于次版本变更；stdio 协议自带 `protocol` 字段（当前为 `1`），仅在不兼容变更时递增。

## 构件来源 {#artifact-sources}

| 构件 | 来源 |
|------|------|
| Rust crate | 本仓库源码（`Cargo.toml` → `0.11.1`）；crates.io 发布在发版时进行 |
| Java 连接器 | `java-connector/` 源码（Maven 模块 `io.github.c2j:ogsql-parser-java`）；Maven Central 发布在发版时进行 |
| 二进制 | 从源码构建；Windows 7 方式见[快速开始](/zh/docs/getting-started/#install)与[参与贡献](/zh/docs/contributing/#windows-7) |
