## Core Functionality

Peisar's primary function is to transform Markdown text into structured data (AST) and then into HTML. The core logic is implemented in Rust, with a [Node.js](http://node.js/) wrapper for JavaScript environments.

Stages:

-  Front matter extraction
-  Parsing the Markdown into an AST
-  Rendering the AST to HTML.

## Markdown Processing Pipeline

The Markdown processing pipeline in peisar follows a clear sequence:

- **Front Matter Extraction:** If present, YAML front matter is parsed and separated from the Markdown content.
- **Markdown Parsing:** The remaining Markdown content is parsed into an Abstract Syntax Tree (AST). This step includes handling CommonMark, GFM extensions, and Kramdown attributes.
- **AST Transformation (Optional):** Registered AST visitors can modify the AST before rendering.
- **HTML Rendering:** The final AST is rendered into an HTML string.
