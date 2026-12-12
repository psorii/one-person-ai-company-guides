
# When to Kill an Agent Session (and Why Restarting Is Cheaper)

Every long session carries everything that happened in it: failed attempts, reverted edits, abandoned plans. You pay for that on every later turn, and the agent gets worse at following the brief because the noise competes with it.

Restarting is not losing progress. It is dropping weight.

## Four signals to stop

1. **Two failed attempts at the same step.** The third attempt in the same context usually repeats the second.
2. **The agent cites something you reverted an hour ago.** Context is now actively wrong.
3. **More than ~50 turns.** Diminishing returns start well before the limit.
4. **You are re-explaining the goal.** If the brief has to be restated, the session has drifted from it.

Any one is enough. Do not wait for all four.

## The handoff note that makes restarting free

Before closing, write three lines to the status file:

```
done:   <files + what changed>
open:   <what is unfinished, and why>
next:   <one action, or the blocker>
```

Then start a new session with: the authority file, the brief, and that note. Nothing else.

The note is what makes a restart cheaper than continuing: it is 40 words replacing 40,000 tokens of history.

## What not to carry over

- **Failed attempts.** The next session should not know which approaches you abandoned, unless the brief says so.
- **Speculation.** "Maybe the issue is caching" becomes a fact in a new context.
- **Chat tone.** Rules and paths, not vibes.

## What to carry over

- The exact paths touched.
- The check command and its last result.
- The one decision that changed the plan, with a date.

## The counter-intuitive part

A fresh session with a good note is often **faster** than continuing, because it starts from the current state instead of replaying the history. The only cost is writing 40 words, and you were going to write them anyway if you wanted to know what happened.

## A habit that makes it automatic

End every session with the three lines, even when you intend to continue. Then the decision to kill or continue costs nothing — the note already exists.

That is the whole system: the note is cheap, the history is expensive.

## Where the format lives

The pack ships the status format and the handoff checklist, plus the rule in `CLAUDE.md` that makes every session write it. See the [pricing page](https://xynex.sekai.center/pricing) — $19.99/month or $79/year.

## FAQ

### Does restarting lose the agent's learning?
There is no learning between sessions beyond what you write down. The note is the learning.

### How long should a session be?
Until one of the four signals appears. For focused work that is usually under an hour.

### What does the pack cost?
$19.99 per month, or $79 per year. Details on the [pricing page](https://xynex.sekai.center/pricing).

```json-ld
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {"@type": "Question", "name": "Does restarting lose the agent's learning?", "acceptedAnswer": {"@type": "Answer", "text": "There is no learning between sessions beyond what you write down. The note is the learning."}},
    {"@type": "Question", "name": "How long should a session be?", "acceptedAnswer": {"@type": "Answer", "text": "Until one of the four signals appears. For focused work that is usually under an hour."}},
    {"@type": "Question", "name": "What does the pack cost?", "acceptedAnswer": {"@type": "Answer", "text": "19.99 USD per month, or 79 USD per year. Details: https://xynex.sekai.center/pricing"}}
  ]
}
```
