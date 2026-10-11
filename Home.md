<div align="center">
  <h1>Peisar</h1>
  <p>A practical Markdown parser written in Rust</p>
</div>

---

## Overview


`peisar` is a Rust Markdown parser and HTML renderer, offering native [Node.js](http://node.js/) bindings through N-API. It processes Markdown content, including GitHub Flavored Markdown (GFM) and Kramdown block attributes, extracts YAML front matter, and generates an Abstract Syntax Tree (AST) which can then be rendered to HTML. The project also provides extensibility points through AST visitors and custom parser hooks.


## Features

- CommonMark blocks and inlines, including HTML and reference links
- GFM tables, strikethrough, task lists, and autolinks
- Kramdown block attributes such as `{:#intro .lead key="value"}`
- YAML front matter, returned separately from rendered Markdown
- Source spans on every AST node
- AST visitors and during-parse extension hooks
- A native N-API Node.js addon with generated TypeScript declarations
- A Rust library (`rlib`) with public module paths for the parser, renderer,
  and high-level document APIs

