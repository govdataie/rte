# RTÉ Flows

This folder is the working area for building out RTÉ funding flows.

RTÉ is primarily a fund **recipient**, not a grant-maker, so the priority here is `intra_state`
inflows (Exchequer/licence-fee funding reaching RTÉ), not `state_to_private` outflows. RTÉ
commissions independent programming and buys in services commercially and contractually; that
spend is not a public grant ledger and is explicitly out of scope unless and until a specific,
source-backed grant-style disbursement from RTÉ to a private party is found.

## Current State

- `seed_2011_2024_inbound_public_funding.csv`
  One `intra_state` row per year, 2011-2024, built directly from the `income,licence_fee_and_government_funding`
  line already present in this repo's `finances.csv` (sourced from the Financial History table published in
  each year's RTÉ annual report). Values are in EUR_000 in `finances.csv` and are converted to full euro here.

At the time of writing, the generated slice contains 14 RTÉ inflow rows (2011-2024) totalling
approximately EUR 2.66 billion in combined licence fee and government funding, and zero outflow rows.

## Payer (Department) Mapping

`finances.csv` reports a single combined `licence_fee_and_government_funding` figure per year; it does not
itemise which government department the funding came through, or split licence fee income from direct
Exchequer government funding, in years before 2024. The department responsible for broadcasting and media
policy — and therefore used as `payer` here — changed twice over 2011-2024, based on well-documented Irish
government department restructuring:

- **2011-2015**: Department of Communications, Energy and Natural Resources (`department_of_communications_energy_and_natural_resources`)
- **2016-2019**: Department of Communications, Climate Action and Environment (`department_of_communications_climate_action_and_environment`, renamed from the above on 23 July 2016; reuses the existing slug already present in `/fast/govdata/flows/model/funders.csv`)
- **2020-2024**: Department of Tourism, Culture, Arts, Gaeltacht, Sport and Media (`department_tourism_culture_arts_gaeltacht_sport_media`, established when broadcasting/media policy split off from the communications department in June 2020; reuses the existing slug already present in `/fast/govdata/flows/model/funders.csv`)

Both 2016 and 2020 are mid-year transition years; the department attributed to each of those calendar years
is the one in place at 31 December of that year (the department in place for the second half of the year in
both cases), consistent with a year-end convention. This is a simplification worth revisiting if a
department-level breakdown by note ever becomes available for those specific years.

## Known Gap: 2024 Exchequer Sub-Split

Secondary press coverage of RTÉ's 2024 annual report (published 29 October 2025) states that of the EUR 222.3m
combined licence fee and government funding total for 2024, approximately EUR 48.0m was Exchequer government
funding recognised in the year (with EUR 32.0m of that actually received in cash in 2024, the remainder
recognised on an accruals basis). This figure could not be independently confirmed by fetching RTÉ's own
annual report pages or `rte.ie` news pages directly (both returned HTTP 403 to automated fetches during this
work), so it has **not** been added as a separate flow row — doing so would double-count against the existing
combined-total row for 2024. It is recorded here as a backlog item: if the exact licence-fee/government-funding
split for 2024 (and, going forward, for 2025-2027 under the new EUR 725m three-year funding package) can be
confirmed against RTÉ's primary annual report or Vote accounts, the ar2024+ rows should be split into two
sub-rows (licence fee portion + government funding portion) rather than one combined row.

## Out of Scope / Backlog

- **RTÉ outbound commissioning spend.** RTÉ pays independent production companies, sports rights holders and
  other commercial suppliers for content; these are commercial/contractual payments, not grants, and are not
  modelled here. If a genuinely grant-like RTÉ disbursement (e.g. a scheme RTÉ itself administers) is ever
  identified with an exact, source-backed amount, it could be added as a `state_to_private` row.
- **Sound & Vision / Media Fund schemes.** These are administered by Coimisiún na Meán (formerly the
  Broadcasting Authority of Ireland), not by RTÉ, and fall outside RTÉ's own inflow/outflow ledger; they
  belong in a Coimisiún na Meán entity repo if/when one is built.
- **2025-2027 EUR 725m funding package.** The government's July 2024 hybrid funding agreement (EUR 225m in
  2025, EUR 240m in 2026, EUR 260m in 2027) postdates the years currently covered in `finances.csv`
  (through ar2024) and has not been added as flow rows; it should be picked up once RTÉ's 2025 annual report
  and finances extract are available.
- **Pre-2011 years.** `finances.csv` only covers ar2011 onward, so this flow slice does not reach further back.
- No new private-sector entities were identified for this slice (no `state_to_private` rows), so
  `entities.csv` and `entity_aliases.csv` are header-only in this repo.

## Working Rules

- Only add ledger rows when the amount, recipient/payer, and source are exact enough to defend.
- Prefer reusing existing payer slugs from `/fast/govdata/flows/model/funders.csv` over inventing new ones.
- Never fabricate a number, date, or URL; if a fact can't be verified, leave it out and note the gap here
  instead of guessing.
