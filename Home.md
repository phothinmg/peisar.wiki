<div align="center">
  <h1>Peisar</h1>
  <p>A practical Markdown parser written in Rust</p>
</div>

---

## Overview


`peisar` is a Rust Markdown parser and HTML renderer, offering native [Node.js](http://node.js/) bindings through N-API. It processes Markdown content, including GitHub Flavored Markdown (GFM) and Kramdown block attributes, extracts YAML front matter, and generates an Abstract Syntax Tree (AST) which can then be rendered to HTML. The project also provides extensibility points through AST visitors and custom parser hooks.

## Architecture

### Core Functionality

Peisar's primary function is to transform Markdown text into structured data (AST) and then into HTML. The core logic is implemented in Rust, with a [Node.js](http://node.js/) wrapper for JavaScript environments.

Stages:

-  Front matter extraction
-  Parsing the Markdown into an AST
-  Rendering the AST to HTML.

### Markdown Processing Pipeline

The Markdown processing pipeline in peisar follows a clear sequence:

- **Front Matter Extraction:** If present, YAML front matter is parsed and separated from the Markdown content.
- **Markdown Parsing:** The remaining Markdown content is parsed into an Abstract Syntax Tree (AST). This step includes handling CommonMark, GFM extensions, and Kramdown attributes.
- **AST Transformation (Optional):** Registered AST visitors can modify the AST before rendering.
- **HTML Rendering:** The final AST is rendered into an HTML string.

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

