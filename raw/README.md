# Raw data

Original files for the project "Airbnb in Milan around the 2026 Winter Olympics".
These files are never edited. All changes are made by scripts, on separate working copies.

## Files

| File | Source | Version | Content | Used for | Licence |
|---|---|---|---|---|---|
| `listings.csv.gz` | [Inside Airbnb](https://insideairbnb.com/get-the-data/), Milan | Snapshot of 19 September 2026 | 25,338 listings, 90 columns | Q1, Q2, Q3 | CC BY 4.0 |
| `reviews.csv.gz` | [Inside Airbnb](https://insideairbnb.com/get-the-data/), Milan | Snapshot of 19 September 2026 | 1,171,528 reviews, 6 columns, from 20 December 2010 to 21 September 2026 | Q1 | CC BY 4.0 |
| `ds964_nil_wm.geojson` | [Comune di Milano open data](https://dati.comune.milano.it/), dataset ds964, "Nuclei d'Identità Locale (NIL) VIGENTI - PGT 2030" | Updated 2 December 2021 | Borders of the 88 neighbourhoods (NIL) | Q1, Q2 | CC BY 4.0 |
| `[ds27 FILE NAME]` | [Comune di Milano open data](https://dati.comune.milano.it/), dataset ds27, "Popolazione: residenti per cittadinanza e quartiere (1999-2025)" | Updated 31 March 2026 | Residents by neighbourhood on 31 December of each year | Q2 | CC BY 4.0 |

Downloaded on: [DATE]

## How the files connect

- `listing_id` in the reviews matches `id` in the listings.
- Each listing gets its current neighbourhood from its coordinates and the ds964 borders.
- ds964 and ds27 use the same neighbourhood numbers (NIL).

## Known problems in the original files

- **Listings:** the `neighbourhood` column is empty. It is one of 13 empty columns.
- **Listings:** 12,766 listings have an old neighbourhood name that is not on the current city list.
- **Listings:** 3,684 prices are missing. The other 21,654 are saved as text with a $.
- **Listings:** the snapshot is dated 19 September 2026, but the rows were collected on 20 and 21 September.
- **Reviews:** 1,370 review ids appear on more than one listing, which adds 3,637 extra rows.
- **Reviews:** listings that closed before the snapshot are missing, together with their reviews.
- **Population:** Parco Sempione (NIL 8) has no row in ds27. It is treated as missing, not as zero.

The cleaning report explains how each problem was handled.

## Personal data

The Inside Airbnb files contain host names, reviewer names and review texts.
They are not needed to answer the research questions and are not shown in the results.
