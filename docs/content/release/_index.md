---
title: Releases
linkTitle: Releases
description: Release history and upgrade notes for ogsql-parser.
icon: fa-solid fa-tags
weight: 20
cascade:
  type: release
---

## Current release {#current}

**0.11.1** — published on crates.io as `ogsql-parser` and on Maven Central as `io.github.c2j:ogsql-parser-java`. The authoritative, versioned changelog is [`CHANGELOG.md`](https://github.com/c2j/ogsql-parser/blob/main/CHANGELOG.md) in the repository.

Recent highlights from 0.11.0:

- Linter: `P024 rownum-pagination`, `C019 commit-inside-loop`, `R013 implicit-join`, `P025 in-subquery-to-exists`, `S009 tautological-condition`.
- Linter rules now descend into `CREATE FUNCTION` / `CREATE PROCEDURE` / `PACKAGE BODY` bodies.
- Parser: `CREATE PROCEDURE ... LANGUAGE plpgsql AS $$...$$` keeps the body when options precede AS/IS; `LIKE`/`ILIKE`/`SIMILAR TO` patterns stop swallowing trailing `AND`/`OR`.

## Versioning {#versioning}

The crate follows semantic versioning; the version lives in `Cargo.toml` and is bumped at release time. New lint rules and new parsers are minor-version changes; the stdio protocol carries its own `protocol` field (currently `1`), which increments only on incompatible changes.

## Artifact sources {#artifact-sources}

| Artifact | Where |
|----------|-------|
| Rust crate | [crates.io/crates/ogsql-parser](https://crates.io/crates/ogsql-parser) |
| Java connector | Maven Central, `io.github.c2j:ogsql-parser-java` |
| Binaries | Built from source; see [getting started](/docs/getting-started/#install) and [contributing](/docs/contributing/#windows-7) for the Windows 7 recipe |
