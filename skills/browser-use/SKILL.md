---
name: browser-use
description: Lower-level browser automation primitives for tasks that don't need the full agent-browser orchestration — single-page screenshots, quick form fills, headless renders for OG images, or scripted bulk URL processing. Use when you need fast, deterministic browser work; reach for agent-browser when the flow is conversational or multi-step.
---

# browser-use

A thinner, scriptier counterpart to `agent-browser`. `browser-use` exposes raw primitives (open page → do thing → close) and is meant for batch jobs where deterministic scripts beat interactive planning.

## When to use

- Render N URLs to PNG/PDF for thumbnails or archiving.
- Apply the same scraping recipe to a list of URLs.
- Generate OG images by rendering an HTML template and screenshotting.
- Run a synthetic check (does the page load? is the title right? is element X present?).
- Smoke-test a deploy: hit 10 pages, assert no console errors.

## When NOT to use

- Multi-step interactive flows (login → navigate → fill → submit → wait → extract) — that is `agent-browser`.
- One-off questions about a single page — `agent-browser` with conversational planning is faster.

## Primitives

- `open(url, { wait: 'load' | 'domcontentloaded' | 'networkidle' })` → page handle.
- `screenshot(page, { fullPage?, clip? })` → PNG buffer.
- `pdf(page, { format, margin })` → PDF buffer.
- `text(page, selector?)` → rendered text.
- `html(page, selector?)` → rendered HTML.
- `eval(page, fn)` → run JS in page context, return result.
- `click(page, selector)`, `type(page, selector, value)` → basic input.
- `close(page)` — always do this.

## Recipes

### Bulk URL → screenshot

```ts
for (const url of urls) {
  const page = await open(url, { wait: 'networkidle' })
  await screenshot(page, { fullPage: true, out: `./shots/${slug(url)}.png` })
  await close(page)
}
```

### OG image from template

Render `og.html?title=...&author=...` at 1200×630 → screenshot → PNG.

### Synthetic check

```ts
const page = await open(url, { wait: 'load' })
const title = await text(page, 'title')
const hasCTA = !!(await eval(page, () => document.querySelector('[data-cta]')))
const consoleErrors = page.consoleErrors
await close(page)
return { title, hasCTA, consoleErrors }
```

### Bulk scrape

For each URL: open → wait for selector → extract → close. Concurrency 4–8; back off on errors.

## Workflow

1. **Define the recipe once.** Inputs, outputs, success criteria.
2. **Loop over the list.** Concurrency limit (usually 4–8).
3. **Persist intermediates.** Save raw HTML and screenshot per URL so you can re-extract without re-fetching.
4. **Aggregate and report.** Successes, failures, error categories.

## Tactics

- **Throttle politely.** 100–500ms between requests to the same origin.
- **Resource blocking.** Block images / fonts / 3rd-party scripts if you only need text — way faster.
- **Realistic UA + viewport.** Many sites serve different markup to "headless".
- **Idempotent output paths.** Use slugged filenames so re-runs overwrite the same file.

## Pitfalls

- **Forgetting to close pages.** The browser process bloats fast.
- **Network-idle traps.** Some pages never go idle (analytics, polling). Use a timeout fallback.
- **PDF margin defaults.** Default margins waste a lot of page. Set explicitly.
- **Concurrency too high.** 50 parallel pages will OOM the browser.
