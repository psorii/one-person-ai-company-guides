
# File Naming That Lets an Agent Find Things Later

An agent opening a folder has one advantage over you: it reads fast. One disadvantage: it has no memory of where you put things. Names are the entire navigation system.

A convention with five parts fixes it.

## The five parts

```
<area>_<kind>_<subject>_<date>.<ext>
```

Examples:

```
pricing_page_en_2026-12-04.html
audit_report_client-a_2026-12-02.pdf
brief_builder_checkout_2026-12-01.md
status_writer_articles_2026-12-11.md
```

Five slots, any of which can be dropped when obvious — but never two naming schemes in one folder.

## Why each part earns its place

- **area** — which part of the business (pricing, audit, brief). Sorting groups work.
- **kind** — what it is (report, brief, status, export). An agent can filter by kind instead of guessing.
- **subject** — the specific thing, short. Hyphens inside, underscores between parts.
- **date** — ISO, at the end, so lexical sort is chronological.

## The two rules people break

1. **No spaces, no mixed case.** Spaces break shell commands; mixed case breaks on case-sensitive systems.
2. **No version suffixes invented ad hoc.** Use `_v2` only when both versions must coexist; otherwise let git hold history.

## Status files are the test

If you can answer "what did the writer do last Tuesday" by listing a folder, the convention works:

```
status_writer_articles_2026-12-11.md
status_writer_articles_2026-12-10.md
```

If answering requires opening five files, the names are doing no work.

## Naming inside the file

First line of every file states what it is and when it was true:

```
# Pricing page — current as of 2026-12-04
```

Agents read the first line when scanning; a stale file that announces its date is safer than one that looks current.

## When to break the convention

- Public URLs: keep them human and stable; map to files internally.
- Generated artifacts: let the tool name them; never hand-edit.
- Anything a customer sees: their naming, not yours.

## A ten-minute cleanup

1. List the folder. Group by `area`.
2. Rename the ten files you touch most.
3. Add the first-line header to anything without one.
4. Delete files with no date that you cannot date.

Do this once and every future session starts faster.

## Where the convention lives

The pack includes the folder layout, brief and status templates that already follow this convention, and the `ops/` checklist that keeps generated artifacts out of the hand-named area. See the [pricing page](https://xynex.sekai.center/pricing) — $19.99/month or $79/year.

## FAQ

### Do dates need to be in every filename?
Only where multiple versions will exist. Briefs and status notes are the usual cases.

### What about non-English filenames?
Use them if you work in that language daily; otherwise ASCII keeps shell commands simple.

### What does the pack cost?
$19.99 per month, or $79 per year. Details on the [pricing page](https://xynex.sekai.center/pricing).

```json-ld
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {"@type": "Question", "name": "Do dates need to be in every filename?", "acceptedAnswer": {"@type": "Answer", "text": "Only where multiple versions will exist. Briefs and status notes are the usual cases."}},
    {"@type": "Question", "name": "What about non-English filenames?", "acceptedAnswer": {"@type": "Answer", "text": "Use them if you work in that language daily; otherwise ASCII keeps shell commands simple."}},
    {"@type": "Question", "name": "What does the pack cost?", "acceptedAnswer": {"@type": "Answer", "text": "19.99 USD per month, or 79 USD per year. Details: https://xynex.sekai.center/pricing"}}
  ]
}
```
