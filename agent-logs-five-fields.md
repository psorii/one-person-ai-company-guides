
# Agent Logs: The Five Fields That Make an Incident Explainable

Something went out, and you do not know which session did it, with what instruction, at what time. That is not a logging problem — it is five missing fields.

## The five fields

1. **Who** — session or role name, not "the agent".
2. **What** — the action, in a fixed vocabulary: post, email, price, refund, deploy, delete.
3. **Target** — the page, address, SKU or environment.
4. **Exact content** — the text, amount or diff, or a hash plus a stored copy.
5. **Decision** — who approved, when, or "automatic per rule X".

Five fields, one line each:

```
2026-11-11T09:12Z | builder | price | /pricing#annual | 79.00 USD | approved:owner 09:10Z
2026-11-11T09:30Z | writer  | post  | X @handle        | sha256:9f2c… | approved:owner 09:28Z
```

## Why each one matters

- Without **who**, you cannot fix the brief that caused it.
- Without **what** in a fixed vocabulary, you cannot count how often it happens.
- Without **target**, you cannot roll back the right thing.
- Without **content**, you cannot prove what customers saw.
- Without **decision**, you cannot tell a bug from an approved action.

## Where the log lives

A single append-only file in the repo (`ops/log.md` or `logs/actions.csv`), not in a chat history. Chat histories are per-session and disappear; the file survives.

Add one line to `CLAUDE.md`:

```
After any gated action, append one line to logs/actions.csv:
timestamp | role | action | target | content-or-hash | decision
```

## The weekly read (5 minutes)

- Count by action. A jump in "email" is a brief that got too permissive.
- Count by role. One role producing most gated actions is doing too much.
- Look for "automatic" decisions. Anything automatic that touches money should be reviewed once a month.

## What this is not

Not observability tooling, not tracing, not a dashboard. A text file that survives the session and answers "what happened" without asking a model to remember.

## When it pays for itself

The first time a customer says "you told me X" and you can produce the exact text with a timestamp. Or the first time a price is wrong on the site and you can see which session changed it and whether it was approved.

Both are five-minute answers instead of two-day reconstructions.

## Put it in the file it reads

The pack ships `ops/` with the gate checklist and the log format. If you want to know whether your current setup would survive an incident, [score your CLAUDE.md](https://xynex.sekai.center/check) — the status and gate checks are two of the twelve.

## FAQ

### Do I need to log every action?
Only gated ones: post, email, price, refund, deploy, delete. Everything else is noise.

### Can I hash the content instead of storing it?
Yes, if you still store the artifact somewhere. The hash proves it did not change.

### What does the pack cost?
$19.99 per month at the founding price, or $79 per year. Details on the [pricing page](https://xynex.sekai.center/pricing).

```json-ld
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {"@type": "Question", "name": "Do I need to log every action?", "acceptedAnswer": {"@type": "Answer", "text": "Only gated ones: post, email, price, refund, deploy, delete. Everything else is noise."}},
    {"@type": "Question", "name": "Can I hash the content instead of storing it?", "acceptedAnswer": {"@type": "Answer", "text": "Yes, if you still store the artifact somewhere. The hash proves it did not change."}},
    {"@type": "Question", "name": "What does the pack cost?", "acceptedAnswer": {"@type": "Answer", "text": "9.99 USD per month at the founding price, or 79 USD per year. Details: https://xynex.sekai.center/pricing"}}
  ]
}
```
