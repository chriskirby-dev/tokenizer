# Tokenizer

A JavaScript template tokenizer and renderer for data-driven HTML and text generation.

**Tokenizer** turns template markers into parsed tokens, resolves values from JavaScript data objects, and renders the resulting content. It also supports reusable native `<template>` blocks, repeated template rendering, file includes, and layout-based composition.

## Features

- **Data interpolation** — resolve template variables from supplied data, including nested object paths.
- **Fallback values** — use `||` to provide alternate lookup keys.
- **Template iteration** — render a named template for each item in an array.
- **Reusable templates** — define native `<template id="...">` blocks and reference them from iteration tokens.
- **File includes** — include external template files and pass data into the included template.
- **Layout composition** — load a layout template and supply values for its placeholders.
- **Built-in values** — access the current data object, JSON output, counters, and generated unique values.

## Requirements

- Node.js with ES module support.
- File-based template loading currently uses Node.js `fs` and `path` modules.

## Installation

This repository does not currently include a published package manifest. Clone the repository and import the module directly:

```js
import Tokenizer from "./Tokenizer.mjs";
```

## Basic usage

```js
import Tokenizer from "./Tokenizer.mjs";

const template = `
  <article>
    <h1>{{user.name}}</h1>
    <p>{{user.role}}</p>
  </article>
`;

const data = {
  user: {
    name: "Jordan",
    role: "Developer"
  }
};

const tokenizer = new Tokenizer(template, data);
const html = tokenizer.render();

console.log(html);
```

## Template patterns

### Variables

Use double braces to resolve a value from the data object:

```html
<h1>{{user.name}}</h1>
```

Nested properties can be accessed with dot notation. The implementation also supports fallback lookup keys separated by `||`.

### Iteration

Define a named template and use an `each` token to render it for each item:

```html
<template id="person">
  <li>{{name}}</li>
</template>

<ul>
  {each{people->person}}
</ul>
```

### Includes

Include another template file and optionally provide values for its rendering context:

```html
{include(./partials/card.tpl){"title": "Hello"}}
```

The `root` option establishes the base directory used when resolving relative template paths.

### Layouts

Use a layout token to compose content inside a separate template:

```html
{layout(./layouts/page.tpl){"title": "My Page"}}
```

## API

- `new Tokenizer(templateString, data, options)` — create a tokenizer from a template string, data object, and optional settings.
- `render(data)` — render the prepared template, optionally supplying replacement data.
- `use(templateString, data)` — set the source template and prepare its tokens.
- `with(data)` — replace the current data object.
- `set(property, value)` — set a property on the current data object.
- `relink(targetDir)` — rewrite relative asset links in rendered layout content.

### Options

- `root` — base directory for resolving relative template and include paths.

## Project status

Tokenizer is a compact, source-level template engine rather than a full browser-side framework. Its file-loading and layout features are implemented with Node.js APIs. Review the source and test it against your template syntax and deployment environment before using it in production.
