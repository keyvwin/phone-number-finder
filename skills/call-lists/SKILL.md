---
name: call-lists
description: Build a cold calling list of B2B leads with phone numbers. b2bsearch--b2b-leads-with-phones returns leads with a verified mobile number and a live email on every row (people without both are skipped free); b2bsearch--linkedin-to-phone adds numbers to leads the user already has (profile URLs, emails or "name, domain" lines in, misses free); the includePhones switch of b2bsearch/b2b-leads-finder (through call-actor) adds numbers where they are on record. Numbers are US-centric. Use for "leads with phone numbers", "a call list of US founders", "mobile numbers for these 40 leads", "direct dials for my shortlist", "who can my SDRs call". Size first with the free count; expect far fewer leads than the count.
---

# Call lists

Numbers are mobile numbers that were verified when they were collected, never a
company switchboard. They are US-centric. From the Actors' READMEs:

- `b2bsearch/linkedin-to-phone`, sample of 829 profiles on 2026-09-30: a number on
  record for about 25% of US decision makers, about 8% of other US profiles, 0 to 2%
  outside the US; 93% of the numbers are US (+1).
- `b2b-leads-with-phones`, run on 2026-10-14: 25 US sales leaders delivered from 129
  matching people read, so about one lead per five people counted.

Before a non-US calling list, tell the user to expect very few rows (misses are free).

## Pick the path

| Situation | Tool | Per 1,000 (Free / Starter / Scale / Business and up) |
|---|---|---|
| New list, a number on every row | `b2bsearch--b2b-leads-with-phones` | lead $3 / $2.50 / $2 / $1.50, plus number $5 / $4 / $3.50 / $3 |
| New email list, numbers where on record | `call-actor` → `b2bsearch/b2b-leads-finder` with `includePhones: true` | lead price, plus number $5 / $4 / $3.50 / $3 per lead with a number |
| Leads already in hand, numbers for a shortlist | `b2bsearch--linkedin-to-phone` | $18 / $18 / $16 / $14 per number found, a miss is free |

So 1,000 leads with numbers cost $8 on the Free plan and $4.50 on Business and up. The
tool description's price applies if it differs.

The cheap chain: if the user will call most of the list, take the numbers in the first
run (`b2b-leads-with-phones`). If they will email everyone and call only a shortlist,
build the email list first (`b2bsearch/b2b-leads-finder` through `call-actor`), let the user pick, then run
`b2bsearch--linkedin-to-phone` on the shortlist only: misses cost nothing.

## Workflow

1. Count for free with `b2bsearch--people-database-search`, `mode: "count"`, US
   filters where possible. There is no free phone count; use the ratios above to
   estimate.
2. Sample: `maxResults: 25`, show rows.
3. Full run with `maxResults` set to the need, `excludeDatasets` with the sample.

## `b2bsearch--b2b-leads-with-phones`

Same filters as the leads finder (`jobTitles`, `seniority`, which now also takes the
title-tag levels `owner`, `head`, `partner`, `senior`, `entry`, `intern` (with any of these
six chosen, `other` cannot be added), `countries`, `cities`,
`industries`, `companySizeMin` / `companySizeMax`, `companyDomains`, `keywords`,
`emailType`, `maxPerCompany`, `excludeDatasets`, `updatedAfter`, the exclude fields and
`apolloUrl`), plus `departments` (the function the person works in, such as `sales` or
`marketing`), `excludeKeywords` (drop people whose headline has a word, up to 10) and
`phoneRequired`: on (default) every lead has a number; off, a live
email is enough and the number is added where one is on record (the number is then
charged only for leads that have one).

Rows: `phone` (E.164), `phones` (every number on record), `email`, `emailType`,
`fullName`, `jobTitle`, `companyName`, `companyDomain`, `location`, the profile URL. At the
same price each lead also carries, when on record, the employer (`companyWebsite`,
`companyFounded`, `companyCity`, `companyCountry`), its funding (`fundingStage`,
`lastFundingDate`, `lastFundingAmountUsd`) and tenure (`positionStartYear`,
`currentTenureYears`, `totalExperienceYears`). A `skipped_no_contact` note row says how
many people were skipped free.

## `b2bsearch--linkedin-to-phone`

Input: `profileUrls`, up to 20,000 entries, mixed freely: a profile URL or handle, an
email address, or `"Jane Smith, acme.com"`. Take the profile URL column from the
earlier lead rows.

Rows: `_status` (`found`, `no_phone`, `not_found`, `profile_removed`, `invalid`),
`primaryPhone`, `phones`, `phoneCount`, `fullName`, `jobTitle`, `company`. Only
`found` rows are charged, once per row however many numbers it carries.

## Rules

- A number may no longer belong to the person; records can be out of date.
- Calls and texts have their own rules: in the US the TCPA and the federal and state
  Do Not Call lists, elsewhere the local equivalent. The user is responsible for
  checking them and for the consent autodialers and texts require.
- B2B calling only; never a consumer list.
- Grok Bot and other agents can now place a phone call themselves. Hand the agent one
  person the user named, never a list to dial through; the agent says it is an assistant
  calling on the user's behalf. Dialing a list is the user's job, with their own dialer
  and their own compliance checks.

<!-- actor-links:start -->
## Actor pages

- [Leads Scraper with Mobile Numbers & Emails](https://apify.com/b2bsearch/b2b-leads-with-phones)
- [LinkedIn Phone Number Finder](https://apify.com/b2bsearch/linkedin-to-phone)
- [B2B Leads Finder & Scraper](https://apify.com/b2bsearch/b2b-leads-finder)
- [LinkedIn People Search Scraper](https://apify.com/b2bsearch/people-database-search)
<!-- actor-links:end -->
