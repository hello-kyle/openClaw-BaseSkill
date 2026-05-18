---
name: url-to-markdown
description: Convert any web page to clean, readable Markdown — stripping nav, ads, sidebars, scripts, and tracking — while preserving headings, lists, tables, code blocks, and images. Use when archiving articles, building a knowledge base, feeding articles into LLM workflows, or capturing a snapshot of a page for citation.
---

# url-to-markdown

Web pages are 80% noise. `url-to-markdown` keeps the article body and discards the rest, producing Markdown that's safe to embed in docs, send to LLMs, or commit to a repo.

## When to use

- Archiving articles into a personal knowledge base.
- Feeding web content into LLM workflows where token efficiency matters.
- Generating clean citations.
- Cross-platform reading (Markdown renders anywhere).

## When NOT to use

- The page is JS-heavy and the content only renders after interaction → first use `agent-browser` to fetch the rendered DOM, then convert.
- The page is behind a paywall or login you don't have permission to bypass.
- The conversion is for republication (respect copyright).

## Capabilities

- **Strip chrome:** nav, header, sidebar, ads, footer, related-articles, share widgets, tracking pixels.
- **Preserve structure:** headings (h1–h6), ordered/unordered lists, code blocks (with language), blockquotes, tables.
- **Preserve images:** keep the `<img>` as `![alt](src)`; optionally download images locally.
- **Preserve links:** convert to inline Markdown `[text](url)`.
- **Resolve relative URLs** to absolute.
- **Capture metadata:** title, author, publish date, canonical URL — into Markdown frontmatter.

## Workflow

1. **Fetch the page.**
   - Try HTTP fetch first (`requests` / `httpx` / `fetch`).
   - If the body is empty, JS-only, or shows a "enable JavaScript" page → fall back to a headless browser (`agent-browser`) and grab the rendered HTML.
2. **Identify the article body.** Use a readability library (`readability-lxml`, `mozilla/readability`, `trafilatura`).
3. **Sanitize.** Strip scripts, iframes, `noscript`, comments. Drop empty paragraphs.
4. **Convert to Markdown.** Use a converter (`markdownify`, `html2text`, `turndown`).
5. **Resolve URLs.** Absolutize image and link URLs against the page URL.
6. **Add frontmatter.**

```yaml
---
title: <title>
author: <author or "unknown">
published: <iso date or "unknown">
source: <canonical url>
fetched: <iso datetime>
---
```

7. **Save.** File name: `<slug-from-title>.md`. Use the slug from the canonical URL if available.

## Edge cases

- **Multi-page articles** — detect pagination links and concatenate.
- **Newsletters / Substack** — usually clean; readability handles them well.
- **Tutorials with code** — make sure code blocks preserve the language hint.
- **Tables** — `markdownify` produces GFM-style tables; complex nested tables may not survive.
- **Image-heavy pages** — optionally download images to a sibling folder and rewrite links.
- **PDFs masquerading as web pages** — detect `Content-Type: application/pdf` and route to `pdf-pro`.

## Quality checks

- Final Markdown < 50% of source HTML length (typical noise ratio).
- All headings present and in order.
- No `<script>`, `<style>`, `<iframe>`, tracking pixels in the output.
- Images load (broken-link check on a sample).

## Output

Return the Markdown content. If batched, save each as `<slug>.md` under a folder, plus an `index.md` listing all sources.

## Pitfalls

- **JS-rendered content lost.** Without a headless render, you get an empty shell. Detect and escalate.
- **Tables mangled.** Inspect tables on a sample page before promising the whole batch.
- **Relative image URLs broken.** Resolve to absolute against the page URL.
- **Forgetting frontmatter.** Without source URL and date, the snapshot loses provenance.
- **Republishing copyrighted content.** This skill is for archival / personal use; respect the original publisher's terms.
