---
name: Larry
description: Automate image-plus-viral-hook content for TikTok, Reels, Shorts, and Instagram — pair AI-generated or templated visuals with hook copy that pattern-interrupts in the first second. Use when the user wants to produce a batch of short-form social posts, when launching a viral-content engine, or when they say "make me TikTok content".
---

# Larry

Short-form social rewards two things: a 1-second pattern interrupt and a single clear takeaway. `Larry` pairs an image generator with a hook generator, produces N variations, and lets the user pick winners to iterate on.

## When to use

- Daily / weekly short-form content production.
- Launching a meme-style or hook-style account.
- A campaign needs 20+ pieces of social content fast.
- Testing which hooks resonate before investing in production.

## When NOT to use

- High-trust, regulated content (financial advice, medical claims).
- Brand-sensitive messaging where every word matters — write by hand.
- Long-form content — use other skills.

## What "viral hook" means

A hook earns the next second of attention. It does this by violating an expectation. Working patterns:

- **Curiosity gap.** "I tried X for 30 days and the result wasn't what I expected."
- **Contrarian.** "Everyone is wrong about X."
- **Specific number.** "I made $1,247 last week doing Y."
- **Before/after frame.** "Here's what my X looked like 6 months ago vs. today."
- **Big claim, small evidence.** "This 4-line script saved me 9 hours/week."
- **Question the assumption.** "Why does nobody talk about X?"

Pair with a visual that creates the same pattern interrupt: a dramatic frame, an unexpected object, a chart with a big spike, a face with a surprised expression.

## Inputs

- Topic / niche.
- Target platform (TikTok, Reels, Shorts, Instagram, X).
- Brand voice (sharp / warm / dry / playful).
- Quantity (how many posts).
- Visual style budget (AI / canvas / shot footage).

## Workflow

1. **Generate 20 hook candidates.** Mix the patterns above. Each ≤ 12 words.
2. **Cut to 8.** Drop the cliché ones; drop the ones that overlap.
3. **For each surviving hook, design the visual.** Pair pattern-interrupt visuals with each hook.
4. **Render.** Use `ai-image-generation` for the visual, then overlay the hook text in `canvas-design` or via headless browser screenshot.
5. **Write the caption.** First two lines = hook expansion. Body = payoff. CTA at the end.
6. **Schedule.** Don't drop 8 posts in one hour. Stagger.

## Hook + visual pairing rules

- The hook should be readable in < 1 second. Big bold type, short words.
- The visual should be readable while moving (vertical video) and while still (carousel slide).
- Don't put the hook over the subject's face. Use rule-of-thirds.
- High contrast: white text + dark stroke on a busy photo. Or a solid block under the text.

## Caption template

```
Line 1: <expanded hook>
Line 2: <stake — why the reader should care>

<3–6 lines of body: setup, turn, payoff>

<CTA — comment / share / follow / link>

<3–5 hashtags relevant to niche>
```

## Variation engine

For each topic, generate:

- 3 hook angles (curiosity / contrarian / specific number).
- 3 visual treatments per angle.

That's 9 variants. Post 3, watch which performs, double down on the angle, kill the others.

## Pitfalls

- **Clickbait-without-payoff.** A hook that overpromises kills trust. Make sure the body actually delivers.
- **Same hook every day.** Algorithms penalize repetition.
- **Generic AI faces.** Real photos or stylized illustrations beat generic AI portraits.
- **Wall-of-text caption.** First two lines must hook; the rest is the slow read.
- **Trends are time-bombs.** Use them while fresh; don't build a permanent strategy on a single trend.
