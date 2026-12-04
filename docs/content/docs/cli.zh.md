---
title: CLI 参考
linkTitle: CLI
description: ogsql 全部子命令与选项，逐项对照 src/bin/ogsql.rs 的 clap 定义核验。
icon: fa-solid fa-terminal
weight: 20
---

`ogsql` 二进制需要 `--features cli` 构建。下文标注了依赖其他 feature 的子命令；未启用 `ibatis` / `java` / `serve` / `tui` / `mcp` 的构建不会暴露对应命令。

```
$ ogsql --help
openGauss/GaussDB SQL Parser

Usage: ogsql [OPTIONS] <COMMAND>

Commands:
  format        按配置格式化 SQL 语句
  parse         解析 SQL 为 AST 并输出
  json2sql      将 JSON（parse -j 的输出）还原为 SQL
  tokenize      将 SQL 分词为 token 列表
  validate      校验 SQL 语法并报告错误
  validate-xml  校验 iBatis/MyBatis XML Mapper    [需要 ibatis feature]
  validate-java 校验从 Java 源码提取的 SQL         [需要 java feature]
  parse-xml     解析 iBatis/MyBatis XML Mapper    [需要 ibatis feature]
  parse-java    从 Java 源码提取并解析 SQL        [需要 java feature]
  serve         启动 HTTP API 服务                [需要 serve feature]
  serve-stdio   启动 stdio NDJSON 服务            （无需额外 feature）
  playground    启动交互式终端界面                [需要 tui feature]
  mcp           以 stdio 模式启动 MCP 服务器      [需要 mcp feature]
```

## 全局选项 {#global-options}

以下选项均为全局选项，可放在子命令之前或之后。

| 选项 | 说明 |
|------|------|
| `-f, --file <FILE>` | 从文件读取 SQL 代替标准输入；可多次指定 |
| `-j, --json` | 以 JSON 输出 |
| `-v, --verbose` | 详细输出 |
| `--comments` | 输出中包含注释 |
| `--mybatis` | 分词与格式化时识别 MyBatis `#{param}` 和 `${expr}` 占位符 |
| `--schema-json <FILE>` | 加载 schema JSON 文件，启用依赖 schema 的语义分析 |
| `--lint` | 对 `parse`、`validate`、`parse-xml`、`parse-java`、`validate-xml`、`validate-java` 的输出执行反模式检测 |
| `--min-level <LEVEL>` | 最低报告级别：`prohibition`、`performance`、`caution`、`suggestion`（默认 `suggestion`） |
| `--min-confidence <CONF>` | 最低可信度：`full`、`partial`（默认 `partial`） |
| `--suppress <IDS>` | 禁用规则 ID，逗号分隔（如 `R001,S007`） |
| `--in-list-threshold <N>` | P003 IN 列表大小阈值（默认 500） |
| `--subquery-depth-limit <N>` | P014 子查询嵌套深度阈值（默认 3） |
| `--non-equi-join-limit <N>` | P007 非等值 JOIN 数量阈值（默认 2） |
| `--lint-config <FILE>` | `.ogsql-lint.toml` 配置文件路径；见 [Linter 配置](/zh/docs/linter/#config-file) |

## format {#format}

```bash
echo "select id,name from users where id=1" | ogsql format -u -i 4
ogsql -f query.sql format
```

支持 SELECT、INSERT、UPDATE、DELETE、MERGE、WITH（CTE）、CREATE TABLE 与 PL/pgSQL。

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `-i, --indent <N>` | `2` | 缩进空格数 |
| `-k, --keyword-case <CASE>` | `preserve` | 关键字大小写：`preserve`、`upper`、`lower` |
| `--comma <STYLE>` | `trailing` | 逗号风格：`trailing`、`leading` |
| `-w, --line-width <N>` | `120` | 最大行宽；`0` 表示不限制 |
| `-u, --uppercase` | 关闭 | `--keyword-case upper` 的快捷方式 |
| `--no-select-newline` | 关闭 | SELECT 目标列不逐列换行 |
| `--no-logical-newline` | 关闭 | AND/OR 不换行 |
| `--no-semicolon-newline` | 关闭 | 分号不单独成行 |

设置全局 `--mybatis` 后，格式化会保留 MyBatis 占位符：

```bash
echo "SELECT * FROM users WHERE id = #{userId}" | ogsql format --mybatis
```

## parse {#parse}

```bash
echo "SELECT * FROM users" | ogsql parse -j
ogsql -f query.sql parse -j
ogsql parse -d ./sql-files -j -o ./output      # 批量；保持目录结构
ogsql -f package.sql parse --procedure my_proc # 只报告某一个存储过程的错误
ogsql parse -d ./sql-files --csv --stats       # 扁平 CSV，每条语句一行
```

| 选项 | 说明 |
|------|------|
| `-d, --dir <DIR>` | 递归扫描目录中的 SQL 文件；可多次指定 |
| `-e, --ext <EXT>` | 扫描的文件扩展名，逗号分隔（默认 `sql`） |
| `--csv` | 扁平 CSV 输出，每条语句一行（PACKAGE 会展开） |
| `-o, --output-dir <DIR>` | 将每个文件的 JSON 输出写入该目录并保持目录结构；配合 `--dir -j` 使用 |
| `--stats` | 目录处理完成后输出统计 |
| `--procedure <NAME>` | 仅报告指定存储过程/函数的错误；需配合 `--file` |
| `--extract-sql` | 从存储过程中提取 SQL，每行一条，变量替换为 `__SQL_PARAM_Type_Name__` / `__SQL_RAW_Type_Name__` 占位符 |

JSON 结构为 `{ "statements": [ ... ], "errors": [ ... ] }`；每条语句在 AST 之外还带有 `sql_text` 与 `start_line` / `start_col` / `end_line` / `end_col`（扁平序列化）。完整字段见仓库中的 [AST JSON 参考](https://github.com/c2j/ogsql-parser/blob/main/docs/ast-json-reference.md)。

## json2sql {#json2sql}

```bash
echo "SELECT id FROM users WHERE id = 1" | ogsql parse -j | ogsql json2sql
ogsql -f ast.json json2sql
```

输入是完整的 `parse -j` 输出（`{"statements": [...]}`）。输出与原文语义等价；排版与注释可能不同。该子命令没有额外选项。

## tokenize {#tokenize}

```bash
echo "SELECT * FROM users WHERE id = 1" | ogsql tokenize
echo "SELECT * FROM users" | ogsql tokenize -j
```

输出每个 token 的类型、文本与行列位置。除全局选项外没有其他选项。

## validate {#validate}

```bash
echo "SELECT * FROM users" | ogsql validate            # OK
echo "SELECT FROM" | ogsql validate                    # 报错并给出行列
ogsql validate -d ./sql-files --csv --stats            # 批量扫描
ogsql -f proc.sql validate --strict                    # 严格模式
ogsql validate -d ./sql-files --lint --stats           # 附加反模式检测
```

| 选项 | 说明 |
|------|------|
| `-d, --dir <DIR>` | 递归扫描目录；可多次指定 |
| `-e, --ext <EXT>` | 扫描的扩展名，逗号分隔（默认 `sql`） |
| `--csv` | CSV 输出，每条语句一行 |
| `--stats` | 输出统计摘要（文件数、错误数、语句分布等） |
| `--strict` | 额外标记既不在内置函数注册表（981 个函数）中、也未在本次输入中定义的函数调用 |

`validate` 依次执行分词、语法解析（带错误恢复）、MERGE 语义校验、PACKAGE 与 PACKAGE BODY 一致性校验，以及 PL 变量校验。解析警告（例如保留字用作标识符）会报告，但不会导致失败。

## parse-xml {#parse-xml}

需要 `ibatis` feature；`--java-src` 还需要 `java`。

```bash
echo '<mapper namespace="test"><select id="find">SELECT * FROM t WHERE id = #{id}</select></mapper>' | ogsql parse-xml
ogsql parse-xml --csv -f mapper/UserMapper.xml
ogsql parse-xml -d ./mapper-xml --java-src ./src/main/java --csv
```

| 选项 | 说明 |
|------|------|
| `-d, --dir <DIR>` | 递归扫描目录中的 XML 文件 |
| `--csv` | CSV 输出 |
| `--java-src <DIR>` | Java 源码根目录，用于推断参数 JDBC 类型 |
| `--stats` | 目录处理完成后输出统计 |
| `--structured` | 输出结构化动态 SQL AST（SqlNode 树）代替展开后的平坦 SQL |

动态标签会被展开：条件类标签（`<if>` 等）展开所有分支；循环类标签（`<foreach>`）生成一次代表性展开。

## validate-xml {#validate-xml}

需要 `ibatis` feature；`--java-src` 需要 `java`。

```bash
ogsql validate-xml -d ./mapper-xml --stats
ogsql validate-xml -f mapper/UserMapper.xml --strict
```

在 XML 解析之上执行与 `validate` 相同的语义检查与 lint。

| 选项 | 说明 |
|------|------|
| `-d, --dir <DIR>` | 递归扫描目录中的 XML 文件 |
| `--csv` | CSV 输出 |
| `--java-src <DIR>` | 用于参数类型推断的 Java 源码根目录 |
| `--stats` | 输出统计 |
| `--strict` | 严格模式：标记 PL 块中未定义的函数调用 |

## parse-java {#parse-java}

需要 `java` feature。

```bash
ogsql parse-java -f src/main/java/com/example/UserDao.java
ogsql parse-java -d ./src/main/java --csv --stats
ogsql parse-java -d ./src --extra-sql-methods "executeUpdate,executeQuery" --csv
```

| 选项 | 说明 |
|------|------|
| `--extra-sql-methods <LIST>` | 视为携带 SQL 的额外方法名，逗号分隔 |
| `--extra-sql-var-patterns <LIST>` | 视为 SQL 载体的额外变量名模式，逗号分隔 |
| `-d, --dir <DIR>` | 递归扫描目录中的 Java 文件 |
| `--csv` | CSV 输出 |
| `--stats` | 输出统计 |

## validate-java {#validate-java}

需要 `java` feature。

```bash
ogsql validate-java -d ./src/main/java --stats --strict
```

选项与 [parse-java](#parse-java) 相同，另加 `--strict`（标记提取出的 PL 块中未定义的函数调用）。

## playground {#playground}

需要 `tui` feature。

```bash
ogsql playground
```

交互式终端界面：输入 SQL，实时查看 AST、格式化结果与 token 流。

## mcp 子命令 {#mcp-subcommand}

需要 `mcp` feature。`ogsql mcp` 启动与独立二进制 `ogsql-mcp` 相同的 MCP 服务器；见 [MCP 服务器](/zh/docs/mcp/)。

## 退出码 {#exit-codes}

- `0` — 命令成功（警告与 lint 结果不影响退出码）。
- `1` — 命令已执行但报告错误：校验错误（解析错误、语义错误或 `--strict` 违规），或应用层使用错误（例如 `--lint-config` 文件非法、输入文件不存在）。
- `2` — clap 在命令执行前报告的命令行用法错误（未知子命令或选项、缺少必需参数、参数值非法）。

CI 流水线应把任何非零退出码视为失败；只有需要区分「SQL 已处理但有错误」时才检查退出码 `1`，因为 `2` 表示调用本身格式有误。
