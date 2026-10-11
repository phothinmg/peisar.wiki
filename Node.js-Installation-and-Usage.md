# Install

```sh
npm install peisar
```

# Usage

## 1. Markdown Parser

Parses one Markdown document and exposes its `AST`, `HTML`, and `front matter` to JavaScript.

```js
const { Peisar } = require("peisar");
 
const document = new Peisar("# Hello **world**", { fragment: true });
 
// The rendered HTML string
console.log(document.html); // <h1>Hello <strong>world</strong></h1>\n
// The Abstract Syntax Tree (AST) as a JavaScript object. 
console.log(document.ast); // { nodeType: "root", children: [...], ... }
// The AST as a JSON string.
console.log(document.astJson); // JSON string
// An object containing data parsed from YAML front matter, or nul
console.log(document.frontmatter); // object, or null
```
`ast` and `astJson` serialize the same tree differently: `ast` (the realJavaScript object) uses PascalCase `type` values (`Heading`,`Paragraph`,`Link`) and a `nodeType: "root"` root, while `astJson` mirrors the Rust # serialization with snake_case types (`heading`, `paragraph`, `link`) and a
`type: "root"` root.

### 1.1 Markdown Parser Options (`PeisarOptions`)

All options are optional. GFM and Kramdown are enabled by default; `html`
returns a complete document unless `fragment` is `true`.

```js
const document = new Peisar("# Title", {
  gfm: false,
  kramdown: false,
  fileName: "guide.md",
  fragment: true,
  charset: true,
  viewport: true,
  title: "Guide",
  bodyClass: "docs",
  style: "h1 { color: rebeccapurple; }",
});
```

`charset`, `viewport`, `title`, `bodyClass`, and `style` affect full-document
output only.

### 1.2 The Plugins

#### 1.2.1  AST visitors

Register visitors with `useVisitor`. Each callback receives a one-item tuple,
may mutate the supplied node, and can return a control object. Return
`{ recurse: true }` to visit children; replacements are not visited again.
An omitted return value keeps the node without recursing.

```js
const document = new Peisar("# Hello", { fragment: true });

document.useVisitor({
  visitBlock([block]) {
    if (block.type === "Heading") {
      return { replaceWith: [{ ...block, level: 2 }] };
    }
    return { recurse: true };
  },
});

console.log(document.html); // <h2>Hello</h2>\n
```

The control fields are `insertBefore`, `insertAfter`, `replaceWith`, `remove`,
and `recurse`. The same shape applies to `visitInline`.

#### 1.2.2  Custom parser hooks
Use `useParser` for syntax that must be recognized while parsing. Block hooks
receive `{ line, lineIndex, lines }`; inline hooks receive `{ rest, index }`.
Hooks run before built-in matchers, in registration order. Return `undefined`
to decline a position.

```js
const document = new Peisar("See [[Some Page]].", { fragment: true });
const zero = { line: 0, column: 0, offset: 0 };

document.useParser({
  parseInline([{ rest }]) {
    if (!rest.startsWith("[[")) return;
    const close = rest.indexOf("]]");
    if (close === -1) return;
    const target = rest.slice(2, close);
    return {
      inline: {
        type: "Link",
        text: [
          { type: "Text", value: target, pos: { start: zero, end: zero } },
        ],
        url: `/wiki/${target.replaceAll(" ", "_")}`,
        autolink: false,
        pos: { start: zero, end: zero },
      },
      consumed: close + 2,
    };
  },
});

console.log(document.html); // <p>See <a href="/wiki/Some_Page">Some Page</a>.</p>\n
```

`parseBlock` must consume at least one line. `parseInline` must consume at
least one character; a missing or zero `consumed` value declines the result.
Peisar recomputes the source span of a hook-returned node, so a complete
placeholder `pos` is sufficient.

#### 1.2.3 Plugins

New method `usePlugin` , that can use above methods (`useVisitor`,`useParser`) in single method since `v1.0.1`.

```js
const content = "# Hello\nSee [[Some Page]].";
const document = new Peisar(content, { fragment: true });
const zero = { line: 0, column: 0, offset: 0 };

document.usePlugin({
  visitBlock([block]) {
    if (block.type === "Heading") {
      return { replaceWith: [{ ...block, level: 2 }] };
    }
    return { recurse: true };
  },
  parseInline([{ rest }]) {
    if (!rest.startsWith("[[")) return;
    const close = rest.indexOf("]]");
    if (close === -1) return;
    const target = rest.slice(2, close);
    return {
      inline: {
        type: "Link",
        text: [
          { type: "Text", value: target, pos: { start: zero, end: zero } },
        ],
        url: `/wiki/${target.replaceAll(" ", "_")}`,
        autolink: false,
        pos: { start: zero, end: zero },
      },
      consumed: close + 2,
    };
  },
});

console.log(document.html);
// <h2>Hello</h2>
// <p>See <a href="/wiki/Some_Page">Some Page</a>.</p>
```

## 2. YAML parser and Front matter

`yamlParser` parses a YAML document into a JSON-compatible value and `frontmatter` parses markdown body and YAML metadata from raw markdown contents.

__Types:__

```ts
/** Parses a YAML document into a JSON-compatible value. */
declare function yamlParser(yamlStr: string): Record<string, any>

/** The Markdown body and YAML metadata parsed from a front-matter document. */
declare function frontmatter(content: string): FrontmatterResult

interface FrontmatterResult {
  /** Markdown source after the leading YAML front matter is removed. */
  pureMarkdownContent: string
  /** Deserialized YAML front matter, or `null` when no front matter exists. */
  yamlData?: Record<string, any>
}
```

`frontmatter`

```js
const mdText = `---
title: Hello
tags:
  - docs
---

# Hello`;

const parsed = frontmatter(mdText);

console.log(parsed);
/*
{
  pureMarkdownContent: '# Hello',
  yamlData: { title: 'Hello', tags: [ 'docs' ] }
}
 */
```