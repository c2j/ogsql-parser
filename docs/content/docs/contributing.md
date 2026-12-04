---
title: Contributing
linkTitle: Contributing
description: Build, test, CI gates, and the Windows 7 cross-compilation recipe.
icon: fa-solid fa-code-branch
weight: 100
---

This repository follows test-driven development: one behavior per loop — a failing test first (red), the minimal implementation (green), then refactoring with the tests green. The full workflow, including the never/ask-first/always rules for tests, is in `AGENTS.md` and `CONTRIBUTING.md` in the repository root.

## Build and test {#build-test}

The repo is a single crate; `ogsql`, `ogsql-mcp`, and `sqlsmith-harness` are binaries of the same package, split by cargo features.

```bash
# Build a surface
cargo build --release --features cli
cargo build --release --features serve
cargo build --release --features mcp
cargo build --release --features full

# Run the tests relevant to your change first (filtered by name)
cargo test --all-features <test_name>

# Full suite
cargo test --all-features

# Regression suite against the openGauss corpus
cargo run --example regression
```

The MSRV is Rust 1.71 for the library core (default features); feature-gated binaries need more — `cli` requires 1.74+ (clap 4.x) and `serve` requires 1.75+ (axum 0.8), which is why CI verifies MSRV with `cargo test --lib` only. Development uses the `stable` toolchain. There is no `rust-toolchain.toml`.

## CI gates {#ci-gates}

CI (`.github/workflows/ci.yml`) runs five jobs and every one must pass before push: **Test**, **Clippy**, **Format**, **Security Audit**, and **MSRV (Rust 1.71)**. The CI commands are:

```bash
cargo fmt --all -- --check   # CI gate: format must already be clean
cargo clippy --all-features -- -D warnings
cargo test --all-features
cargo audit                  # Security Audit job
cargo test --lib             # MSRV job, on Rust 1.71
```

`cargo fmt --all` itself is a local convenience that rewrites files; it is not a CI step. The check variant is the most common CI failure — run `cargo fmt --all` before staging. The version lives in `Cargo.toml` and is bumped on release.

## Windows 7 {#windows-7}

Rust 1.78+ dropped Windows 7 support (the standard library calls `GetSystemTimePreciseAsFileTime`, which is Windows 8+). Production builds for Windows 7 use the Tier 3 target `x86_64-win7-windows-msvc` with nightly and `-Zbuild-std`:

```bash
# Prerequisites
rustup toolchain install nightly
rustup component add rust-src --toolchain nightly

# Build (outputs to target/x86_64-win7-windows-msvc/release/ogsql.exe)
cargo +nightly build --release --features cli --target x86_64-win7-windows-msvc -Zbuild-std
cargo +nightly build --release --features full --target x86_64-win7-windows-msvc -Zbuild-std
```

The 32-bit target `i686-win7-windows-msvc` works the same way. `.cargo/config.toml` already pins `+crt-static` for both targets so the CRT is linked statically. Nightly here is for release cross-compilation only; the TDD gates above always run on stable.

## Documentation site {#docs-site}

The docs site under `docs/` is a Hugo site using the Oink theme as a Hugo Module. Local workflow:

```bash
cd docs
hugo server                      # dev preview
hugo --gc --minify               # production build into public/
```

Pages live in `docs/content/` as language pairs: an English file without a language suffix plus its Chinese sibling named `page.zh.md`; keep heading IDs and their order identical across the pair. Homepage sections live in `docs/data/home/<lang>.yaml`.

## Java connector {#java-connector}

`java-connector/` is a Maven module (`io.github.c2j:ogsql-parser-java`) that embeds the parser as a managed subprocess over the [stdio protocol](/docs/stdio/). Maven Central publication happens at release time — see the release process in `docs/java-developer-guide.md` in the repository.
