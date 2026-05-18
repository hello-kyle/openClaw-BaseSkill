---
name: programmatic-seo
description: Generate large numbers of SEO-friendly pages programmatically from a dataset — directories, comparisons, location pages, integration pages, glossaries. Use when the user wants to capture long-tail search traffic at scale, has a structured dataset, and asks "can I make a page for every X?".
---

# programmatic-seo

Programmatic SEO (pSEO) turns one template into 100–100,000 pages, one per row in a dataset. Done well it captures long-tail traffic Google rewards with consistent visits. Done badly it produces thin, duplicate spam Google deindexes.

## When to use

- You have a structured dataset (CSV, database, API).
- There's a clear, repeatable search intent across the dataset (e.g. "X vs Y", "X in [city]", "best X for [use case]").
- Each generated page can be genuinely useful — not just "$keyword in $city" stuffed into a template.

## When NOT to use

- The dataset is small (< 50 rows) — write by hand.
- The pages would be near-duplicates with only a name swapped.
- The topic is YMYL (your money or your life — health, finance, legal) without expert review.

## Page types that work

- **Directories.** "Best CRM software" + page per vendor.
- **Comparisons.** "Notion vs Coda" + page per pair.
- **Locations.** "Plumbers in [city]" with real local data.
- **Integrations.** "Connect [tool A] to [tool B]" with real instructions.
- **Glossaries.** Long-tail term + definition + examples.
- **Calculators.** Input → result + adjacent content.

## The dataset

You need at minimum:

1. The primary entity (vendor, city, tool, term, integration).
2. **Unique facts per row** — what makes this page non-duplicate. Price, founding year, features, population, distance.
3. **Verified sources.** Where each fact came from. Required for trust.

If two rows would generate near-identical content, your dataset is too thin.

## Template structure

Each page should have:

- **Unique title** matching search intent.
- **Unique meta description.**
- **Hero block** with the entity name and 1-sentence summary.
- **Facts table** with row-specific data.
- **Body** — 200–500 words of useful, varied content. Don't fill with boilerplate.
- **Related entities** — internal links to similar pages.
- **FAQ or schema** when appropriate (schema markup gets rich results).
- **Updated date** — Google rewards freshness.

## Internal linking

- Hub page links to all generated pages.
- Generated pages link to 3–10 related generated pages.
- Generated pages link to relevant non-generated content (guides, blog).
- Use breadcrumb structure: Home > Category > Entity.

## Quality controls

- **No thin pages.** Every page must add value beyond "$entity + boilerplate".
- **No duplicate text blocks.** Vary intros and conclusions per row or per cluster.
- **Manual sample review.** Spot-check 20 random pages. If 5 are thin, the template is broken.
- **Robots gate.** Generate to a `noindex` subpath first, review, then flip to indexable.
- **Set caps per cluster.** Don't generate 50K pages until 500 are indexed and ranking.

## Workflow

1. **Validate intent.** Search 5–10 examples on Google. Do real pages already rank? What do they include?
2. **Build the dataset.** Verify completeness and unique facts per row.
3. **Build the template.** Keep it modular — facts table, body, related, FAQ.
4. **Generate a pilot batch** (50 pages) under `/path/sample/`.
5. **Submit a sitemap** for the pilot only.
6. **Wait 2–4 weeks.** Watch indexing rate, impressions, average position in Search Console.
7. **Iterate.** If indexing is good and pages are getting impressions, expand. If not, fix the template before scaling.
8. **Maintain.** Refresh data quarterly. Pages with stale data lose rankings.

## Tactics

- **Cluster within the corpus.** "All cities in California" feels more cohesive than 50,000 random cities.
- **Add original data.** Surveys, internal stats, unique scraping — these can't be copied.
- **User-generated layer.** Reviews, comments, ratings produced by real users boost depth.
- **Schema markup.** ItemList, Product, FAQ, LocalBusiness — get rich results.

## What kills pSEO sites

- Templates that look algorithmically generated (because they are).
- No unique data per row.
- Internal linking that creates spider traps (faceted filters everywhere).
- Stale data 12+ months old.
- Scraping from competitors with no transformation.

## Output template (plan)

```
Cluster: <intent>
Estimated pages: <n>
Dataset source: <where>
Unique fact set: <list>
Template sections: <list>
Internal linking plan: <hub + neighbors>
Quality gates: <noindex sample, review N, expand>
Refresh cadence: <quarterly / monthly>
```

## Pitfalls

- **Generating before validating intent.** If no one is searching, no one is reading.
- **Same boilerplate intro on every page.** Google catches it.
- **No moat.** If anyone with the same dataset can make the same site, your rankings are temporary.
- **Indexing too fast.** Crawl budget penalties on huge new sites with low authority.
