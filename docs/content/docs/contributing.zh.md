---
title: 参与贡献
linkTitle: 参与贡献
description: 构建、测试、CI 门禁与 Windows 7 交叉编译方式。
icon: fa-solid fa-code-branch
weight: 100
---

本仓库遵循测试驱动开发：一次循环锁定一个行为——先写会失败的测试（Red），再写最小实现（Green），最后在测试全绿的前提下重构。完整的 Never / Ask first / Always 测试规则见仓库根目录的 `AGENTS.md` 与 `CONTRIBUTING.md`。

## 构建与测试 {#build-test}

本仓库是单 crate；`ogsql`、`ogsql-mcp` 与 `sqlsmith-harness` 是同一 package 的二进制目标，靠 cargo feature 区分。

```bash
# 构建某个面
cargo build --release --features cli
cargo build --release --features serve
cargo build --release --features mcp
cargo build --release --features full

# 先跑与改动相关的测试（按名称过滤）
cargo test --all-features <test_name>

# 全量测试
cargo test --all-features

# 对 openGauss 语料跑回归套件
cargo run --example regression
```

MSRV 为 Rust 1.71（仅覆盖默认 feature 的库核心）；feature 化二进制要求更高——`cli` 需 1.74+（clap 4.x），`serve` 需 1.75+（axum 0.8），CI 因此只用 `cargo test --lib` 验证 MSRV。日常开发使用 `stable` 工具链。仓库中没有 `rust-toolchain.toml`。

## CI 门禁 {#ci-gates}

CI（`.github/workflows/ci.yml`）包含 5 个 job，push 前必须全部通过：**Test**、**Clippy**、**Format**、**Security Audit** 与 **MSRV (Rust 1.71)**。CI 实际执行的命令是：

```bash
cargo fmt --all -- --check   # CI 门禁：格式必须已是干净状态
cargo clippy --all-features -- -D warnings
cargo test --all-features
cargo audit                  # Security Audit job
cargo test --lib             # MSRV job，在 Rust 1.71 上运行
```

`cargo fmt --all` 本身只是本地的自动格式化命令，并不是 CI 步骤；CI 只跑 `--check`。检查变体是最常见的 CI 失败原因——暂存前先跑 `cargo fmt --all`。版本号在 `Cargo.toml` 中维护，发布时递增。

## Windows 7 {#windows-7}

Rust 1.78 起不再支持 Windows 7（标准库调用 `GetSystemTimePreciseAsFileTime`，该 API 仅 Windows 8+ 提供）。面向 Windows 7 的发版构建使用 Tier 3 目标 `x86_64-win7-windows-msvc`，配合 nightly 与 `-Zbuild-std`：

```bash
# 前置条件
rustup toolchain install nightly
rustup component add rust-src --toolchain nightly

# 构建（产物在 target/x86_64-win7-windows-msvc/release/ogsql.exe）
cargo +nightly build --release --features cli --target x86_64-win7-windows-msvc -Zbuild-std
cargo +nightly build --release --features full --target x86_64-win7-windows-msvc -Zbuild-std
```

32 位目标 `i686-win7-windows-msvc` 同理。`.cargo/config.toml` 已为这两个目标固定 `+crt-static`，静态链接 CRT。nightly 只用于发版交叉编译；上述 TDD 门禁一律跑在 stable 上。

## 文档站点 {#docs-site}

`docs/` 下的文档站点是基于 Oink 主题（Hugo Module）的 Hugo 站点。本地工作流：

```bash
cd docs
hugo server                      # 开发预览
hugo --gc --minify               # 生产构建到 public/
```

页面位于 `docs/content/`，以语言对组织：英文文件不带语言后缀，中文对应文件命名为 `page.zh.md`；两种语言的标题 ID 与顺序必须一致。首页区块位于 `docs/data/home/<lang>.yaml`。

## Java 连接器 {#java-connector}

`java-connector/` 是 Maven 模块（`io.github.c2j:ogsql-parser-java`），通过 [stdio 协议](/zh/docs/stdio/)以受管子进程方式嵌入解析器。Maven Central 发布在发版时进行——发布流程见仓库的 `docs/java-developer-guide.md`。
