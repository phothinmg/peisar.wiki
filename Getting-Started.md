## Overview

Peisar is a Markdown parser and HTML renderer written in Rust with [Node.js](http://node.js/) N-API bindings.It covers installation for both [Node.js](http://node.js/) and Rust environments, explains how to build the project locally, outlines default options, and provides minimal examples for common use cases.

## Node.js Installation and Usage

The peisar package can be installed via npm.

```sh
npm install peisar
```

### Markdown Parser

Once installed, you can import the Peisar class and use it to parse Markdown strings. The Peisar constructor takes the Markdown content as its first argument and an optional options object as the second argument.

```js
const { Peisar } = require("peisar");
 
const document = new Peisar("# Hello **world**", { fragment: true });
 
console.log(document.html); // <h1>Hello <strong>world</strong></h1>\n
console.log(document.ast); // { nodeType: "root", children: [...], ... }
console.log(document.astJson); // JSON string
console.log(document.frontmatter); // object, or null
```
_The document object provides several properties to access the parsed content:_

- __document.html:__ The rendered HTML string
- __document.ast:__ The Abstract Syntax Tree (AST) as a JavaScript object. This uses PascalCase type values (e.g., Heading, Paragraph, Link) and a nodeType: "root" root
- __document.astJson:__ The AST as a JSON string. This mirrors the Rust serialization with snake_case types (e.g., heading, paragraph, link) and a type: "root" root
- __document.frontmatter:__ An object containing data parsed from YAML front matter, or null if no front matter is present

#### Markdown Parser Options

The Peisar constructor accepts an options object to configure parsing and rendering behavior.All options are optional. By default, `GitHub Flavored Markdown (GFM)` and `Kramdown` block attributes are enabled.The html property returns a complete HTML document unless fragment is set to `true`.