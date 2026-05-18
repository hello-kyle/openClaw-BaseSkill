---
name: audit-website
description: Run a holistic health audit on a website — performance, accessibility, SEO basics, mobile usability, security headers, broken links, and content gaps. Use when the user asks "review my site", when preparing for a launch, after a redesign, or quarterly as preventative maintenance.
---

# audit-website

`audit-website` is the broad sweep. It catches the things that matter across categories: speed, accessibility, SEO hygiene, mobile UX, security, and content. Deep dives in any category have their own skills.

## When to use

- Before a launch.
- After a redesign or migration.
- Quarterly maintenance.
- Diagnosing "the site feels off / slow / something is wrong".

## When NOT to use

- For deep SEO work — use `seo-audit`.
- For CRO on one page — use `page-cro`.
- For brand-only critique — use `web-design-guidelines`.

## Categories and what to check

### Performance

- **Lighthouse / PageSpeed** on the top 5 templates (home, product, post, list, contact).
- **Core Web Vitals** for the last 30 days from Search Console / CrUX.
  - LCP ≤ 2.5s, INP ≤ 200ms, CLS ≤ 0.1.
- Big assets: any image > 200 KB? Any JS bundle > 200 KB?
- Render-blocking resources in `<head>`.
- Image format: AVIF/WebP for raster; SVG for icons.
- Self-hosted fonts? Or third-party with `font-display: swap`?

### Accessibility

- Run an automated check (axe-core, Lighthouse a11y).
- Color contrast for body text.
- Form fields with labels.
- Image alt text present (and meaningful, not "image1").
- Keyboard nav: tab through the page.
- Focus indicators visible.

### SEO basics

- Each page has a unique `<title>` and `<meta description>`.
- One `<h1>` per page.
- Canonical URLs set.
- Open Graph / Twitter cards set.
- `robots.txt` correct, `sitemap.xml` present and linked.
- No `noindex` left over from staging.
- Structured data (Schema.org) on key templates.

### Mobile usability

- Viewport meta tag present.
- Tap targets ≥ 44 × 44 px.
- No horizontal scroll on common widths (360, 390, 414).
- Forms usable on mobile (input types, autocomplete, autocapitalize).

### Security headers

- `Content-Security-Policy` (at least a baseline).
- `Strict-Transport-Security` (HSTS).
- `X-Content-Type-Options: nosniff`.
- `Referrer-Policy: strict-origin-when-cross-origin`.
- HTTPS everywhere, no mixed content.

### Broken assets / links

- Crawl the site (limited depth) and list:
  - 404s.
  - Redirect chains > 1 hop.
  - Mixed-content asset URLs.
  - Images returning non-2xx.

### Content gaps

- Pages with thin content (< 100 words) on a content site.
- Pages with no internal links pointing to them.
- Pages without a clear primary CTA.

## Workflow

1. **Define scope.** Whole site? Top 10 pages? Subdomain?
2. **Run the automated tools.** Lighthouse, axe, link crawler. Collect raw output.
3. **Manual spot-checks.** Templates beyond the homepage. Mobile. Logged-in vs. logged-out.
4. **Aggregate.** Group findings by category and severity.
5. **Prioritize.** A "top 10 fixes" list with effort estimate.

## Output template

```
Site: <url>  ·  Date: <iso>

Top 10 fixes (by impact / effort):
  1. ...
  2. ...

Performance
  LCP (top 5 pages): <values>
  Issues: <bullets>

Accessibility
  Issues: <bullets>

SEO basics
  Issues: <bullets>

Mobile
  Issues: <bullets>

Security
  Issues: <bullets>

Broken / dead
  404s: <list>
  Redirect chains: <list>
  Mixed content: <list>

Content gaps
  Thin pages: <list>
  Orphan pages: <list>
```

## Pitfalls

- **Lighthouse score chasing.** The numbers shift; the underlying issues are what matter.
- **Auditing only the homepage.** Most issues are template-level — check the templates.
- **Ignoring real-user metrics.** Field data (CrUX) trumps lab Lighthouse.
- **Listing 200 issues.** Prioritize. 10 fixes that matter > 200 nits.
