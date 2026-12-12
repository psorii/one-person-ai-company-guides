
# How to Write a Brief an AI Agent Can Actually Follow

A prompt asks for output. A brief assigns work. The difference is seven fields, and it is the difference between a reply you have to re-do and a file you can ship.

## The seven fields

1. **Outcome** — one sentence, the thing that exists afterwards.
2. **Paths** — the exact files or folders this task may touch. Nothing else is in scope.
3. **Definition of done** — file + check + next step, stated in the brief, not implied.
4. **Check** — the command that proves it. `npm test`, `curl -I`, a screenshot at two widths.
5. **Constraints** — what must not change: prices, keys, other folders, tone, dependencies.
6. **Gates** — which actions need your yes before they happen.
7. **Handoff** — what the next session needs to know, in three lines.

## A filled example

```
Outcome: pricing page shows $19.99/month and $79/year, all buy buttons work.
Paths: public/pricing.html, public/zh/pricing.html, checkout.json
Done:   files changed + selftest passes + screenshot 390px + status note
Check:  node tools/selftest.mjs (expect 55/55)
Constraints: do not change copy outside price lines; do not touch /order
Gates: none (no publish, no deploy)
Handoff: done / open / next, to STATUS/pricing.md
```

That is 90 seconds of writing and removes an hour of review.

## What a brief is not

- **Not a wish list.** Three outcomes in one brief produces one outcome and two excuses.
- **Not a tutorial.** If the agent needs to learn the domain first, that is a separate research brief.
- **Not a conversation starter.** "Let's explore" is how you get a summary instead of work.

## The two fields people skip

**Check.** Without it, "done" is an opinion. With it, disagreement becomes a failing command.

**Constraints.** Without them, an agent optimising for the outcome will edit whatever is in the way — including the price file you were still drafting.

## Writing one in four steps

1. Say the outcome in one sentence, with a number if there is one.
2. List the paths. If you cannot name them, the task is not ready.
3. Paste the check command from your repo.
4. Add the three-line handoff requirement.

Then send it and read only the status note.

## Why this scales

Five sessions with five briefs behave like a small team. Five sessions with five prompts behave like five people guessing. The brief is the cheap part; the rework is the expensive part.

The pack ships brief templates with these seven fields, plus the `ops/` gates that decide what may leave the folder. See the [pricing page](https://xynex.sekai.center/pricing) — $19.99/month or $79/year.

## FAQ

### How long should a brief be?
Under 200 words. If it needs more, split the task.

### Can I reuse a brief?
Yes, as a template — but re-check the paths and the check command each time.

### What does the pack cost?
$19.99 per month, or $79 per year. Details on the [pricing page](https://xynex.sekai.center/pricing).

```json-ld
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {"@type": "Question", "name": "How long should a brief be?", "acceptedAnswer": {"@type": "Answer", "text": "Under 200 words. If it needs more, split the task."}},
    {"@type": "Question", "name": "Can I reuse a brief?", "acceptedAnswer": {"@type": "Answer", "text": "Yes, as a template — but re-check the paths and the check command each time."}},
    {"@type": "Question", "name": "What does the pack cost?", "acceptedAnswer": {"@type": "Answer", "text": "19.99 USD per month, or 79 USD per year. Details: https://xynex.sekai.center/pricing"}}
  ]
}
```
