---
title: "Migrating from Previewer to PagedPreview in Paged.js 1.0 Alpha"
date: 2026-12-27
draft: false
author: "@fchasen"
intro: "In the 1.0 alpha for Paged.js, we replaced `Previewer` with `PagedPreview` as the class that runs the pagination and rendering."
---

In the 1.0 alpha for Paged.js, we replaced `Previewer` with `PagedPreview` as the class that runs the pagination and rendering.

If you only use the polyfill, there is nothing to change, but if you are managing the preview process yourself, some updates are required.

Like the previous Previewer, PagedPreview prepares the print stylesheets (was `Polisher`, now `PrintStyleSheet`), passes content to be paginated (was `Chunker`, now `Paginator`) and inserts the resulting pages into the document (now as `paged-page` elements).

It has two modes, which both take the same arguments:

- `PagedPreview.preview()` displays pages in batches as layout progresses and updates them if the layout changes.
- `PagedPreview.render()` waits until layout is complete and inserts all the pages at once.

Both methods paginate the same way, but preview keeps the page responsive while render runs as fast as possible, which saturates the main thread.

## Creating a preview

Just as in Paged.js 0.5, `preview()` specifies the source, the stylesheets and the destination. Only the import and constructor need to change to `PagedPreview`.

```js
import { PagedPreview } from "pagedjs";

const book = document.querySelector("#book");
const target = document.querySelector("#preview");
const previewer = new PagedPreview();

await previewer.preview(book.content.cloneNode(true), ["book.css"], target);
```

In this example, a `<template>` element holds the source text, so the text appears only in the paginated document.

```html
<template id="book">
	<h1>Loomings</h1>
	<p>Call me Ishmael.</p>
</template>
<div id="preview"></div>
```

The pages are rendered to the passed target wrapped as a custom element now.

```html
<paged-preview id="preview"></paged-preview>
```

As in 0.5, you can call `previewer.preview()` without arguments to replace the contents of `document.body` with a paginated version using styles from that document.

## `<paged-preview>` custom element

`PagedPreview` is also a custom element that can be used in HTML as `<paged-preview>`.

It automatically paginates content that is added in a `<template>` child inside it as a simpler way to start the rendering.

```html
<script type="module">
  import "pagedjs";
</script>

<paged-preview>
  <template>
    <article>
      <h1>Chapter One</h1>
      <p>It was a quiet morning.</p>
    </article>
  </template>
</paged-preview>
```

The `<paged-preview>` element fires events during pagination. Event listeners for these can be added as standard `addEventListener` calls instead of the custom `on` method of v0.5:

- `rendering` - Rendering started, with the preview element.
- `page` - Added a page to the document. `event.detail` includes `page`, `fragmentainer`, and `fragment`.
- `pagechange` - A page was revised. For a removed page, `fragmentainer` and `fragment` details are `null`.
- `rendered` - Rendering finished and all page updates are complete.

## Registering a Handler

Custom handlers in the Paged.js alpha are still implemented by subclassing `Handler` and registering the class with `registerHandlers()`, but the callbacks are not compatible with v0.5 due to the new fragmentation methods.

The `beforePreview` and `afterPreview` hooks remain the same and are still asynchronous. These are available in `PagedConfig` as “before” and “after”. All other handlers now execute synchronously to enable hooking into CSS transformation, source preparation, measurement, layout passes, and `<paged-page>` rendering.

We’ll go into more detail on creating and migrating handlers in the next article, but the [Fragmentainers documentation catalogues the available hooks](https://github.com/pagedjs/fragmentainers/blob/main/docs/handlers.md).
