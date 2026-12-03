# The order research standard

A customer paid for this List. They will email these people with their own name on the message,
and judge Yellowtail by who replies. So every firm on it has to be one a well-connected founder's
adviser would put there by hand, and every fact about it has to be true today. **Two hundred
excellent firms, each with a reason, beats two hundred and fifty of which thirty are dead funds.**
The number is a floor we earn, never one we pad to.

This is the bar for every firm, catalog or new. `SKILL.md` says when each part runs; this says
what "good enough" means.

## 1. The investor profile (written before any search)

Before looking at a single firm, write the order's **investor profile** from the `brief` and the
buyer's `targeting`, in this shape, and keep it in the run's working file
(`order-<number>/profile.md`, below) and the first research check's `details.profile`:

```
Startup:   Heatloop — industrial heat pumps for food processing (heatloop.io), UK
Raising:   $3M seed (targeting.raiseSize), no lead yet (targeting.lead) → leads first
Fits:      stage Seed (Pre-seed / Series A acceptable as edges)
           sector Energy › Industrial decarbonisation (+ parent Energy); Climate Tech focus
           geography United Kingdom, Europe (targeting.geographies)
           types  Early-stage VC, Corporate VC (targeting.investorTypes)
Cheque:    $500K–$2M to lead a $3M seed; followers $100K–$1M
Exclude:   "No Octopus Ventures, we've spoken" (targeting.notes); off-thesis: consumer, crypto
Comparable startups: 5–10 companies like this one that raised in the last 24 months
           (from the web: Dealroom/Crunchbase pages, press), and who backed them
```

**Comparable startups are the best source of fit there is.** A fund that led the seed of a
startup like this one in the last two years has proved its thesis with money. List them with
their round, date and investors, and source each line.

## 2. Where candidates come from

Build a **pool of about 1.3× the target** (260 for 200) before choosing, catalog first, within the
order's search budget (`budget.md`: about 60 searches for the pool, each naming many firms):

1. **The catalog.** `list_prospects` for the project, every page, `strong` and `good` bands. Then
   `list_companies` with the profile's tag facets for firms `list_prospects` ranked lower but that
   carry the stage and sector. Catalog firms are candidates, not answers: they go through the same
   checks as new ones (§4), because a firm filed a year ago may have stopped investing.
2. **Comparable startups' investors** (§1): every lead and named participant in their rounds. A
   comparable already in Yellowtail (a company of kind `startup`) gives them without a search:
   `list_funding_rounds { companyId }` lists each round with its investors, leads first. Then
   `list_co_investors` for the two or three strongest fits: firms that keep backing the same
   startups are candidates too.
3. **Recent deals in the sector, stage and geography**, last 12–18 months: trade press (Sifted,
   TechCrunch, EU-Startups, UKTN, Axios Pro, the sector's own press), firms' portfolio pages and
   announcements, LinkedIn posts by partners.
4. **Fund closes** in the last 24 months with a thesis that names the sector or stage: a new fund
   is deploying.
5. **Thesis pages**: firms whose own site says they back this sector at this stage.
6. **Credible curated lists** (a sector's "most active seed investors" from a data provider or a
   respected newsletter) as leads to check, never as evidence on their own.

Every new firm is searched in Yellowtail before it is treated as new (house rules §3).

## 3. Choosing: the scorecard

**Read what each firm actually backed first.** For every catalog firm, `list_portfolio
{ companyId }` (and `leadOnly: true` when the order needs a lead) is its record of rounds:
startups with their industry and geography tags, round types, dates and whether it led. It
answers the gates and the score with no search: two or more portfolio companies in the sector, the
geography or the stage count as evidence, the newest round dates Live, a comparable in it scores
Thesis fit 4, and its leads say whether it leads. A firm whose portfolio contradicts its thesis
page (says seed, backs Series B) is judged by the portfolio. A thin portfolio (few or no rounds on
file) proves nothing either way: fall back to its own pages.

Score every candidate in the pool. A firm is a **candidate for the List** only if it passes all
four gates and scores 12 or more of 20.

**Gates (any fail = out):**

| Gate | Passes when |
| --- | --- |
| Live | a dated investment, fund close or partner post about investing within the last **12 months** (18 for a firm whose fund is less than two years old and says it is deploying) |
| On thesis | its own words (site, fund announcement, partner post) name the sector or its parent, or two or more portfolio companies in the last 3 years are in it |
| Stage | it invests at the round being raised, by its words or its recent rounds |
| Geography | it invests where the startup is based, by its words or two or more portfolio companies there |

**Score (0–4 each):**

| | 4 | 2 | 0 |
| --- | --- | --- | --- |
| **Thesis fit** | backed a comparable startup (§1) | sector named on its thesis page | adjacent only |
| **Recency** | invested in the sector in the last 6 months | in the last 12 | older |
| **Cheque & role** | its cheque fits the raise and it leads (when no lead) / follows (when led) | cheque fits | unknown |
| **Reachability** | a partner who covers this sector, with a verified or published work email, or a high-confidence pattern | a named partner with a medium-confidence pattern email | nobody named, or no email |
| **Signal** | a dated signal in the last 6 months about this sector or stage | about investing generally | none |

The buyer's `investorTypes` and `geographies` decide order of preference, not a gate, unless
`notes` says "only". Firms named in `notes` to leave out are out, and so are their sister funds.

**Red flags: out, whatever the score.** The fund says it is not making new investments; the last
fund is more than six years old with no new one; the site is gone or parked; the partners named
have left (LinkedIn); portfolio is mostly the opposite stage (a Series B fund that did one seed);
a sector "focus" that is one company; it invests only through its own programme (an accelerator
cohort, a studio) the startup is not in; any legal or reputational problem in reputable press.

**Balance the List.** No more than a fifth from one investor type unless the buyer asked for that
type; with no lead yet, at least a third that lead rounds; no two vehicles of one manager unless
each is a real fit on its own (name both in the notes).

## 4. The three checks (every firm, by someone other than its researcher)

A firm goes on the List only after **three independent checks** pass, each from sources, never
from memory. Complete catalog firms take the light path (`budget.md`): the same three checks,
answered mostly from Yellowtail. The researcher builds the dossier; a **verifier** (another subagent where the client
has them, see `verification.md`) re-does each check from the sources and from fresh searches,
trying to prove the dossier wrong.

1. **Fit.** The gates and score in §3, each with the sentence and URL it rests on. The verifier
   opens each URL and confirms it says what the dossier claims, then searches once for evidence
   against ("<firm> not investing", "<firm> pivot", "<firm> stopped").
2. **Live.** The newest dated activity, opened and dated by the verifier. A firm's portfolio page
   with no dates is not evidence of when.
3. **Contacts.** The firm's six fields and each person's five are all in one of the gate's two
   states (house rules §5). For each person: still at the firm (current LinkedIn title or the
   firm's team page today), their role covers this sector or stage, and the email re-checked from
   its evidence: a published address is still on its page; a pattern address is rebuilt from the
   dossier's collected addresses (contact-research.md §4) and comes out the same, at high or medium
   confidence, on a domain with a mail server. Where a verifier is available (`verify_email` with a
   key, `enrich_person` with `verifyEmail`), it runs too: `invalid` is removed; `accept_all` or
   `unknown` stays `unverified`. And the **primary contact has a work email** (§5, The contact
   gate).

A check that fails is fixed (a better partner, a corrected date) or the firm is dropped with the
reason. Never put a firm on the List with a check marked "probably".

## 5. What each firm carries when it goes on the List

**The firm** (house rules §5, `get_company_kind` for the live keys):

| What | Where | Required |
| --- | --- | --- |
| Name | `name` | yes |
| Website | `websiteUrl` | yes |
| X / Twitter | `attributes.twitter_url` | searched always; filled when it has one, linked from its own site |
| LinkedIn company page | `linkedinUrl` | yes, unless it has none (say where you searched) |
| Office phone | `attributes.phone` | searched always; filled when published, international format |
| General email (pitch@, deals@, hello@, info@) | `attributes.general_email` | searched always; filled when published on its site, with the page in the profile note |
| HQ, description, tags (every applicable kind), cheque buckets (and exact `min_check_usd` / `max_check_usd` when stated), `lead_frequency`, `fund_size`, `notable_investments` | as `research-an-investor.md` in `../../signals/references/` says | what the sources support, nothing more |

**Its people: two or three**, the ones this founder should write to, in this order: the partner
who leads this sector or stage, a second partner or principal who covers it, then the person
who runs the firm's deal flow (a platform or investment team member who takes first meetings).
Not the fund's CFO, LPs, operating partners who don't invest, or a junior analyst when a partner
covers the sector. A two-person fund has two. Each person gets the work email, work phone, LinkedIn
and X of house rules §5, by the **contact pass** (`${CLAUDE_PLUGIN_ROOT}/references/contact-research.md`),
in this order:

1. **The firm's evidence, once** (contact-research.md §3): its team, contact, imprint and press
   pages fetched, every published address with who and where, the mail domain and its pattern with
   its confidence. The same fetches give the firm's X, office phone and general email.
2. **Each person:** a published address first, then the pattern (high or medium only); the team
   page and their LinkedIn, fetched, for the role (does it cover this sector?), current title,
   LinkedIn URL, X and a direct line if one is published.
3. **The enrichment tool** (`SKILL.md` § An enrichment tool first), **once per firm, on its
   main contact** (Jack, 29 Nov 2026: the customer writes to the primary first, and a 200-firm
   order is 200 lookups, not 600). The second and third people keep the pass's addresses.
   - **Credits first.** At the start of the run, read the tool's remaining credits (Hunter:
     `Get-Usage`) and put them in the desk note. When they won't cover the firms left, spend
     them in this order: main contacts with no email or a low guess, then pattern-built, then
     published.
   - **Skip** a main contact already `verified` by a check in the last 90 days.
   - **Find, don't verify a guess.** Hunter: `Email-Finder` with the full name and the firm's
     mail domain. Never `Email-Verifier` on an address the pass built from a pattern (Hunter's
     own rule); Email-Finder returns its check with the address.
   - **valid, score 90+, not Accept all** → filed `verified`, source `hunter, valid <score>`.
     An address that differs from the pass's replaces it; the old one goes in the profile note.
   - **Accept all** → stays `unverified`, source `hunter, accept_all <score>`; no more lookups at
     that firm.
   - **Nothing found, or invalid** → the next person becomes main contact and gets one lookup;
     then the contact gate decides.
   Yellowtail's own `find_email` / `verify_email` / `domain_search` need a workspace Hunter key
   and refuse without one; a Hunter **connector** is used directly instead. A tool that runs out
   of credits mid-order is dropped, named in the report and the desk note, and the rest of the
   order stays with the contact pass.

Every value filed carries its source; everything the pass finds is `unverified`, and only a
deliverable check makes an email `verified`.

**The contact gate** (Perry, 29 Nov 2026). A customer paid for people to write to, so an empty
contact is a defect, not a gap. Before a firm goes into the review sheet:

- every firm and person field is a value with its source or `not found — searched: …`;
- its **primary contact has a work email** (published, a high or medium pattern, or verified). No
  email for the best person → make the next person at the firm who has one the primary (and say why
  in the dossier) → no one at the firm has one → the firm is **rejected** with the reason `no
  reachable contact` (the reviewer can rescue it from Rejected);
- a firm's general inbox never stands in for its primary contact's email.

Each run reports the order's coverage (contact-research.md §2), and the sheet's Summary carries it.

**Its primary contact** is the first of those people: the one the List tells the founder to
write to.

**Two signals, one about the firm and one about a person there** (Perry, 15 Nov 2026), each
recent, dated and public (`../../signals/references/what-is-a-signal.md`):

1. First look in Yellowtail: `list_signals` with the firm's `companyId`, then each person's
   `personId`, `status: all`. A published signal from the **last six months** that says
   something a founder would act on counts: reuse it, don't file another.
2. Only what is missing is researched: the firm's latest relevant deal, fund close or thesis
   statement; a partner's recent post, talk, podcast or deal. Filed with `file_signal` (dry run
   first), `company: { id }` and, for the person's, `person: { id }`, the source URL and the date
   it happened.
3. Nothing recent to find for the firm is a red flag for §3's Live gate; nothing for a person is
   fine: say so in the dossier.

## 6. The note: why it is on the List

Every entry gets a note, written for the founder, read in their List as **Why it's here**. Two or
three sentences, plain, specific and checkable:

> Led Kelvin Labs' £2.5M seed (industrial heat recovery) in June 2026, and its Fund II thesis
> names industrial decarbonisation. Leads seed rounds at £500K–£1.5M. Write to Anna Weiss,
> the partner who led Kelvin; she posted about process-heat electrification in October.

- **Lead with the strongest evidence**: a comparable deal, then what its portfolio shows (`list_portfolio`:
  "Led three UK B2B climate seed rounds in the last year, including Kelvin Labs"), then the thesis,
  then a signal. Cite a round by its public announcement; never name Crunchbase as the source, nor
  quote a round filed with `source: crunchbase` that has no public announcement, until Perry
  confirms our Crunchbase licence.
- **Name the person to write to** and why them.
- **Say what makes it fit this round**: leads or follows, cheque range, stage.
- Dates and numbers only from the dossier's sources. No hype ("top-tier", "perfect fit"), no
  promise ("will invest"), nothing internal (scores, "auto-filed", other customers), and nothing
  said in confidence.
- Under 400 characters where it can be; never more than 600.

## 7. The run's working file

A run keeps its dossiers in a working folder, so a long order survives a session ending and the
next run picks up where this one stopped: `order-<number>/` in the scratchpad or working
directory, with `profile.md` (§1), `pool.csv` (every candidate, its source and status:
`pool`, `researching`, `verified`, `rejected: <reason>`, `on list`) and one
`firms/<slug>.md` dossier per firm in the shape `verification.md` gives, and the **review sheet**
(`review-sheet.md`), which is what a person checks before anything reaches Yellowtail. The records
that last beyond this machine are the Google Sheet copy and each run's research check (`SKILL.md`
step 10), which lists the firms it rejected and why, so a later run on a fresh machine skips them.
