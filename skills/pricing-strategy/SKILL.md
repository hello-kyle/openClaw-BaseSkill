---
name: pricing-strategy
description: Decide and validate pricing tiers, packaging, free / trial structures, and price points for SaaS, services, or info products. Use when launching a paid product, repricing an existing one, designing tier boundaries, or when conversion to paid is lower than expected.
---

# pricing-strategy

Pricing is positioning. The number on the page tells the buyer who you think they are, what category you compete in, and how much value to expect. `pricing-strategy` helps the agent work through the inputs systematically, not by copying a competitor.

## When to use

- Launching a paid product or new tier.
- Repricing after a pivot, scope change, or competitive shift.
- Free-trial / freemium decisions.
- Conversion to paid is below expectation.

## When NOT to use

- The product hasn't validated demand. Fix that first.
- The user wants a "right price" from one input. There isn't one.

## Inputs to gather

| Input | Why |
|---|---|
| Who is the buyer? (Role, budget authority) | Pricing must fit their approval workflow. |
| What does this replace? | Alternatives anchor what's "reasonable". |
| What value does it create? | Revenue gained / cost avoided / time saved. Translate to $ if possible. |
| Sales motion | Self-serve, sales-assisted, enterprise. Different motions support different prices. |
| Unit economics | What's the cost to serve at each tier? Margin floor? |
| Current data | Conversion rates, ACV, churn, expansion if existing product. |

## Frameworks

### Value-based vs. cost-plus vs. competitor-based

- **Value-based** is best. Price as a fraction of the value created. Hard to do; needs customer interviews.
- **Cost-plus** is the floor. Don't price below cost.
- **Competitor-based** is a sanity check, not a strategy.

### Anchoring with tiers

3 tiers is the sweet spot for self-serve. Sometimes 4 with a free or enterprise sentinel.

- Free / Trial — low friction trial.
- Self-serve paid (one or two tiers).
- Sales-led / Enterprise — "contact us" / custom.

The middle tier is the target. It should be the "obvious" choice — that's where you put the features 80% of users actually need.

### Packaging by value metric

Pick the dimension that scales with customer value:

- Seats (when collaboration is the value).
- API calls / requests (when usage is the value).
- Customers / contacts / records managed.
- Storage / compute (when those are the bottleneck).
- Features (only if features cleanly tier).

Avoid metering on something the customer can't predict, or that punishes their growth.

### Freemium vs. trial

- **Freemium** when (a) marginal cost is near zero, (b) free users create network effects, or (c) the product has natural upgrade triggers built in.
- **Trial** (14–30 days) when (a) the value is clear and time-bounded, or (b) marginal cost is meaningful.
- **Reverse trial** (full features for 14 days, then drop to free) bumps initial activation.

### Price points

- **Charm pricing** ($19, $49, $99) for consumer / lower-end self-serve.
- **Round numbers** ($20, $50, $100) for higher-end and B2B.
- **3× ratios between tiers** ($29 / $99 / $299) read as proportional.
- **End the visible tier list with a "custom"** option when there's a meaningful enterprise segment.

## Workflow

1. **Anchor on value.** With 3–5 customers, estimate what the product is worth to them. Get to a $ per month.
2. **Check the floor.** Cost-to-serve + reasonable margin.
3. **Sketch tier boundaries.** What features differentiate one tier from the next? Use the value metric.
4. **Set initial prices.** Three tiers, ~3× ratio between.
5. **Stress-test.** Roleplay 3 buyer personas. Does each pick the tier you expect?
6. **Ship.** Watch conversion to paid, distribution across tiers, churn.
7. **Adjust.** Quarterly review. Move slowly — frequent price changes erode trust.

## Pricing-page tactics

- One CTA per tier.
- Highlight the recommended tier visually.
- Show annual savings vs. monthly explicitly.
- Show what's *not* included in lower tiers, not just what is.
- FAQ below the table — handle the 5 most common objections.
- Show currency switcher if international.

## Common pitfalls

- **Pricing yourself low to win sign-ups.** Cheap → "must not be serious".
- **Pricing yourself high without proof.** Sales pipeline stalls.
- **Per-seat pricing on tools used by a few in a big org.** Caps revenue.
- **Metered pricing the customer can't predict.** Trust killer.
- **No annual discount.** Leaving cash on the table.
- **Grandfathering forever.** Eventually you can't sustain it. Set an end date.

## Output template

```
Product: <name>
Buyer: <role> / budget: <range>
Value frame: <what we deliver, in $/month>
Cost floor: <COGS per seat / per unit>

Tiers
  Free / Trial: <duration, what they get>
  Starter: $<n>/month  ·  value metric: <unit, limit>  ·  for: <persona>
  Pro:     $<n>/month  ·  value metric: <unit, limit>  ·  for: <persona>
  Enterprise: custom  ·  triggers: <SSO, SLA, volume>

Annual discount: <%>
Free trial: <days, conditions>

Key bets:
  - <assumption that, if wrong, would force a reprice>

Review cadence: quarterly
```

## Pitfalls

- **Copying competitors.** Their costs, audience, and motion differ.
- **Surveys for willingness-to-pay.** Notoriously unreliable — actual conversion is the only signal.
- **Hidden fees.** Trust killer; bake everything into the headline price.
