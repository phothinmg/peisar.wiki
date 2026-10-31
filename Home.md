<div align="center">
  <h1>Peisar</h1>
  <p>A practical Markdown parser written in Rust</p>
</div>

---

## Overview

Peisar is a high-performance Markdown parser and HTML renderer implemented in Rust with native Node.js N-API bindings and WebAssembly support, utilized by software developers and static-site builders.

## Key Technologies

- Rust
- Node.js
- N-API
- WebAssembly
- WASI
- TypeScript
- GitHub Actions
- Serde

## Top-Level Structure

- `src/`: Core Rust source code
- `package.json`: Node.js package manifest
- `Cargo.toml`: Rust workspace and dependencies
- `bench/`: Performance benchmarking harness
- `docs/`: Documentation and static assets
- `scripts/`: Build and automation shell scripts
- `Cargo.lock`: Locked Rust dependency graph
- `.github/workflows/`: CI/CD automation pipelines



## Key Concepts

- **CommonMark**: Standard Markdown block and inline spec
- **GFM**: GitHub Flavored Markdown extensions (tables, task lists)
- **Kramdown**: Block attribute injection syntax
- **YAML Front Matter**: Document metadata extraction
- **AST Visitors**: Post-parse syntax tree transformation callbacks
- **Parser Hooks**: Custom pre-parse syntax matchers
- **N-API**: Node.js native Rust addon integration layer
- **WASI**: WebAssembly System Interface target layer
- **PeisarCache**: Filesystem-backed page and asset cache
- **Theme-Package**: Validated theme configuration and assets
- **PluginFactory**: Unified Rust extension trait for plugins
- **Agent Skills**: AI coding assistant package integrations
