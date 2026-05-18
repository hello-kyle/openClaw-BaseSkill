---
name: markdown-to-html
description: Render Markdown into clean, styled, publish-ready HTML — with syntax highlighting, table of contents, anchors on headings, image captions, and good typography. Use when publishing notes / blog posts / docs from Markdown sources, when generating a styled preview, or when feeding Markdown content into a static site.
---

# markdown-to-html

Plain `marked()` or `markdown-it` HTML works but looks default. `markdown-to-html` adds the touches that make rendered output feel intentional: typography, code highlighting, anchors, TOC, responsive images, and consistent spacing.

## When to use

- Generating HTML from Markdown notes for publishing or sharing.
- Embedding Markdown content into a static site or email.
- Building a docs site from Markdown sources.
- Previewing Markdown with full styling.

## When NOT to use

- The destination is a Markdown-aware platform (GitHub, GitLab, Notion). Just ship the .md.
- The destination is a PDF — go via `pdf-pro` from HTML, or via `weasyprint` directly.

## Conversion pipeline

1. **Parse the Markdown.** Use a parser that supports GFM at minimum: tables, task lists, fenced code, strikethrough, autolinks.
   - JS: `markdown-it` with plugins.
   - Python: `markdown` (with extensions) or `mistune` v3.
2. **Add plugins / extensions:**
   - Syntax highlighting (Prism, highlight.js, or Pygments).
   - Anchors on headings (slug + `#` link).
   - Table of contents (collect headings → render at `[TOC]` or top).
   - Footnotes.
   - Math (KaTeX) if the source has `$...$` or `$$...$$`.
3. **Sanitize.** If Markdown is user-supplied, sanitize the output with DOMPurify (JS) or bleach (Python). Trusted authoring can skip this.
4. **Wrap with shell HTML.** `<html><head>` (meta, title, stylesheet) → `<body>` → rendered content → `</body>`.
5. **Apply styles.** Inline CSS for emails; linked CSS for sites.

## Style targets

A baseline that works almost everywhere:

- Body: 16–18px, 1.6 line height, max-width ~70ch.
- Headings: scale 2.5 / 2 / 1.5 / 1.25 / 1.1 / 1 rem for h1–h6.
- Paragraphs: 1em bottom margin.
- Lists: indented by ~1.5em.
- Code inline: monospace + light background + small padding.
- Code blocks: monospace, full background, scroll on overflow.
- Tables: full-width, banded rows, sticky headers if long.
- Images: max-width 100%; height auto; caption from alt text.
- Links: underline + hover state.
- Blockquote: left border, subtle background, italic optional.

## Heading anchors

For every heading, add `id="<slug>"` and a small `#` icon that becomes a permalink on hover:

```html
<h2 id="introduction">
  <a class="anchor" href="#introduction">#</a>
  Introduction
</h2>
```

Slugs: lowercase, hyphenated, deduplicated.

## Table of contents

Strategy:

- Collect all h2 + h3.
- Render as a nested `<ul>` with `<a href="#slug">`.
- Insert at the top, in a sidebar, or wherever `[TOC]` appears in the source.

## Syntax highlighting

- **Prism** (lightweight, plugin-friendly) or **highlight.js** (more languages out of the box).
- Add the language class (`language-ts`, `language-bash`) on `<pre><code>`.
- Choose a theme that matches the host site; provide light + dark variants.

## Images

- `loading="lazy"` for non-hero images.
- `width` + `height` attributes if known (prevents layout shift).
- Wrap in `<figure>` with `<figcaption>` if the alt text is a real caption.

## Footnotes & math

- Footnotes: link forward to bottom of doc; back-reference link from footnote.
- Math: KaTeX renders inline `$x^2$` and block `$$ ... $$` — load KaTeX CSS in `<head>`.

## Email-specific

- All CSS inline (no `<style>` blocks, no `<link>` to stylesheets).
- Tables for layout where needed.
- Test in real clients — Outlook is the wildest.

## Workflow

1. **Pick the parser + plugins** based on the Markdown features used.
2. **Render content** to HTML fragment.
3. **Sanitize** if untrusted.
4. **Build the shell:** `<head>` with meta + styles + KaTeX/highlighter CSS.
5. **Inject content** plus optional TOC and footnotes.
6. **Validate.** Open in a browser; check anchors, code highlighting, responsiveness.
7. **Save** to `.html` and (optionally) compress assets.

## Output

A single `.html` file is portable. For a docs site, output a folder with `index.html` + assets/. Provide a `computer://` link.

## Pitfalls

- **No CSS, ships default browser styles.** Looks terrible. Always include a stylesheet.
- **Slug collisions.** Two `## Setup` headings → conflicting anchors. Deduplicate.
- **Line-numbered code that breaks at copy-paste.** Use a highlighter mode that excludes line numbers from copy.
- **Wide tables on mobile.** Wrap in a horizontally-scrolling container.
- **Forgotten alt text.** Bad for accessibility and SEO.
