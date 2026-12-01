# /signals backfill

The `backfill` action of `/signals`: signals from investors' announced deals.

Yellowtail promises investors who are leaning into a founder's space **right now**, and a recent
announced deal is the plainest evidence of that. Most firms in the catalog have none on file. This
skill reads what each firm has announced in the last 90 days and turns each deal into a signal,
one reviewed card at a time.

Read `${CLAUDE_PLUGIN_ROOT}/references/house-rules.md` first, then `what-is-a-signal.md`
and `research-an-investor.md` (this folder). The filing rules are `intake.md`'s; this action only
feeds them a different input.

## Desk only

`whoami` first. If `isPlatformAdmin` is false or `key.canWrite` is false, stop: say this is a
Yellowtail desk skill that files to the shared catalog, that `file_signal` is refused for other
accounts, and that nothing was read or written. Note today's date: the 90-day window ends today.

## Tools

| Tool | For | Required |
| --- | --- | --- |
| `whoami` | Platform admin with a write key | yes |
| `get_company`, `search_companies` | Each firm: name, website, existing tags | yes |
| `search_signals` | `{ companyId, from, to, status: "all" }`: what is already filed for the firm, to skip duplicates | yes |
| `list_tags`, `create_tag` | Industry and stage tags by real id; a missing tag proposed and created on approval | yes |
| `search_companies` (kind `account`) | Whether the startup that raised is in Yellowtail (context only) | optional |
| `file_signal` | `dryRun: true` for every card, then filing the approved ones | yes |
| `file_funding_round` | The deal's round, linked to its signal with `signalId`: dry run with the card, filed after the signal | yes |
| `list_funding_rounds` | `{ investorId }`: the firm's rounds on file, to link rather than repeat | yes |
| Web search / fetch | The firm's news and portfolio pages, press releases, tech.eu, Sifted, Crunchbase news | yes |
| Apify (connector) | The firm's and its partners' LinkedIn and X posts announcing deals, and its portfolio page when it needs a browser; one run per batch of firms (`${CLAUDE_PLUGIN_ROOT}/references/research-connectors.md` §3) | optional |

## Steps

### 1. The batch

- **Firm ids or names** from the desk: resolve each with `get_company` / `search_companies`;
  ambiguous → ask. Investors only (kind `investor`).
- **`--next`**: the priority set in `reports/1.7-signal-backfill-set.md` (in the repo; or pasted),
  in its suggested order, skipping firms that already have a signal dated in the last 90 days.
- **At most 10 firms per batch.** More → take the first ten and say which are left for the next run.

### 2. Research each firm

For each firm, the deals it **announced** between today − 90 days and today, from public sources in
this order: the firm's own news or blog page, its portfolio page (new entries with a date), the
startup's or firm's press release, then tech.eu, Sifted and Crunchbase news. For each deal record:

- the startup, the round (pre-seed, seed, Series A…), whether the firm **led** or **participated**;
- the round's size as the source states it (amount and currency, never converted), and **every
  other investor** it names, with who led: the round is filed too (step 4);
- the **announcement date** as published (the page's date, not when you read it);
- the URL of the page that says it, and the channel it appeared in.

A deal with no dated public source is not proposed: list it under **Not proposed** with why. Never
use today's date, a month without a day, or the round's closing date guessed from elsewhere. A
date older than 90 days is outside the window and left out.

### 3. Skip what is filed

`search_signals` for the firm over the window (`{ companyId, from: <today − 90 days>, status:
"all" }`) and, for each deal, `q` with the startup's name. A signal about the same deal (same
startup and round, whatever its wording) → **skip**, and the report lists it as "already filed".
If its round is not on file either (`list_funding_rounds { investorId }`), it still gets a
**round-only card** (step 4's round, linked to the signal on file).

### 4. The cards

One card per deal, built for `file_signal` with `company: { id }` (the firm on file):

- `signal.type`: **the channel** it was announced in: `news` (press, tech.eu, Sifted, Crunchbase
  news), `blog` (the firm's own site), `linkedin` (a post). There is **no `deal` type**.
- `signal.occurredAt`: the announcement date, `YYYY-MM-DD`.
- `signal.summary`: `Led Heatloop's €4m seed round` or `Invested in Heatloop's €4m seed round`, then
  one sentence on the startup. Amounts only as the source states them.
- `signal.sourceUrl`: the page.
- `signal.tags`: at least one, all `positive`: the startup's **industry** and the round's **stage**,
  real ids from `list_tags`. A missing industry tag is proposed under **New tags (created on
  approve)** with its group as `parentId` (house rules §12).
- `sourceNote`: the verbatim sentence from the source and its URL.

And the **round** it reports, built as `${CLAUDE_PLUGIN_ROOT}/skills/portfolio/SKILL.md` § Steps
4–5 say: the startup (with its existing industry tag and parent, and its country), the round's type,
announcement date, size as stated, `sourceUrl`, and its investors (this firm by `companyId`, with
`isLead`, and each co-investor named).

Dry-run every card (`file_signal` with `dryRun: true`, and `file_funding_round` with `dryRun: true`
for its round). Show only cards whose signal passes; a refusal goes in the report with the reason.
The round's dry run goes on the card: the startup matched or created, and any co-investor in `gaps`
(not in Yellowtail, so left out of the round and listed in the report; never created here).

### 5. The batch report

```
Backfill batch 3 of ~10 · 10 firms · window 12 Jul – 10 Oct 2026
Firms: Quarry Lane (3 deals), Kiln Climate (2), Halcyon (0) …

### 1. Quarry Lane — Led Heatloop's €4m seed round · news · 2026-09-18
  Source: sifted.eu/articles/… (Sifted) · "Quarry Lane led the €4m round…"
  Tags: Energy (industry), Seed (stage) · dry run: ok
  Round: Heatloop (new startup, Energy › Heat pumps, United Kingdom) · seed · €4m · Quarry Lane (lead),
         Fjordline Capital — not in Yellowtail · dry run: ok
### 2. …

New tags (created on approve): industry · "Heat pumps" (parent: Energy) — card 1
Already filed (skipped): Kiln Climate — Juniper Series A (signal 2026-08-02; its round is card 4)
Not proposed: Halcyon — portfolio page lists Brightwork, no date found
```

Approval replies as house rules §2. **Nothing is filed before approval.**

## On approval

Per approved card: `create_tag` for any approved new tag first (on `created: false`, use the
existing tag and say so), then `file_signal` with `dryRun: false`, then the card's round with
`file_funding_round`, `dryRun: false` and `signalId` the signal just filed. An approved round-only
card files its round the same way, with `signalId` the signal on file. Then the report: one line per card with the signal and firm links
(`/investors/{companyId}`) and its round, what was skipped, what failed and why, the co-investors
not in Yellowtail, and which firms of the set are left.

## What comes next

- `/signals backfill --next` for the next ten firms.
- `/signals intake` for anything found that isn't a deal (a thesis post, a partner move).

