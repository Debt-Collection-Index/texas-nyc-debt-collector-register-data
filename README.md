# Texas and New York City debt collector register data, from Debt Collection Index

Two tables computed by [Debt Collection Index](https://debtcollectionindex.com), an independent directory of US debt
collection agencies built from state public registers. Debt Collection Index is not a debt collector.

Both tables are free to reuse under the [Creative Commons Attribution 4.0 International license](LICENSE)
(CC BY 4.0): copy them, share them and build on them, as long as you credit Debt Collection Index with a link to the
table's page, link to the license, and say if you changed anything.

Archived with a permanent DOI on Zenodo: [10.5281/zenodo.24686619](https://doi.org/10.5281/zenodo.24686619)
(release v2026.11.05).

## The tables

| File | What it shows | As of | Page with the full method |
|---|---|---|---|
| [`bond-continuity.csv`](bond-continuity.csv) | The 2,147 companies holding an active Texas debt collector bond in Debt Collection Index's read of the state register (99.5% of the records the portal reports), grouped by how many years they have been continuously bonded. Median: 13.1 years. | 2026-11-05 | https://debtcollectionindex.com/data/bond-continuity/ |
| [`nyc-license-continuity.csv`](nyc-license-continuity.csv) | The 990 companies holding a live New York City Debt Collection Agency license, grouped by how many years they have been continuously licensed. Median: 9.2 years. | city list of 2026-08-20 | https://debtcollectionindex.com/data/nyc-license-continuity/ |

Each file opens with lines starting `#` that give its title, its source, the date the source was read, the license
and the credit (the New York City file also gives the date of the city's list). The data rows follow. Tools that expect plain
CSV will read those lines as data; in pandas, for example, skip them with `pandas.read_csv(path, comment='#')`. Shares are rounded to one decimal place,
so a column may not add up to exactly 100%.

## Where the figures come from

- **Texas:** the Texas Secretary of State's debt collector bond records, from its live TPDC Public Search Portal and
  from every filing held in the classic register (the older system), which stopped updating in August 2025. Filings are grouped per
  company and coverage periods are joined; a gap breaks the span.
- **New York City:** the Department of Consumer and Worker Protection's own open data (Issued Licenses, Historical
  Licenses, and License Revocations, Suspensions, Surrenders, and Reinstatements). City license records do not survive
  renewals, so tenure is joined across every record a company has held, counting pre-2014 history only where the city's
  historical dataset corroborates it. Some tenures are therefore conservative.

The pages linked above give the full method and its limits.

## What these figures do not show

A bond or license record is a coverage fact, not a judgment of quality. These tables say nothing about how a company
treats people, its complaint history, or companies not on the Texas bond register or the New York City license list.

## How to credit

> Debt Collection Index, "Texas debt collector bond continuity distribution", as of 2026-11-05,
> https://debtcollectionindex.com/data/bond-continuity/ (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/)

> Debt Collection Index, "NYC debt collection agency license continuity distribution", city list of 2026-08-20,
> https://debtcollectionindex.com/data/nyc-license-continuity/ (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/)

The data pages also give a citation for the figures in their own text; use the lines above when crediting the tables.

## Corrections

If you find an error, the corrections route is at https://debtcollectionindex.com/corrections-policy/.
