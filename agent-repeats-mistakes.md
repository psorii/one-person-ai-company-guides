
# Why Your AI Agent Repeats the Same Mistake

You corrected it on Tuesday. On Thursday it did the same thing. Nothing is broken: the correction lived in a chat that ended.

Memory in agent work is not a feature you enable. It is a file you write.

## The five fields of a correction

```
date:      2026-11-12
trigger:   price changed on /pricing without checking checkout.json
rule:      never change a price without updating checkout.json and re-running build
scope:     any session touching pricing
owner:     builder + writer
```

Five lines. The next session reads it once and stops repeating the mistake.

## Where it goes

`memory/decisions.md`, referenced from `CLAUDE.md`:

```
Before starting: read memory/decisions.md. Rules there override habits.
```

One line in the root file is what makes the memory real. Without it, the file is a diary nobody reads.

## What makes a rule stick

- **Trigger first.** A rule tied to a moment ("when changing a price…") fires. A rule tied to a mood ("be careful") does not.
- **Scope narrow.** "Any session touching pricing" is enforceable; "everyone, always" is ignored.
- **Owner named.** A rule with no owner gets deleted in the next cleanup.
- **Date kept.** Old rules can be retired on evidence, not vibes.

## The weekly five minutes

- Which rules fired this week? Keep.
- Which never fired and are older than a month? Retire or narrow.
- Which were violated? The rule is too vague — rewrite it with a trigger.

That is the entire maintenance loop. It takes less time than re-explaining the same correction.

## What this is not

Not fine-tuning, not a vector store, not "context engineering". A markdown file with five fields per rule, read at the start of every session.

## Why teams skip it and pay for it

Skipping feels faster for a week. Then the same three mistakes come back in different sessions, each time costing a review cycle. The file costs five minutes per correction and removes the repeat.

## Where this ships

The pack includes `memory/` with the decisions format, plus the line in `CLAUDE.md` that makes sessions read it. If you want to know whether your current file would enforce a rule at all, [score it free](https://xynex.sekai.center/check).

## FAQ

### How many rules before the file gets too big?
Around thirty. Past that, group them by area (pricing, publishing, deploys) and keep each under a screen.

### Should every correction become a rule?
No. One-off fixes stay in the brief. A rule is for something that will recur.

### What does the pack cost?
$19.99 per month at the founding price, or $79 per year. Details on the [pricing page](https://xynex.sekai.center/pricing).

```json-ld
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {"@type": "Question", "name": "How many rules before the file gets too big?", "acceptedAnswer": {"@type": "Answer", "text": "Around thirty. Past that, group them by area (pricing, publishing, deploys) and keep each under a screen."}},
    {"@type": "Question", "name": "Should every correction become a rule?", "acceptedAnswer": {"@type": "Answer", "text": "No. One-off fixes stay in the brief. A rule is for something that will recur."}},
    {"@type": "Question", "name": "What does the pack cost?", "acceptedAnswer": {"@type": "Answer", "text": "9.99 USD per month at the founding price, or 79 USD per year. Details: https://xynex.sekai.center/pricing"}}
  ]
}
```
