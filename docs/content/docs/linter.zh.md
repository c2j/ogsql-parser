---
title: SQL 反模式检测
linkTitle: 反模式检测
description: 61 条规则、四个严重等级，支持 TOML 配置与依赖 schema 的检查。
icon: fa-solid fa-list-check
weight: 30
---

Linter（`SqlLinter`）对解析后的 SQL 做静态反模式检查。凡设置了 `--lint` 的命令都会执行：`parse`、`validate`、`parse-xml`、`validate-xml`、`parse-java`、`validate-java`。共 61 条规则，多数面向 GaussDB 迁移与性能陷阱。

> [!NOTE]
> Lint 结果是建议性的：它不改变 CLI 退出码，且 Linter 是启发式工具——部分规则需要 schema 上下文才能确定，缺失时会跳过或以较低可信度报告。

## 快速开始 {#quick-start}

```bash
# 批量扫描 SQL 文件目录并输出统计
ogsql validate -d ./sql-files --lint --stats

# 只报告 Prohibition 与 Performance 级别
ogsql validate -d ./sql-files --lint --min-level performance

# 只报告 Linter 有完全把握的结果
ogsql validate -d ./sql-files --lint --min-confidence full

# 禁用指定规则
ogsql validate -d ./sql-files --lint --suppress R001,S007

# 使用配置文件
ogsql validate -d ./sql-files --lint --lint-config ./.ogsql-lint.toml
```

检查 WHERE 子句中索引敏感模式的规则（R005、R006、S007）与检查对象属性的规则（P012、P017）会使用 `--schema-json` 加载或自动从 DDL 提取的 schema；没有 schema 上下文时会跳过或以较低可信度报告。

## 严重等级 {#severity-levels}

每条结果属于四级之一，按从高到低排序：

| 等级 | 含义 |
|------|------|
| Prohibition | 违反 GaussDB 编码规范，可能有正确性或安全风险 |
| Performance | 可识别的性能陷阱，有明确的改写方案 |
| Caution | 语法合法但容易出错，需结合上下文判断 |
| Suggestion | 改善可维护性与健壮性，不影响正确性 |

每条结果携带等级、规则 ID、规则名、位置与消息；JSON 与 CSV 输出字段一致。

## 命令行选项 {#cli-options}

Lint 选项均为全局选项（见 [CLI 参考](/zh/docs/cli/#global-options)）。可通过命令行调节的阈值：

| 选项 | 默认值 | 影响规则 |
|------|--------|---------|
| `--in-list-threshold` | `500` | P003 |
| `--subquery-depth-limit` | `3` | P014 |
| `--non-equi-join-limit` | `2` | P007 |

其余阈值只能通过[配置文件](#config-file)调整。优先级：命令行选项覆盖配置文件，配置文件覆盖默认值。

## 配置文件 {#config-file}

`LintConfig` 按以下顺序加载第一个找到的文件：

1. 当前工作目录下的 `.ogsql-lint.toml`
2. `~/.config/ogsql/lint.toml`（XDG 约定）

```toml
# .ogsql-lint.toml
min_level = "caution"        # 只报告 Caution 及以上
min_confidence = "full"      # 排除部分可信度结果
suppress = ["R001", "S007"]  # 禁用 SELECT * 与字面量类型转换建议
in_list_threshold = 200      # P003
subquery_depth_limit = 5     # P014
sql_length_limit = 4096      # S008
non_equi_join_limit = 3      # P007
group_by_column_limit = 10   # R002
max_insert_values_rows = 65535  # C018
foreach_estimated_rows = 1000   # C018（iBatis <foreach> 变体）
```

## 规则清单 {#rule-list}

全部 61 条规则，按规则 ID 前缀分组。每条规则的等级以 lint 输出为准；编号不连续，部分编号预留给未来规则。

### R 系列 {#rules-r}

GaussDB 编码规范与索引敏感模式。

| ID | 名称 | 说明 |
|----|------|------|
| R001 | `select-star` | 仅允许最外层 `SELECT *`；嵌套子查询必须显式列出列名 |
| R002 | `large-column-sort` | GROUP BY / ORDER BY 列数过多可能引发性能问题 |
| R003 | `lock-table` | LOCK TABLE 可能造成死锁风险 |
| R004 | `drop-cascade` | `DROP ... CASCADE` 可能误删依赖对象 |
| R005 | `implicit-type-conversion` | WHERE 中的隐式类型转换可能使索引失效（依赖 schema） |
| R006 | `function-on-where-column` | WHERE 中对列包裹函数会导致索引失效 |
| R007 | `like-leading-wildcard` | LIKE 前导通配符使索引失效并触发全表扫描 |
| R008 | `same-table-column-compare` | WHERE 中同表列比较可能无法正确使用索引 |
| R009 | `scalar-subquery-in-select` | SELECT 列表中的标量子查询每行执行一次 |
| R010 | `function-side-effect` | 函数中不应包含 DML 或事务控制语句 |
| R011 | `order-by-distinct-mismatch` | 使用 DISTINCT 时，ORDER BY 列必须出现在 SELECT 列表中 |
| R012 | `order-by-group-by-mismatch` | 使用 GROUP BY 时，ORDER BY 列必须出现在 SELECT 列表中 |
| R013 | `implicit-join` | Oracle 风格逗号 FROM 可读性差；改用 ANSI JOIN |

### P 系列 {#rules-p}

有明确改写方案的性能陷阱。

| ID | 名称 | 说明 |
|----|------|------|
| P001 | `union-without-all` | UNION 未加 ALL 会执行不必要的去重排序 |
| P002 | `not-in-subquery` | NOT IN（子查询）性能差且 NULL 值导致结果不符预期；考虑 NOT EXISTS |
| P003 | `in-list-too-large` | 过大的 IN 列表解析缓慢；考虑 JOIN 或临时表 |
| P004 | `or-to-union-all` | WHERE 顶层 OR 可能使优化器放弃索引；考虑 UNION ALL |
| P005 | `now-function-non-pushable` | now() 等时间戳函数在分布式查询中不可下推 |
| P006 | `count-star-large-table` | 大表上的 COUNT(*) 很慢；考虑近似统计 |
| P007 | `too-many-non-equi-joins` | 过多非等值 JOIN 条件降低查询性能 |
| P008 | `group-by-without-hashagg` | GROUP BY 未加 hash_agg 提示时可能需要调大 work_mem |
| P009 | `function-instead-of-case` | NVL/NVL2/DECODE/IIF 可用 CASE 替代以获得更好性能 |
| P010 | `multi-column-update-subquery` | 多列 UPDATE 子查询效率低；考虑基于 JOIN 的 UPDATE |
| P011 | `correlated-subquery` | 关联子查询可能每行执行一次；改写为等值 JOIN |
| P012 | `unnecessary-distinct` | 结果已唯一时 DISTINCT 可能多余（依赖 schema） |
| P013 | `cartesian-product` | 缺少 JOIN 条件或显式 CROSS JOIN 会产生笛卡尔积 |
| P014 | `deeply-nested-subquery` | 深层嵌套子查询降低性能；考虑 CTE 或临时表 |
| P015 | `range-equals-same-value` | BETWEEN 上下界相同应简化为等值条件 |
| P016 | `update-from-no-join-condition` | UPDATE FROM 无 WHERE 可能按笛卡尔积更新 |
| P017 | `merge-without-unique-index` | MERGE 的 ON 条件需要唯一索引保证确定性（依赖 schema） |
| P018 | `insert-select-no-columns` | INSERT ... SELECT 未指定目标列时依赖列顺序 |
| P019 | `multi-table-update` | 多表 UPDATE 可能产生非预期结果；拆分为单表 UPDATE |
| P020 | `insert-all-multi-table` | INSERT ALL/FIRST 多表插入应评估是否可简化 |
| P021 | `row-by-row-insert-in-loop` | PL/pgSQL 循环内逐行 INSERT 应改用 FORALL 批量操作 |
| P022 | `explain-in-production` | EXPLAIN 语句不应出现在生产代码中 |
| P023 | `connect-by-performance` | CONNECT BY 在大数据量或深递归时可能严重退化；考虑 WITH RECURSIVE |
| P024 | `rownum-pagination` | ROWNUM 是 Oracle 专有伪列；改用 LIMIT/OFFSET 或 FETCH FIRST |
| P025 | `in-subquery-to-exists` | 正向 IN（子查询）可能不如 EXISTS 或 JOIN |

### C 系列 {#rules-c}

语法合法但需结合上下文判断。

| ID | 名称 | 说明 |
|----|------|------|
| C001 | `hint-unknown` | GaussDB 会静默忽略未知 Hint |
| C005 | `hint-contradictory` | 相互矛盾或互斥的 Hint 可能导致非预期行为 |
| C006 | `hint-table-not-in-from` | Hint 引用的表不在 FROM 子句中 |
| C007 | `update-without-where` | 无 WHERE 的 UPDATE 可能影响全表数据 |
| C008 | `delete-without-where` | 无 WHERE 的 DELETE 会删除全表数据 |
| C009 | `insert-no-column-list` | INSERT 未指定列名时依赖表定义顺序 |
| C010 | `unlogged-table` | UNLOGGED TABLE 在崩溃或故障切换时丢失数据 |
| C011 | `goto-statement` | GOTO 违背结构化编程；改用 IF/EXIT/CONTINUE |
| C012 | `execute-concat-sql-injection` | EXECUTE IMMEDIATE 拼接字符串有注入风险；改用 USING 参数化 |
| C013 | `exception-swallow` | WHEN OTHERS 未重新抛出异常会静默吞错 |
| C014 | `pl-commit-rollback` | PL/pgSQL 块内 COMMIT/ROLLBACK 使事务控制复杂化 |
| C015 | `select-for-update-blocking` | FOR UPDATE 未加 NOWAIT/SKIP LOCKED 可能长时间阻塞 |
| C016 | `autonomous-transaction` | PRAGMA AUTONOMOUS_TRANSACTION 创建独立事务，开销大 |
| C017 | `raise-in-exception-clears-variables` | EXCEPTION 块中的 RAISE 会清空局部变量（含 OUT 参数） |
| C018 | `excessive-insert-values` | INSERT VALUES 行数×列数超过阈值（默认 65535）；拆批或改用 COPY |
| C019 | `commit-inside-loop` | PL/pgSQL 循环内 COMMIT/ROLLBACK 破坏原子性且影响性能 |

### S 系列 {#rules-s}

可维护性与健壮性建议。

| ID | 名称 | 说明 |
|----|------|------|
| S001 | `delete-full-table-use-truncate` | 全表 DELETE 可改用 TRUNCATE |
| S002 | `limit-offset-use-cursor` | OFFSET 分页在大偏移时性能差；考虑游标翻页 |
| S005 | `prefer-percent-type` | PL/pgSQL 变量建议用 %TYPE / %ROWTYPE 锚定 |
| S006 | `limit-without-order-by` | LIMIT 无 ORDER BY 时结果顺序不确定 |
| S007 | `explicit-type-for-literals` | WHERE 中的字符串常量应显式转型（依赖 schema） |
| S008 | `complex-sql-consider-split` | SQL 文本超过长度阈值（默认 4096）建议拆分或改写为 CTE |
| S009 | `tautological-condition` | WHERE 中的恒真条件（如 `1=1`）是冗余的 |

## 可信度与边界 {#confidence-and-limits}

- `full` 可信度：Linter 拿到了所需全部上下文（例如不带动态 SQL 的普通 DML）。
- `partial` 可信度：来自启发式或动态 SQL 展开的结论（iBatis `<if>` 分支）。默认 `--min-confidence partial` 包含它们；设为 `full` 可排除。
- Lint 是静态分析：它只能看到文本与已加载 schema 表达的信息，不会连接数据库，无法验证实际执行计划、索引或数据量。
- 存储程序感知：自 v0.11.0 起，PL 遍历规则同样深入 `CREATE FUNCTION` / `CREATE PROCEDURE` / `PACKAGE BODY` 函数体。
