---
name: page-cro
description: Optimize a single landing or product page for conversion — hero, social proof, objections, CTAs, friction, mobile, and analytics setup. Use when the user has a page that gets traffic but doesn't convert, before a big traffic push, or to A/B test the right things in the right order.
---

# page-cro

Most "CRO" work makes random changes and hopes. `page-cro` runs a structured pass: what's the page trying to do, where is conversion leaking, which intervention is highest leverage, how do we measure the result.

## When to use

- A page has meaningful traffic (≥ 1000 visits/week) but conversion is below target.
- About to drive paid traffic — fix obvious leaks first.
- Repositioning or relaunching a page.
- The team is A/B testing but unsure what to test next.

## When NOT to use

- The page has no traffic — you're tuning a car that hasn't been started.
- Visual / brand work — use `web-design-guidelines`.
- The funnel issue is upstream (wrong audience) — fix targeting first.

## The CRO checklist

### Above the fold (first 600px)

1. **Headline answers "what is this for me?"** In ≤ 12 words.
2. **Subhead expands.** One sentence with concrete proof.
3. **One primary CTA.** Above the fold, visually dominant.
4. **One supporting visual.** Product screenshot, demo gif, hero shot. Not stock photo.
5. **One trust signal.** A logo strip, a "X customers", or one specific testimonial.

### Body

6. **Three benefits, not features.** Each benefit answers "what does this let me do?". One sentence each.
7. **Show, don't tell.** Screenshots or short demo clip per benefit.
8. **Specific testimonials with name + role + photo.** Generic = forgettable.
9. **Comparison table** if competing against an obvious alternative.
10. **Pricing visible** (or "see pricing" 1 click away). Hiding price loses qualified buyers.

### Objection handling

11. **FAQ block addressing top 5 objections.** Pull these from sales calls, support tickets, or user interviews — don't invent.
12. **Risk reversal.** Money-back, no credit card, cancel anytime, free tier — whichever is real.
13. **Security / privacy block** where applicable (SOC2, GDPR, on-prem).

### Closing

14. **Repeat the CTA.** Same wording as the top CTA.
15. **One last trust signal.** Customer count, press logo, big customer testimonial.

### Form / signup

16. **Minimum fields.** Each field has a measurable conversion cost.
17. **Labels above fields.** Placeholder is not a label.
18. **Format hints in plain view.** "We'll never share this email" next to email field.
19. **Clear loading + success states.** Don't leave users guessing.

### Mobile

20. **Tap targets ≥ 44 × 44 px.**
21. **CTA visible above mobile fold.**
22. **Form fields use proper input types** (`email`, `tel`, `number`).
23. **No horizontal scroll** at 360 / 390 / 414 px.

### Performance

24. **LCP ≤ 2.5s, INP ≤ 200ms, CLS ≤ 0.1.** Every 100ms LCP improvement is roughly a conversion bump on mobile.
25. **Hero image optimized.** AVIF/WebP, correct dimensions, no `<img>` without size attributes.
26. **No render-blocking third-party scripts.** Defer chat widgets, analytics, ads.

### Analytics

27. **Conversion event fires reliably.** Test it.
28. **Page-level events for scroll depth, CTA clicks, form starts.** So you can see *where* people drop.
29. **Heatmap or session-replay** running so qualitative signal is available.

## Workflow

1. **Pull the data.** Last 30 days: traffic source mix, conversion rate by source, bounce, scroll depth, top exit points.
2. **Watch 10 session recordings.** Patterns will jump out — repeated rage clicks, scroll-to-bottom-then-leave, etc.
3. **Run the checklist.** Mark each item ✓ / ✗ / weak.
4. **Prioritize.** Highest leverage first: hero clarity, CTA prominence, form friction, page speed. Visual polish comes last.
5. **Pick one change to test.** A/B test, sized for your traffic. Don't change 5 things at once.
6. **Wait for significance.** Stop watching daily; calling early gives false wins.
7. **Document the result.** Even null results — they prevent re-testing the same thing.

## Common high-leverage fixes

- Headline that names the audience explicitly ("For solo founders shipping their first SaaS").
- Replace stock-photo hero with product screenshot.
- Add a 30-second demo video above the fold.
- Cut form fields by half.
- Add 1–3 specific customer testimonials with photos.
- Hide / clarify confusing nav items.
- Remove a secondary CTA that competes with the primary.

## Output template

```
Page: <url>
Date: <iso>
Conversion 30d: <rate>  ·  traffic 30d: <visits>

Checklist findings
  Above the fold: ✓ / ✗ per item
  Body: ...
  Objections: ...
  Closing: ...
  Form: ...
  Mobile: ...
  Performance: ...
  Analytics: ...

Top 3 hypotheses (by expected lift)
  1. Hypothesis: ...  ·  test design: ...  ·  metric: ...
  2. ...
  3. ...

What to test first: <one hypothesis> · run for <duration> · significance threshold <95%>
```

## Pitfalls

- **Testing without instrumentation.** If you can't measure, don't change.
- **Stacking tests.** One variable per test or you can't attribute lift.
- **Calling tests early.** Stat sig is not "I saw a 12% lift after one day".
- **Optimizing for the wrong metric.** Bounce rate isn't conversion. Click-through isn't activation.
- **Local maxima.** Tiny incremental tweaks beat each other; redesign occasionally to find a different hill.
