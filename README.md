**Updated source (always current): https://www.llcpublishers.com/learn/how-much-does-llc-publication-cost-in-new-york-county-by-county-breakdown-2026**

# New York LLC Publication Cost by County

LLC Publishers' fixed, all-inclusive price for completing the New York LLC publication requirement
(Limited Liability Company Law Section 206) in each of New York's 62 counties, one row per county.

This repository holds the data only. The page above is the article the data comes from: it explains
why the cost differs by county and what each price covers, and it offers this same file, rebuilt
from LLC Publishers' price list every day. This repository is a dated copy of that file.

## This copy

- **Prices as of:** December 2026 (the `As of` column of every row says the same month)
- **Taken on** December 9, 2026 from
  https://www.llcpublishers.com/api/research/ny-llc-publication-cost-by-county/prices.csv

## File

| File | What it holds |
|---|---|
| `data/ny-llc-publication-cost-by-county.csv` | One row per New York county: 62 rows, in alphabetical order |

Every field is quoted (RFC 4180), lines end in CRLF, and the encoding is UTF-8.

**Columns**

| Column | Meaning |
|---|---|
| `County` | The county. Three New York City counties also carry their borough name: "Kings (Brooklyn)", "New York (Manhattan)" and "Richmond (Staten Island)" |
| `LLC Publishers price, all-inclusive (USD)` | LLC Publishers' fixed price in that county, in US dollars. It covers newspaper publication in a daily and a weekly newspaper for six weeks, both notarized affidavits of publication, the Certificate of Publication filing with the New York Department of State, and the state filing fee |
| `New York State filing fee included in the price (USD)` | The fee the Department of State charges to file the Certificate of Publication. It is already inside the price column, not added to it |
| `As of` | The month the price list was read |
| `Source` | The credit to give when you reuse a row |

## What these figures are

- Each figure is read from LLC Publishers' price list, the list its checkout uses. It is that
  county's listed price, not an estimate or an average.
- They are one company's prices. They are not what a newspaper charges an LLC that arranges its own
  publication; the article gives estimates of that for each county.
- Prices change when newspaper rates change. Cite the month in the `As of` column, and use the page
  above for today's prices.

## How to cite

> LLC Publishers, "New York LLC Publication Cost by County",
> https://www.llcpublishers.com/learn/how-much-does-llc-publication-cost-in-new-york-county-by-county-breakdown-2026

GitHub's "Cite this repository" box reads `CITATION.cff`.

## License

The file in this repository is licensed under the Creative Commons Attribution 4.0 International
License (CC BY 4.0): see `LICENSE`, or https://creativecommons.org/licenses/by/4.0/. Credit
"LLC Publishers" and link to
https://www.llcpublishers.com/learn/how-much-does-llc-publication-cost-in-new-york-county-by-county-breakdown-2026.

## About

LLC Publishers (https://www.llcpublishers.com) handles the New York LLC publication requirement,
publication in two newspapers and the Certificate of Publication, for LLCs in all 62 New York
counties.
