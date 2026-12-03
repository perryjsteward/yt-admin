# Changelog

## 0.10.0 (2 Dec 2026)

- **Investor matching reads more of what research files** (the app's
  `docs/plans/2026-12-02-investor-matching.md`). Research now fills `lead_frequency` (Always, Often,
  Sometimes, Never) instead of the retired `leads_rounds`, and exact `min_check_usd` /
  `max_check_usd` alongside the cheque buckets when a firm states figures: matching leaves out firms
  whose cheques cannot fit a founder's round, so these are never guessed.
- `business_model` is tagged **only for a restriction the firm states** (software only, B2B only):
  a tagged firm is matched only with founders of those models. Two new Product tags, Software with
  off-the-shelf hardware and Project sales.
- Geography may use Europe's sub-regions (Nordics, DACH, …) and Global when that is what a source
  says; matching reads a sub-region as its countries. Sector-agnostic firms are not also tagged with
  every industry.

## 0.9.0 (1 Dec 2026)

- Rounds carry their announced `name`, `closedOn`, `investorCount`, a short markdown `description` and every source in `sourceUrls` (the startup's Funding card shows them).

- **Portfolios and co-investors** (the app's `docs/plans/2026-12-01-portfolio-and-co-investors.md`).
  Yellowtail now records funding rounds: a startup (a global company of kind `startup`) raises
  rounds, each with its investors, lead or not. Every investor's page gains a Portfolio and a
  Co-investors tab, and the desk's research files the rounds behind them.
- **New `/portfolio`** (`/yt-admin:portfolio`): the daily backfill. Takes the next 10 firms from
  `list_research_queue { kind: "portfolio" }` (subscribed customers' interests first, fewest rounds
  first), finds the rounds each was in over the last 24 months (`--months`), from the firm's own
  pages, announcements, filings and press (`source: research`, preferred), a Crunchbase CSV export
  (`--csv`, cards in batches of 25) or the Crunchbase API on the desk's `CRUNCHBASE_API_KEY` when the
  client can call it. Crunchbase data needs the paid data licence and is not shown to customers
  until Perry confirms it. Files each round with `file_funding_round` (dry run first), new startups
  tagged with existing industry (most specific plus parent) and country tags only, links any deal
  signal on file (`signalId`), reports co-investors Yellowtail lacks as gaps (filed by hand through
  `file_investor`'s card), and records a `portfolio` research check per firm. `--unattended` on the
  schedule; `--firm` for one firm.
- `/prospecting`: a new firm is filed with its last two years of rounds, after the firm.
- `/signals scan` and `backfill`: every deal signal also files its round, linked with `signalId`;
  backfill offers a round-only card for a deal whose signal is on file but whose round is not.
- `/fulfil-orders`: fit and the why-note read what each firm actually backed (`list_portfolio`;
  comparables' investors from `list_funding_rounds`, co-investors of the best fits from
  `list_co_investors`); rounds found while researching go on the review sheet's new **Rounds** tab
  and are filed at upload with the approved firms.
- `/schedules`: the portfolio run, daily at 09:00 after the signal scan. `/help` routes portfolio,
  co-investor and funding-round questions to `/portfolio`.
- House rules are unchanged here (they are shared byte-for-byte with `yt` and `yt-raise`): §2's
  fourth exception should name `/yt-admin:portfolio` and funding rounds in the next shared sync.

## 0.8.1 (29 Nov 2026)

- **`/fulfil-orders` spends the enrichment tool on main contacts only** (Jack, 29 Nov 2026).
  One lookup per firm (Hunter's Email-Finder), one more when it fails, credits checked at the
  start of each run; second and third people keep the contact pass's addresses. No
  Email-Verifier on pattern-built addresses (Hunter's rule). About 200–230 lookups an order
  instead of 400–600.

## 0.8.0 (29 Nov 2026)

- **`/fulfil-orders` uses a lead enrichment tool** (Perry, 29 Nov 2026: "this is paid for, so we
  should use a tool"). Before researching an order it checks for a connected enrichment connector
  (Hunter, Apollo, Lemlist, Clay or another). With one, every person in the order has their email
  found or verified by it after the contact pass, primaries first: a deliverable verdict files
  `verified`, `invalid` is removed. With none, a run by hand stops and asks whether to continue
  without one or stop to connect one; a scheduled run waits with the question in the desk note,
  unless the order is due within 24 hours. `--no-enrichment` continues without asking. The choice
  and the tool used are recorded in the desk note and the sheet's Summary.

## 0.7.0 (29 Nov 2026)

- **The contact pass is a gate** (Perry, 29 Nov 2026). New shared reference
  `references/contact-research.md`: our by-hand version of what Hunter does, since we have no Hunter
  yet. Collect the firm's published addresses once (its own pages, imprint, press, `"@domain"`),
  learn its email pattern with a confidence (high, medium, none), build each person's address from
  it, and fill every public channel, all filed `unverified` with a source until a verifier is added.
  House rules §5 now makes it a gate: no new firm or person is filed (by card, unattended, from an
  order sheet or auto-filed) until every field is a value with its source or `not found — searched:
  …`, in this order: a firm's name, website, X (`attributes.twitter_url`), LinkedIn page, office
  phone (`attributes.phone`) and general email (`attributes.general_email`); a person's name, work
  email, work phone, LinkedIn and X. A firm's office line is never a person's phone.
- `/fulfil-orders`: every firm and person in an order goes through the contact pass, and a firm
  whose primary contact has no work email (after the firm's other people and Lemlist) is rejected as
  `no reachable contact`; the upload's final pass removes any that slip through. Verifiers rebuild
  pattern addresses from the dossier's evidence; the sheet gains an Email pattern column and a
  contact-coverage line on Summary. Yellowtail's Hunter tools are skipped (the desk has no key).
- `/prospecting`, `/signals intake`: the contact gate before any dry run; firms file their X, phone
  and general email.
- `/lead-enrichment`: fills a firm's X, office phone and general email whenever it works on the
  firm, and uses the pattern method for people's emails. (The app's queue still picks firms only for
  a missing website or LinkedIn.)

## 0.6.0 (15 Nov 2026)

- **Orders go through a review spreadsheet before Yellowtail** (Perry, 15 Nov 2026: "so a human can
  check before uploading"). The research runs (steps 1–10) write nothing to the catalog or the List:
  each batch that passes verification goes into the order's review sheet,
  `order-<number>/review-<number>.xlsx`, and a Google Sheet copy when Google Drive is connected, with
  Summary, Firms, People, Signals and Rejected tabs. A person marks each row approve, drop or hold and
  edits what is wrong (notes, primary contacts, details). `--upload` (steps U1–U7), or a scheduled run
  once Summary says `Ready to upload: yes`, files only the approved rows as the reviewer left them,
  makes and fills the List with each firm's note, and delivers. New reference
  `skills/fulfil-orders/references/review-sheet.md`.
- Firms an order files are noted `Reviewed by … for order #N`, not auto-filed, so `/catalog-hygiene`
  no longer lists them as unreviewed.
- House rules §2 (synced to `yt` 0.12.3 and `yt-raise` 0.15.3): the fifth exception is now the
  reviewed sheet, not an unattended run.

## 0.5.1 (15 Nov 2026)

- **An order costs about $10 of model spend** (Perry, 15 Nov 2026), in the new
  `skills/fulfil-orders/references/budget.md`: Haiku 5.5 subagents read the web (research, five
  firms each; the verifier, ten dossiers each), Sonnet 5.5 runs the order and spot-checks one passed
  firm in twenty; never Opus. Caps per order: 200 web searches (60 for the pool, one per new firm,
  none for catalog firms or the verifier), 260 firms researched, 10 spot-checks, counted across runs
  in the research check's `details.spend`; a run at a cap with the List short does not deliver.
  The catalog comes first, and complete catalog firms (website, LinkedIn, two verified emails, a
  signal in six months) take a light path with no search. People come from `domain_search`,
  `find_email`, `verify_email` and `enrich_person` before pages. The pool is 1.3× the target.
- Run the hourly order task on Sonnet 5.5 (`/schedules`).

## 0.5.0 (15 Nov 2026)

- **`/fulfil-orders` works to a research standard** (Perry, 15 Nov 2026: "these firms and people have
  to be worth the money"). New references `skills/fulfil-orders/references/research-standard.md`
  and `verification.md`. Each order now: an investor profile written from the brief and targeting,
  with comparable startups and who backed them; a pool of twice the target from the catalog and
  up-to-date web research (comparables' investors, recent deals, fund closes, thesis pages); a
  scorecard with four gates (live in 12 months, on thesis, stage, geography) and red flags; a
  dossier per firm, checked three ways (fit, live, contacts) by a verifier that did not research
  it; two or three people per firm with every contact field, Hunter and Lemlist for what the web
  did not give, emails verified; the firm's website, LinkedIn, X, general email and phone; one firm
  signal and one person signal, reusing any on file from the last six months; and a note per firm,
  shown on the customer's List as "Why it's here", added with `add_many_to_list`'s new `notes`. The
  List is 200 or more, never padded; runs are resumable (`--batch`, default 60 firms a run) through
  the research log, and a final pass re-verifies one firm in ten before delivery.
- **`/requests`**, new: the access-request queue. Reads each request and the startup, recommends
  approve, contacted, decline or delete, and acts on approval: a Raise yes with the new
  `approve_raise_request` (a project in the Raise workspace and a guest invite), a software yes as
  `/invite-founder` does with `accessRequestId`. Needs the app's `get_access_request` and
  `approve_raise_request` tools.
- House rules §2 (synced to `yt` 0.12.2 and `yt-raise` 0.15.2): the unattended order run is the
  fifth thing that files without a card, and says exactly what it may file. New marker `Auto-filed
  by /fulfil-orders, unreviewed`, which `/catalog-hygiene` now lists.

## 0.4.2 (15 Nov 2026)

- House rules synced with `yt` 0.12.1: §12 says customers on Yellowtail Club never create tags
  (they ask the team), and the desk creates approved ones on Yellowtail Admin as the new
  `references/new-tags.md` says (create first, its group as parent, alongside the parent,
  `created: false`, and customers' requests).

## 0.4.1

- **`yt`'s commands are nine areas with actions** (`yt` 0.12.0): every `/yt:` command named here
  is the new one (`/yt:investors find`, `/yt:pipeline add`, `/yt:meetings summary`, …). The
  marker `Auto-filed by /find-investors, unreviewed` is unchanged.
- House rules and display guidance synced with `yt` 0.12.0 (byte-identical across the three
  plugins); house rules §2 names `/yt-admin:signals scan`.
- `/fulfil-orders` and `/invite-founder` point at `/catalog-hygiene` (not the old
  `/crm-hygiene --catalog`).

## 0.4.0

- **`/signals`, one command for signals** (Perry, 5 Nov 2026), replacing `/signal-intake`,
  `/signal-scan` and `/backfill-deal-signals`: fewer skills that each do more, with the detail in
  references read only for the action being run. `/signals intake`, `/signals scan` and `/signals
  backfill` (or `/signals` alone, which picks the action from what it is given). The three
  procedures are unchanged, now `skills/signals/references/intake.md`, `scan.md` and
  `backfill.md`, beside the references `/signal-intake` had.
  - **Scheduled tasks**: the daily scan's prompt is now `/yt-admin:signals scan --unattended`.
    Re-run `/schedules` (or edit the "Yellowtail · Signal scan" task) after updating.
  - House rules §2 still names `/yt-admin:signal-scan`: it is shared byte-for-byte with `yt` and
    `yt-raise`, and changes with them.
- **`/help` explains the desk**, not only the commands: the daily research and its schedule, what
  `--unattended` may write, and which connectors are needed (Yellowtail Admin) and which make the
  runs better (Apollo, Lemlist, Clay, Hunter, Apify).

## 0.3.0

- **Research connectors** (Perry, 5 Nov 2026): a new desk reference,
  `references/research-connectors.md`, for finding which extra connectors a session has and using
  them. It is not one of the references shared with `yt` and `yt-raise`.
  - **Enrichment connectors**: `/lead-enrichment` uses whatever the client has connected (Apollo, a
    Lemlist connector, Clay, Hunter or another) after the public web and before Yellowtail's own
    Lemlist key (`enrich_person`). It keeps only matches whose firm and role agree with the record,
    files `verified` only for an email the provider reports deliverable or verified, and names the
    provider in each value's source. `--web-only` and `--enrich-max` (a budget across every
    provider) replace `--no-lemlist` and `--lemlist-max`, which still work. `/prospecting` and
    `/signal-intake` follow the same order.
  - **Apify**: `/signal-scan` reads the LinkedIn and X posts of firms and their partners in bulk
    through Apify actors, one LinkedIn and one X run per group of ten firms (`--apify-max`, default
    10; `--no-apify`), and falls back to the web. Actors read public data only: never a login,
    cookie or session of ours, never an actor that messages, connects, likes or follows. Each
    research check records the actor and run, so the desk can pin its choices in the reference's
    **Pinned actors** table. `/signal-intake` and `/backfill-deal-signals` may use Apify too.
- `/schedules` lists the enrichment connectors and Apify as optional for the daily runs. They must
  be connected in the client that runs the schedule.

## 0.2.0

- **`/tag-backfill`** (Perry, 4 Nov 2026): after a new tag, find the catalog's firms that should
  carry it, check each against its own description and portfolio, and retag in batches of about 15
  on approval. Moved from `yt`'s `/create-investor`, where it was offered to platform admins only:
  a desk process does not ship in the customer plugin, even behind an admin check.
- `/catalog-hygiene` points at `/yt:create-investor` by its full name.
- **The desk's daily research, built to run on a schedule** (Perry, 4 Nov 2026), each taking its
  next batch from a queue in Yellowtail and recording what it checked, so tomorrow starts where
  today stopped:
  - **`/prospecting`**: new investor firms, with their partners and public contact details, for the
    next five paying projects, researched in up to five parallel groups by shared interests, so
    every project in the batch gets at least one new investor. Files to the global catalog with
    `Auto-filed by /prospecting, unreviewed`.
  - **`/lead-enrichment`**: the next 25 firms (website, LinkedIn) and 25 people (email, LinkedIn,
    phone, X), emptiest first, then unverified details checked again; the public web first, Lemlist
    for what it did not give.
  - **`/signal-scan`**: the next 50 investors within subscribed customers' interests, scanned across
    filings, LinkedIn and X, blogs, press, podcasts and events; one or two signals each, published.
  - **`/schedules`**: sets the three up with `/fulfil-orders` in the client's scheduler (a plugin
    cannot start a schedule itself), or reports how yesterday's runs went (`--status`).
- House rules §2: the desk's scheduled research is the fourth exception to cards, run with
  `--unattended` only, and what it may and may not write.
- `/catalog-hygiene` lists firms auto-filed by `/prospecting` as well as `/find-investors`.
- New tools on the Yellowtail Admin connector: `list_research_queue`, `list_research_checks`,
  `get_research_check`, `create_research_checks`, `update_research_check`,
  `delete_research_check`, `enrich_person` and `get_enrichment` (Lemlist).
- The Yellowtail Admin connector now lists `delete_access_request` (it was documented but missing).
- **`/fulfil-orders` reads the buyer's targeting** (`get_order`'s `targeting`: raise size, lead, investor types, regions, a note) and builds the List to it within the frozen brief.
- The plugin contract now covers tools named `enrich_`, `publish_`, `send_` and `resend_`.

## 0.1.0

- First release (Perry, 4 Nov 2026): the desk split out of the customer plugin, on the Yellowtail
  Admin connector (`/api/mcp/admin`, platform admins only). `/fulfil-orders` and `/invite-founder`
  from `yt` 0.9.0; `/signal-intake` and `/backfill-deal-signals` from `yt-raise` 0.13.2;
  `/catalog-hygiene` from `yt`'s `/crm-hygiene --catalog`; and `/help`.
