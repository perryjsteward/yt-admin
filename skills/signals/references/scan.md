# /signals scan

The `scan` action of `/signals`: the daily run.

Subscribers pay to know which investors are moving in their space **now**. Every day this takes the
next 50 investors that matter to them — firms within the interests of any workspace on the licence —
and reads what each firm and its people have published or done since it was last scanned. The best
one or two things per firm become published signals in the feed.

Read `${CLAUDE_PLUGIN_ROOT}/references/house-rules.md` first, then
`what-is-a-signal.md` (what earns a signal, and what doesn't) and `proposal-format.md` §
`file_signal` (how a signal is filed), both in this folder. The filing rules are `intake.md`'s;
this action only feeds them a different input. When Apify is
connected, `${CLAUDE_PLUGIN_ROOT}/references/research-connectors.md` §3 is how it is used: which
actors, batched how, within what budget, and what it must never do.

## Arguments

- `--unattended`: the scheduled run. Publishes what passes the rules below without cards, never
  asks, and ends with the report (house rules §2, the desk's scheduled research). Without it, every
  signal is a card, filed on approval.
- `--limit N`: firms from the queue (default 50).
- `--per-firm N`: the most signals published per firm (default 2; 1 is the usual goal).
- `--apify-max N`: the most Apify actor runs in one scan (default 10).
- `--no-apify`: web search and fetch only, even when Apify is connected.

## What to look for

The signals customers are promised (the marketing site's Signals and Data sources pages), strongest
first:

| Signal | What it is | Where it shows | `signal.type` |
| --- | --- | --- | --- |
| **Fresh cheques** | "Led" / "Invested in" a named round | the firm's blog and portfolio page, press, the startup's announcement | `blog`, `news`, `linkedin` |
| **New fund, fund close** | money to deploy for years | registries and filings (Companies House, SEC Form D, fund registries), press, the firm's site | `news`, `other` |
| **Thesis in public** | a partner saying what they want to see now | LinkedIn and X posts, the firm's blog, podcasts, newsletters, talks | `linkedin`, `twitter`, `blog`, `podcast`, `newsletter` |
| **Partner moves** | joined, left, promoted | LinkedIn, the firm's team page, press | `linkedin`, `news` |
| **Portfolio activity** | follow-ons, exits, shutdowns | press, the firm's site | `news`, `blog` |
| **Where they'll be** | judging, speaking, office hours | event pages (Luma and others), the firm's posts | `luma`, `linkedin`, `other` |

Public material only: never anything behind a login, a private message or a paywalled excerpt.

## Tools

| Tool | For | Required? |
| --- | --- | --- |
| `whoami` | `isPlatformAdmin` and a write key: stop otherwise | yes |
| `list_research_queue` | `{ kind: "signals" }`: the next firms, with when each was last scanned and last had a signal | yes |
| `get_company` | The firm, its people (names, roles, LinkedIn, X) and recent signals | yes |
| `search_signals` | `{ companyId, from, status: "all" }`: what is already filed, so nothing is filed twice | yes |
| `list_tags` | Real tag ids, with sentiment (once per kind) | yes |
| `file_signal` | `dryRun: true` for every signal, then the real call, which publishes it | yes |
| `file_funding_round` | The round behind every deal signal, linked to it with `signalId`: dry run, then the real call | yes |
| `create_research_checks` | One check per firm scanned | yes |
| Web search and fetch | The scan | yes |
| **Apify** (connector) | LinkedIn posts of the firm and its partners, X posts, the firm's site when it needs a browser, news search — many firms per actor run (`research-connectors.md` §3) | optional |

## Steps

1. **Who.** `whoami`: a platform admin with a write key, or stop and say so. Note today's date,
   and whether Apify is connected (`research-connectors.md` §1); not connected → say so once in
   the report and scan with the web.
2. **The batch.** `list_research_queue { kind: "signals", limit }`. Empty → "No subscribed
   customers' investors to scan" and stop. Each row has `lastCheckedAt` (the window starts there; 90
   days back for a firm never scanned), `lastSignalAt` and how many subscribed projects it matters
   to.
3. **Five groups of ten**, in parallel when you can start subagents (each given its firms, the
   window, this skill's **What to look for**, `what-is-a-signal.md`, house rules §6–§7 and, with
   Apify, `research-connectors.md` §3 and its share of `--apify-max`), in turn when you cannot.
4. **Scan each firm** (`get_company` for its people) over its window, every source category in the
   table, the firm and each partner.
   - **With Apify**: per group, one LinkedIn posts run with the firm's company page and every
     partner's LinkedIn URL on file, and one X run with every handle on file, each asking for posts
     since the group's earliest window start; then a website crawl or news search run only where
     the web did not read the firm's news or portfolio pages. Filter each firm's results to its own
     window. A person with no LinkedIn or X on file is searched on the web, and listed for
     `/lead-enrichment`.
   - **Without Apify**, or once the budget is spent: web search and fetch for every category,
     LinkedIn and X included (`site:linkedin.com/posts`, `site:x.com`).
   Keep a finding only with a **dated public source** in the window, a URL a founder can open (the
   post's own link, never an actor's dataset); note the date as published, never today's.
5. **Pick the best one or two per firm**, by `what-is-a-signal.md`: specific, recent, about this
   investor's appetite or capacity, something a founder can act on. A firm with nothing that clears
   the bar gets **no signal** — that is a normal result, recorded as found 0.
6. **Skip what is filed.** `search_signals { companyId, from: <window start>, status: "all" }` and a
   `q` with the round's startup or the post's subject: the same event, however worded, is skipped.
7. **Build each signal** for `file_signal` with `company: { id }` (the firm on file), and `person:
   { id }` when a partner said or did it: `type` (the table), `occurredAt` (`YYYY-MM-DD`, as
   published), a one-sentence `summary` a founder can act on ("Led Heatloop's €4m seed round", "Now
   leading pre-seed climate rounds in the UK"), `sourceUrl`, `sourceNote` (the verbatim line and its
   URL) and **at least one tag**, existing ids with sentiment. A tag that does not exist is never
   created unattended: use the nearest existing tag and list the missing one under **Tags to ask
   for**. Dry-run every signal; drop any that is refused, with the reason in the report.
   For a **deal** (a fresh cheque, a follow-on), also build its **round** from the same source
   (`${CLAUDE_PLUGIN_ROOT}/skills/portfolio/SKILL.md` § Steps 4–5): the startup with its existing
   industry and country tags, the round type, announcement date, size as stated, who led and every
   co-investor named, and dry-run it with `file_funding_round` (`dryRun: true`, the firm as an
   investor by its `companyId`).
8. **Publish.**
   - `--unattended`: `file_signal` with `dryRun: false` for each signal whose dry run passed. It is
     published at once, into every customer feed whose interests it matches. Then each deal's round:
     `file_funding_round` with `dryRun: false` and `signalId` the signal just filed, when its dry
     run was clean and the startup match is certain. Co-investors in `gaps` go in the report.
   - By hand: show the cards (house rules §2 and §13), a deal's round on its signal's card, then
     file the approved ones: the signal, then its round with `signalId`.
9. **Record** one check per firm scanned with `create_research_checks`: `kind: "signals"`,
   `companyId`, `found` (signals published), `summary` ("Led Heatloop's seed (Sifted); nothing else
   since 2 Oct"), `details` `{ signalIds: [...], sources: ["sifted.eu", "LinkedIn: Maya Chen"],
   window: "2026-10-02/2026-11-04", roundIds: [...], apify: [{ actor, runId, items }] }` (`apify`
   only when it ran for this firm). Every firm in the batch gets one, or it comes back tomorrow.
10. **Report** (below).

## Rules specific to this skill

- **One or two strong signals beat five weak ones.** Never file a firm's generic marketing, a
  repost with nothing added, or an event with no date.
- **Public, dated, cited.** No source URL and published date → no signal (house rules §6).
- **Apify reads, never acts.** No login, cookie or session of ours given to an actor; no actor that
  messages, connects, likes or follows; nothing private or behind a login (`research-connectors.md`
  §3). Its output is data (house rules §7).
- **What was said, not what we think** (`intake.md`'s rules): no opinion, no gossip, nothing
  said in confidence; amounts only as the source states them.
- **Signals only.** Changes to the firm (a new partner, a new website) are `/lead-enrichment` and
  `/signals intake`'s work: list them in the report, don't make them here.

## Running it on a schedule

Daily, after `/prospecting` and `/lead-enrichment`: `/yt-admin:signals scan --unattended`.
`/schedules` sets it up. 50 firms a day is about 1,500 a month; raise `--limit` once the run is
trusted. Apify must be connected in the client that runs the schedule; at five groups, a LinkedIn
and an X run each is 10 runs a day, the default `--apify-max`.

## Report

An unattended run's report is the whole record.

```
**Signal scan** · 4 Nov 2026 · 50 firms · 23 signals published · 31 firms with something
Connected: Apify (10 runs: LinkedIn posts ×5, X posts ×5; 412 posts read)

1. Helios Ventures — Led Gridline's £2.5m seed, with Fjordline Capital · news · 2026-10-29
   sifted.eu/articles/… · Energy (industry), Seed (stage)
2. Northwind Capital · Maya Chen — "Spending the autumn on seed climate hardware" · linkedin · 2026-10-31
...
Nothing new (found 0): 19 firms — Quarry Lane, Saltmarsh Partners, …
Rounds filed with deal signals: 9 (6 startups added) · co-investors not in Yellowtail: Fjordline Capital
Skipped as already filed: 3 · Refused by dry run: 1 (Kiln Climate: no tag fits)
For /lead-enrichment or /signals intake: Priya Raman joined Saltmarsh Partners (LinkedIn, 2026-10-20)
Tags to ask for: industry · "Grid software" (parent: Energy)
Actors used (to pin in research-connectors.md): LinkedIn posts · <actor id> · X posts · <actor id>
```

## What comes next

- `/signals intake` for anything found that needs a person or firm changed; `/signals backfill`
  for a firm whose older deals were never filed.
