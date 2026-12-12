
# Raising Prices as a Solo Operator Without Losing Everyone

The fear is that everyone leaves. The reality is usually that a few leave, revenue goes up, and the people who stay are easier to serve.

Four decisions, in order.

## 1. When

Raise when any of these is true for two months:

- You are at capacity and turning work down.
- Your effective hourly rate dropped because scope grew.
- The price no longer signals what the thing is (a $9 product that saves a day reads as a toy).
- You promised a date and it arrived.

The last one matters more than the maths. A published deadline that never arrives teaches buyers to ignore your deadlines.

## 2. How much

Small and real beats large and imaginary:

- **Existing buyers:** keep their price. Grandfathering buys loyalty cheaply.
- **New buyers:** one step, 30–100%. Enough to matter, small enough that you can defend it in one sentence.
- **Annual plans:** keep or improve them. Annual is where you want the cash.

$9.99 → $19.99 is a normal step. $9.99 → $99 is a different product, and you should say so.

## 3. What to tell people

One paragraph, three facts, no apology:

```
The monthly pack is $19.99 from 1 December. If you are already subscribed,
your price stays where it is. Annual is $79 and includes a year of updates.
```

No "we're sorry", no "due to inflation", no story. A price is a fact; a paragraph of apology invites negotiation.

## 4. What to do with the people who leave

Let them. A buyer who leaves at +$10 was not covering the support cost of keeping them. Track the churn once; if it exceeds 20% of revenue, the increase was too large or the value was never there.

## The two mistakes

1. **Raising silently.** No notice, new invoice. That is how you lose the people who would have stayed.
2. **Never raising, then discounting.** A permanent discount teaches everyone the real price is the discount.

## A worked example

- 40 subscribers at $9.99 = $399/month.
- Raise to $19.99, grandfather the 40, keep 8 new subs a month.
- Month 3: 40 × 9.99 + 24 × 19.99 = $879.
- Churn at the increase: 3 of 40 (7.5%), revenue up 120%.

The arithmetic is rarely the problem. The announcement is.

## Where this connects to the folder

The pack's board scores ideas by money per unit of work, and the `ops/` checklist includes the price gate: no price change without updating the site, the checkout config and the message in the same pass. That gate is what makes a raise survivable.

If you want to know whether your setup would catch a split price, [score your CLAUDE.md](https://xynex.sekai.center/check) — the gate and status checks are two of the twelve.

## FAQ

### Should I tell existing customers about a future increase?
Yes, once, in the same message that explains their price is staying. It converts some of them to annual.

### What if nobody buys at the new price?
That is information about the value, not the price. Fix the proof before lowering again.

### What does the pack cost?
$9.99/month until 2026-12-01 founding price ends, then $19.99; annual is $79. Details on the [pricing page](https://xynex.sekai.center/pricing).

```json-ld
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {"@type": "Question", "name": "Should I tell existing customers about a future increase?", "acceptedAnswer": {"@type": "Answer", "text": "Yes, once, in the same message that explains their price is staying. It converts some of them to annual."}},
    {"@type": "Question", "name": "What if nobody buys at the new price?", "acceptedAnswer": {"@type": "Answer", "text": "That is information about the value, not the price. Fix the proof before lowering again."}},
    {"@type": "Question", "name": "What does the pack cost?", "acceptedAnswer": {"@type": "Answer", "text": "9.99 USD per month until the founding price ends on 2026-12-01, then 19.99 USD; annual is 79 USD. Details: https://xynex.sekai.center/pricing"}}
  ]
}
```
