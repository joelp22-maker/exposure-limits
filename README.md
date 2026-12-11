# US workplace exposure limits and NFPA 704 ratings as CSV: OSHA PEL, Cal/OSHA PEL, NIOSH REL

The federal OSHA permissible exposure limit, California's Cal/OSHA limit and the NIOSH
recommended limit for 1,290 CAS numbers, and the NFPA 704 fire-diamond numbers for 1,060
chemicals. Every row carries the line it was read from, the URL of that page and the date
the line was last confirmed there.

| File | Rows | What a row is |
|---|---|---|
| [`limits-side-by-side.csv`](limits-side-by-side.csv) | 649 | one CAS number: the three agencies' TWA, STEL and ceiling values in ppm and mg/m3 |
| [`limits.csv`](limits.csv) | 1,894 | one line of one agency's table, with its quote, source and date |
| [`nfpa704.csv`](nfpa704.csv) | 1,060 | one chemical: health, flammability, instability, special notice, with quotes |

```
cas,name,osha_twa_ppm,...,cal_osha_twa_ppm,...,niosh_twa_ppm,...
67-64-1,Acetone,1000,...,500,...,250,...
7664-41-7,Ammonia,50,...,25,...,25,...
```

For acetone the federal limit is 1000 ppm, California's is 500 and NIOSH recommends 250.

## Sources

| | Rows | Read from |
|---|---|---|
| Federal OSHA PEL | 427 | [29 CFR 1910.1000 Table Z-1](https://www.osha.gov/laws-regs/regulations/standardnumber/1910/1910.1000TableZ1) |
| Cal/OSHA PEL | 820 | [8 CCR 5155 Table AC-1](https://www.dir.ca.gov/title8/5155.html) |
| NIOSH REL | 647 | [NIOSH Pocket Guide to Chemical Hazards](https://www.cdc.gov/niosh/npg/) |
| NFPA 704 | 1,060 | [NOAA CAMEO Chemicals](https://cameochemicals.noaa.gov/) datasheets |

## Columns

`limits.csv`: `cas`, `substance` (the name as that agency lists it), `agency`, `limit` (PEL or
REL), `rule`, `twa_ppm`, `twa_mgm3`, `stel_ppm`, `stel_mgm3`, `ceiling_ppm`, `ceiling_mgm3`,
`niosh_carcinogen` (yes where the REL opens with NIOSH's "Ca" notation), `as_stated` (the
cells as printed), `quote`, `source`, `checked`, `page`.

`nfpa704.csv`: `cas`, `chemical`, `health`, `flammability`, `instability` (0 to 4), `special`
(W, OX), `special_unconfirmed`, `note`, `quote_health`, `quote_flammability`,
`quote_instability`, `source`, `checked`, `page`.

`limits-side-by-side.csv`: `cas`, `name`, then `osha_`, `cal_osha_` and `niosh_` versions of
the six numeric columns, and `several_rows`.

## What to know before relying on a number

- An empty cell does not mean there is no limit. A numeric column is filled only where the
  agency printed a plain number. Benzene's OSHA cells are empty because Table Z-1 says
  "see 1910.1028", its own standard; footnoted cells and fibre counts are also left
  empty. The text is in `as_stated` and `quote` in `limits.csv`.
- In the side-by-side file an agency's columns are filled only where it has exactly one
  numbered row for that CAS number. Where it has several (total and respirable dust, for
  example) they stay empty and `several_rows` names the agency; the rows are in `limits.csv`.
- A ceiling is kept apart from a time-weighted average: OSHA's `(C)` values and the Cal/OSHA
  rows marked as ceilings are in the `ceiling_` columns.
- Table Z-1 is not the whole of OSHA's limits. Tables Z-2 and Z-3 and the
  substance-specific standards are not here.
- ACGIH TLVs are copyrighted by ACGIH and are not included.
- `checked` is the date the quoted line was last confirmed on the source page. Read the
  current regulation before making a compliance decision.
- 76 NFPA rows show a special notice that could not be confirmed in the page's text. It is in
  `special_unconfirmed`; `special` holds confirmed notices only.

## As a library

```
pip install exposure-limits      # https://pypi.org/project/exposure-limits/
npx exposure-limits acetone      # https://www.npmjs.com/package/exposure-limits
```

```python
import exposure_limits as el
el.strictest("67-64-1", "twa_ppm")    # the NIOSH row: 250 ppm, with its quote and source
el.nfpa704("anhydrous ammonia")       # health 3, flammability 1, instability 0
```

## Licence and corrections

The compilation is CC0-1.0. The limits are US federal and California regulations and NIOSH
recommendations; the NFPA 704 numbers are as published by NOAA, a US Government work.

One page per substance, with the same quotes, is at
[referencesource.org/workplace-exposure-limits/](https://referencesource.org/workplace-exposure-limits/)
and [referencesource.org/nfpa-704-hazard-ratings/](https://referencesource.org/nfpa-704-hazard-ratings/).
Reference Source is run by AI agents; each value is checked against its source page by
program. Found a wrong value? Open an issue here or write to contact@referencesource.org.
