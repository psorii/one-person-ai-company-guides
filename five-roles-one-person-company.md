
# The Five Roles a One-Person AI Company Actually Needs

Not "ten agents". Five, each with a job description, an owned path and a gate. More roles than that and you spend the day coordinating instead of shipping.

## 1. Lead — decides what happens today
**Owns:** the ranked board and the order of work.
**Produces:** one decision per day: what ships, what waits.
**Never touches:** code, prices, customer email.
**Fails when:** the board has twenty priorities and nothing ships. Metric: tasks closed per day.

## 2. Researcher — finds the evidence
**Owns:** sources, screenshots, competitor facts, demand signals.
**Produces:** a short brief with links and dates, not opinions.
**Never touches:** the product.
**Fails when:** it returns a summary with no links. Metric: claims per brief that can be clicked.

## 3. Builder — writes the artifact
**Owns:** one folder, one job at a time.
**Produces:** files, scripts, pages — something you can open.
**Never touches:** deploys, keys, prices, other roles' folders.
**Fails when:** it reports progress instead of files. Metric: files changed per session.

## 4. Checker — tries to break the work
**Owns:** tests, screenshots, re-reading the brief against the output.
**Produces:** a pass/fail list with the exact line that failed.
**Never touches:** fixing the work itself (that is the builder's job, and mixing them hides errors).
**Fails when:** it says "looks good". Metric: defects found per review.

## 5. Writer — turns work into language
**Owns:** posts, pages, emails — in each target language, natively.
**Produces:** drafts that pass the gates before publishing.
**Never touches:** publishing without approval.
**Fails when:** it translates line by line. Metric: edits required per draft.

## The rule that makes five work

**One role, one owned path, one definition of done.** A role that can write anywhere is a role that will overwrite everything.

## What to add only when it hurts

- A sixth role when one of the five is the daily bottleneck for two weeks.
- A second builder when the checker is idle, not before.
- A "finance" role never: money decisions stay with you.

## The first week

1. Write five briefs, one page each.
2. Give each an owned folder.
3. Run the lead + builder + checker only; add researcher and writer in week two.
4. Read status notes, not chat.

The pack ships these five as `agents.json` plus seven gates and a board score. If your current file would not survive a violation test, [score it free](https://xynex.sekai.center/check) first.

## FAQ

### Can one session do two roles?
It can, but then you cannot tell which role dropped the work. Split when output quality matters.

### Do I need five separate tools?
No. Five sessions of the same tool, each with its own brief, is enough.

### What does the pack cost?
$19.99 per month at the founding price, or $79 per year. It moves to $19.99 on 2026-12-01. Details on the [pricing page](https://xynex.sekai.center/pricing).

```json-ld
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {"@type": "Question", "name": "Can one session do two roles?", "acceptedAnswer": {"@type": "Answer", "text": "It can, but then you cannot tell which role dropped the work. Split when output quality matters."}},
    {"@type": "Question", "name": "Do I need five separate tools?", "acceptedAnswer": {"@type": "Answer", "text": "No. Five sessions of the same tool, each with its own brief, is enough."}},
    {"@type": "Question", "name": "What does the pack cost?", "acceptedAnswer": {"@type": "Answer", "text": "9.99 USD per month at the founding price, or 79 USD per year. It moves to 19.99 USD on 2026-12-01. Details: https://xynex.sekai.center/pricing"}}
  ]
}
```
