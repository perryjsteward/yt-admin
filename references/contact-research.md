# The contact pass

How every Yellowtail skill finds a firm's and a person's contact details before filing them, and
the **gate** that stops anything being filed without it (house rules §5). It is our own version of
what Hunter does (find a domain's public addresses, learn its pattern, build the person's address
from it), done by hand with web search and fetch, because we do not have Hunter yet (Perry, 29 Nov
2026). Everything it finds is filed **`unverified`** with its source. When Hunter (or another
verifier) is added, it checks these values and only its deliverable verdict makes one `verified`.

This file is shared, byte-identical, by `yt`, `yt-admin` and `yt-raise`.

## 1. The fields, in this order

| Firm | Where it is filed |
| --- | --- |
| Name | `name` (the name the firm uses) |
| Website | `websiteUrl` (the root) |
| X / Twitter | `attributes.twitter_url` (full `https://x.com/<handle>` URL) |
| LinkedIn company page | `linkedinUrl` |
| Office phone | `attributes.phone` (international format, `+44 20 7946 0000`) |
| General email | `attributes.general_email` (the firm's shared inbox) |

| Person | Where it is filed |
| --- | --- |
| Name | `fullName` (as they write it, from the team page or LinkedIn) |
| Work email | `email`, `emailStatus` |
| Work phone | `phone`, `phoneStatus` |
| LinkedIn | `linkedinUrl`, `linkedinStatus` |
| X / Twitter | `twitterHandle` |

Location (`locationCity`, `locationCountry`) is found on the way and filed when it is clear.

## 2. The gate

**No new firm and no new person is filed until every field above has been searched**, on the card,
in an unattended run, from an order's review sheet, or auto-filed by `/investors find`. Each field
ends in one of two states:

- **a value**, with its status (`unverified` unless §6 says otherwise) and one source line; or
- **`not found — searched: <where>`**, naming the pages and searches tried.

A card, dossier or sheet row with a field in neither state is unfinished: finish the pass before
showing it, and never file it. "Searched" means the steps below were done, not that one search came
back empty. Filling an existing firm's or person's empty fields runs the same pass for the fields it
fills.

A run says what it got, once, in its report: `Contacts: emails 41/52 (17 published, 24 pattern),
phones 9/52, LinkedIn 50/52, X 22/52 · firms: X 14/20, phone 12/20, general email 16/20`.

## 3. Collect the firm's evidence once

Do this once per firm and reuse it for every person there. Most of it comes from two or three page
fetches.

1. **The mail domain.** Usually the website's domain, but take it from a real address if one shows
   another (the site is `kiln.vc`, the team writes from `kilnventures.com`). A firm with addresses on
   two domains uses the one its people's addresses use.
2. **The firm's own pages**, fetched: home (header and footer links: X, LinkedIn, phone, inbox),
   team, contact, about, imprint / legal notice / Impressum (European firms publish a phone and an
   address there by law), privacy policy (often names a contact address), press or news, careers,
   and any PDF the site links (fund reports, ESG reports).
3. **The domain on the web**: search `"@<domain>"`, then `"@<domain>" <surname>` for each person.
   Press releases (the "media contact" line), event speaker pages, podcast show notes, portfolio
   companies' announcements, newsletters and bylines, GitHub, company registry filings that publish
   addresses.
4. **Its LinkedIn company page** (search `"<firm>" site:linkedin.com/company`, matched on name,
   website and HQ) and **its X account** (the site's link first; otherwise a search hit only if the
   profile links the firm's site).

Write down every address found with **who it belongs to and the URL it was seen on**. That list is
the evidence for everything in §4, and the `searched:` list when something is not found.

## 4. Email

**4.1 The firm's general inbox.** A shared address on the firm's own pages (`hello@`, `info@`,
`contact@`, `team@`, `office@`, `invest@`, `pitch@`, `deals@`). Prefer the one the firm says founders
should use (`pitch@`, `deals@`, `investments@`) over `info@`. It goes in `attributes.general_email`,
with the page in the profile note. A role address never goes on a person and is never evidence for a
pattern.

**4.2 A person's published address.** An address on a page that names them (the team page, a press
release naming them as contact, their own site or post). That is the email, `unverified`, source
`listed on <url>`. It beats any pattern.

**4.3 The pattern.** From the named addresses in §3 (people at this firm, at this domain), match
each against the usual formats:

| Pattern | Sarah Lee → |
| --- | --- |
| `{first}` | `sarah@` |
| `{first}.{last}` | `sarah.lee@` |
| `{f}{last}` | `slee@` |
| `{first}{last}` | `sarahlee@` |
| `{first}{l}` | `sarahl@` |
| `{f}.{last}` | `s.lee@` |
| `{first}_{last}` | `sarah_lee@` |
| `{last}` | `lee@` |
| `{last}.{first}` | `lee.sarah@` |

The firm's pattern, and how sure it is:

- **high**: two or more named addresses share it and none disagrees;
- **medium**: one named address shows it and none disagrees;
- **none**: no named address at the domain, or addresses that disagree with no clear majority (two
  `{first}`, one `{f}{last}` is `{first}`, medium; one of each is none).

With `none` there is **no email**: the field is `not found — searched: …`. Never use a "usual"
format with no address behind it, and never another firm's addresses.

**4.4 Build the address.** Apply the pattern to the name the firm uses for them (the team page's
"Tom", not the registry's "Thomas", unless the evidence shows full first names): lower case; accents
dropped (`é` → `e`, `ø` → `o`) unless the firm's own addresses show a transliteration (`ü` → `ue`);
middle names left out unless the pattern shows them; a double or hyphenated surname written the way
the firm's examples write one, and with no example, the pass gives no address for that person
(`not found`, with the reason).

**4.5 What you can check without Hunter.** Never send an email to test an address. Do check:

- the person still works at the firm (the team page today, or a current LinkedIn title);
- no other published address for this person contradicts it;
- the domain accepts mail: with a shell, `dig +short MX <domain>` (or `nslookup -type=mx`) returns a
  mail server. No mail server means no email at that domain, whatever the pattern says.

**4.6 File it** `unverified`, with the source naming the evidence and the confidence:
`pattern {first}@ from sarah@kiln.vc, tom@kiln.vc (kiln.vc/team), high` or
`pattern {f}{last}@ from jrowe@kiln.vc (press release, kiln.vc/news/fund-ii), medium`. These source
lines are how a later Hunter pass finds every address it should check.

## 5. Phone, LinkedIn and X

- **Office phone (firm):** the contact page, imprint / Impressum, the site's footer, the LinkedIn
  company page or a press release's contact line. International format. It is the firm's: never
  filed as a person's phone.
- **Work phone (person):** only a number published as **theirs** (a direct line in a press release,
  a signature on a public page, their own site). A personal mobile never, whatever a source shows.
- **LinkedIn (person):** `"<full name>" "<firm>" site:linkedin.com/in`, the team page's links, their
  own site. Taken only when firm, title and city match: it is the dedup key.
- **X (person):** linked from their site, the team page or their LinkedIn; a search hit only if the
  profile names the firm or their role. **X (firm):** as §3.4.

## 6. Status and sources

- Everything the pass finds is **`unverified`**, published addresses included: the page may be old.
- **`verified`** only from the user's own material (an email they received, a signature they
  pasted), their saying they checked it, or a verifier's deliverable verdict at the time (Hunter
  `valid`, Apollo `verified`, Lemlist `deliverable`), named in the source.
- Every value carries one source line (`sources.email`, `sources.phone`, `sources.linkedinUrl`,
  `sources.twitterHandle` on a person; the profile note for a firm's fields).
- The pass never overwrites a `verified` value, and changes an `unverified` one only when it finds
  it stale (the person left, the page now shows another address).

## 7. When a verifier is connected

Where Hunter is available (a workspace's key through Yellowtail's `find_email` / `verify_email`, or
a Hunter connector) or another enrichment connector is, it runs **after** §3–§4 and only for what
they left: find the email the pass could not, and verify the ones it built. Its verdict decides the
status (§6); an address it reports `invalid` is removed, and one it reports `accept_all` or
`unknown` stays `unverified`. Without one, the pass is the whole search, and the report says so
once: "Contact pass by hand; no verifier connected."
