---
name: seo-audit
description: Run a focused SEO audit — technical SEO, on-page signals, content quality, internal linking, backlinks, and Core Web Vitals. Use when organic traffic is flat or declining, when launching a new site that needs to rank, before/after migrations, or when the user wants a prioritized list of SEO fixes.
---

# seo-audit

Where `audit-website` is broad, `seo-audit` goes deep on search. The output is a prioritized list of fixes that, in order, will move rankings or organic traffic.

## When to use

- Organic traffic is flat or declining.
- New site / new domain / new section.
- Pre or post migration.
- After Google algorithm updates.
- Competing for a high-value keyword cluster.

## Pillars

### 1. Technical SEO

- **Indexability.** `robots.txt`, `meta robots`, `X-Robots-Tag`. Anything `noindex` that shouldn't be?
- **Crawlability.** `sitemap.xml` present, linked, accurate, ≤ 50,000 URLs per sitemap. Internal links reachable without JS.
- **Canonicals.** Each URL canonicalizes to one preferred form. No self-referencing inconsistencies. No conflicting hreflang.
- **Status codes.** No 5xx in production. 301 (not 302) for permanent redirects. No redirect chains.
- **HTTPS.** Everywhere. No mixed content.
- **Pagination / faceted nav.** `rel="next/prev"` is deprecated; instead use clean URLs and let Google figure it out — but block infinite filter combos with `noindex` or robots.txt.
- **Schema.org.** Valid JSON-LD for article, product, FAQ, breadcrumb, etc., where applicable. Test with the Rich Results tool.

### 2. On-page

- One unique `<title>` per page, 50–60 chars, primary keyword near the start.
- Unique `<meta description>`, 140–160 chars, written for clickability (not stuffed with keywords).
- Single `<h1>` matching intent.
- Heading hierarchy: h2 / h3 reflect outline.
- URL structure: short, lowercase, hyphenated, no params for indexable pages.
- Image alt text: descriptive, includes the entity where natural.
- Internal links: descriptive anchor text (not "click here").

### 3. Content

- **Intent match.** For each target keyword, is the page satisfying the search intent (informational / transactional / navigational)?
- **Depth.** Top-ranking pages tend to cover the topic comprehensively. Identify subtopics missing from your page.
- **Freshness.** Update or redirect pages older than 2 years on volatile topics.
- **Thin pages.** Less than ~300 words and not specifically valuable. Either expand or noindex.
- **Duplicate content.** Multiple URLs, multiple meta titles, same body. Canonical or consolidate.

### 4. Internal linking

- Every important page should be reachable in ≤ 3 clicks from the homepage.
- Orphan pages = traffic deserts. Find and link them.
- Money pages get more internal inbound links than pillar pages above them.
- Anchor text varies and matches intent.

### 5. Backlinks

- Total referring domains trend (Ahrefs / SEMrush). Growing? Flat? Falling?
- Toxic links (PBNs, spam) — disavow if material.
- Competitors' backlinks: what do they have that you don't?

### 6. Core Web Vitals

- LCP ≤ 2.5s, INP ≤ 200ms, CLS ≤ 0.1 — for the top templates.
- Field data (CrUX in Search Console) beats lab data.
- The most common offenders: hero image not optimized, third-party scripts (chat, analytics, ads), JS-heavy headers.

## Keyword work

- Map current ranking keywords (from Search Console) to pages.
- Identify striking-distance keywords (positions 5–20) and the page that ranks for each. These are the highest-leverage fixes.
- For each striking-distance pair, list 3 fixes: improved title/meta, added subtopic coverage, internal link with the right anchor.

## Workflow

1. **Crawl** the site (Screaming Frog / Sitebulb / equivalent).
2. **Export** indexability, canonicals, status codes, titles, metas, h1s.
3. **Pull Search Console** data: top queries, top pages, CTR, position, Core Web Vitals.
4. **Pull backlinks** from Ahrefs / SEMrush.
5. **Cluster issues** by category.
6. **Prioritize** by impact (traffic potential) and effort (engineering cost).

## Output template

```
Domain: <url>
Indexed pages: <n>  ·  Sitemap pages: <n>  ·  GSC clicks 28d: <n>

Critical (broken, deindexed, wrong canonical)
  - ...

Striking-distance keywords (top wins)
  | keyword | page | position | suggested fix |
  | ------- | ---- | -------- | ------------- |

Technical SEO fixes
  - ...

On-page fixes
  - ...

Content gaps
  - ...

Internal linking
  - ...

Top 10 prioritized actions
  1. ...
```

## Pitfalls

- **Keyword stuffing.** Doesn't work post-2014. Write for the reader.
- **Chasing nofollow disavows.** Mostly noise unless you have a manual penalty.
- **Snapshot mentality.** SEO compounds; one audit moves traffic over months, not days.
- **Migration without 301 map.** The fastest way to lose rankings.
