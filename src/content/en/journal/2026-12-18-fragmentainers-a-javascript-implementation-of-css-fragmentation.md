---
title: "Fragmentainers: A JavaScript implementation of CSS Fragmentation"
date: 2026-12-22
draft: true
permalink: false
eleventyExcludeFromCollections: true
author: "@fchasen"
intro: "Fragmentainers is the new pagination engine for Paged.js. It’s also available as a standalone library for flowing HTML through pages, columns and regions of different sizes."
---

[Fragmentainers](https://github.com/pagedjs/fragmentainers) is the new pagination engine for Paged.js. It implements the [CSS Fragmentation model](https://www.w3.org/TR/css-break-3/#fragmentation-model) in JavaScript, based on how browsers split content across pages and columns. In that model, pages, columns and regions that contain fragments of content are called *fragmentainers*. The library creates each one as a custom `<fragment-container>` element.

You can also use Fragmentainers as a standalone library to flow HTML through pages, columns and regions of different sizes.

In Paged.js v0.5, the `Chunker` determines where a page breaks by inserting content into the page and measuring its overflow. In Fragmentainers, `flow` separates measurement, fragmentation and DOM construction into three phases. We read element dimensions during measurement, calculate breaks from the layout tree during fragmentation and update the DOM during fragment construction.

This brought a big speed boost, especially for longer texts. Paginating the 439 pages of *Moby-Dick* took 7.4 seconds with the Chunker and only 337 ms with Fragmentainers.

## Measuring lines from JavaScript

Fragmentainers places the source content in an offscreen `<content-measure>` element at the width of the page’s content area.

When pages are consistently sized, Fragmentainers can measure a chapter or section once and use the calculated layout tree to split it across many pages.

A book can have several measurement segments. If each top-level chapter element uses a named page or starts with `break-before: page`, we split measurement and layout at each chapter boundary. The browser lays out that chapter when we first measure it. Each change in page width also makes the browser wrap the text again.

## Tables, flex and grid

As in the Chunker, a *break token* records where layout resumes when a paragraph continues on the next page. In Fragmentainers, the token records the inline item and text offset. A page can have multiple break tokens arranged in a tree that mirrors the CSS box tree. Layout resumes from all of them on the next page.

Fragmentainers can now break pages within a [flex line](https://github.com/pagedjs/fragmentainers/blob/v0.0.17/specs/fragmentation/flex-row-parallel-flow.html) or an [explicitly placed grid row](https://github.com/pagedjs/fragmentainers/blob/v0.0.17/specs/fragmentation/grid-row-parallel-flow.html). Each cell or item can break at a different point and resume in its own column on the next page. Fragmentainers also [repeats table headers](https://github.com/pagedjs/fragmentainers/blob/v0.0.17/specs/fragmentation/table-header-avoid-row.html) on subsequent pages by default.

## Columns and regions

While pagination is the focus, Fragmentainers can also flow content through columns and regions.

For [pages](https://github.com/pagedjs/fragmentainers/blob/v0.0.17/README.md#pagination-with-page-styles), Paged.js first transforms the CSS to handle syntax the browser doesn’t parse. `PageResolver` then uses the `@page` rules to calculate the space available for content.

For [columns](https://github.com/pagedjs/fragmentainers/blob/v0.0.17/README.md#fixed-dimensions), we pass a fixed `width` and `height` to `Fragmenter`. Each call to `flow.next()` fills another column using the same constraints until the content runs out.

For [regions](https://github.com/pagedjs/fragmentainers/blob/v0.0.17/README.md#regions), we pass `RegionResolver` a list of elements in reading order. It measures each element to determine the available width and height.

## Try it out

You can find [`@pagedjs/fragmentainers`](https://www.npmjs.com/package/@pagedjs/fragmentainers) on npm if you want to [give it a try](https://github.com/pagedjs/fragmentainers/blob/v0.0.17/README.md#usage) directly. You can also use it in one of your own projects through the Paged.js alpha. We’d love to hear about any issues you run into and would really appreciate it if you reported any bugs you find. We’re especially curious to see what you do with the new layout handlers.
