# PEISAR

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
- **

