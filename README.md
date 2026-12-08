# Mexico real-estate listings, portal C (January–April 2026): aggregates and data dictionary

347,860 listings from a real-estate portal operating in Mexico, most of them for sale, collected January 20 to April 3, 2026, in one table with INEGI municipality codes and quality flags. This repository is a free trailer of that table: listing counts by state, operation and property type, a coverage map in 0.1° cells and the data dictionary; the sample rows are on Kaggle and Hugging Face.

This is not a list of current offers: it is an archive of what the portal showed when each listing was collected.

**Full dataset:** 347,860 rows in 40 columns; CSV and Parquet, with README and data dictionary. Full file: see [noctivel.com/en/datos/](https://noctivel.com/en/datos/?utm_source=github&utm_medium=dataset&utm_campaign=mexico-real-estate-portal-c-listings-sample) or write to contacto@noctivel.com

## What is in this repository

| File | What it is |
|---|---|
| Sample rows | On [Kaggle](https://www.kaggle.com/datasets/noctivel/mexico-real-estate-portal-c-listings-sample) and [Hugging Face](https://huggingface.co/datasets/noctivel-data/mexico-real-estate-portal-c-listings-sample); this repository carries no rows |
| `aggregates/listings_by_state_and_operation.csv` | Listings per state (with INEGI state keys) and operation, counted on the full file; listings with no stated operation have their own lines |
| `aggregates/listings_by_state_and_type.csv` | Listings per state (with INEGI state keys) and property type, counted on the full file |
| `aggregates/coverage_cells_0_1_degree.csv` | One row per 0.1° cell with 25 listings or more, named by its centre: a size class for all listings, for sale and for rent (classes 1 to 9 start at 25, 50, 100, 250, 500, 1,000, 2,500, 5,000, 10,000 listings; 0 means fewer than 25). Listings offered for both, or with no stated operation, count only in the total. No counts, prices or exact coordinates; listings without usable coordinates and cells that are almost a single point are left out |
| `data_dictionary.csv` | Each column: type, meaning and share of rows of the full file with a value |
| `LICENSE.txt`, `CHANGELOG.md`, `manifest.sha256` | License, version history and file checksums |

## Coverage of the full file

- 347,860 listings: 248,025 for sale, 43,075 for rent, 2,409 for both and 54,351 with no stated operation, collected January 20 to April 3, 2026.
- Municipality on 99.9% of rows and neighborhood on 96.0%, from each listing's location text.
- Each row has the operation, property type, asking price and currency, state, municipality, neighborhood and coordinates, bedrooms, bathrooms, parking spaces, built and land area, construction year and the collection timestamps.

## What Noctivel adds

- A short common vocabulary for property type, and the operation read from each listing's title or description.
- State names written as the 32 federal entities and the municipality with its official (INEGI) code.
- Municipality names and codes: Consejo Nacional de Población (CONAPO), 2020 municipal marginalization index, published on datos.gob.mx under the Creative Commons Attribution 4.0 licence (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). Only the names and codes were used, unchanged. Matching each record to a municipality is Noctivel's work, not CONAPO's, and CONAPO does not endorse this product.
- Quality flags for prices, operation, type, areas, rooms, construction year and coordinates, and for repeated content; rows are flagged, not removed.
- Its own row identifier; no contact columns and no free text in this edition.

## Provenance

Listings from the website of a real-estate portal operating in Mexico (result lists and each listing's page), collected from January 20, 2026 to April 3, 2026 by Noctivel, automatically and without the portal's participation. The reads from February 2026 on were made without an account or login, with our own software. Of the 186,202 rows last read in January only this is confirmed: Noctivel collected them on those dates. Noctivel has no licence or agreement with the source, and the source does not endorse this product. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source.

Full provenance, including the source's name and how the data was collected, is in the data sheet, available on request at contacto@noctivel.com

## Limits

- Asking prices published on the portal, not the prices at which properties sold or rented; not a property valuation. All prices are recorded in MXN, also where a page named no currency, so a misread US-dollar price cannot be told apart. 8,475 rows have no price.
- It is what the portal showed to our software, not the market or a census. Coverage by state is very uneven: Mexico City, the State of Mexico, Nuevo León, Querétaro and Yucatán hold more than half of the rows.
- No publication date: how long a listing had been up, or whether it was still available, is not known.
- The operation is empty on 54,351 rows (15.6%): do not assume they are sales. 1,612 rows say rent with a sale-like price (flagged).
- The property type comes from the title where it names one (315,626 rows) and otherwise from the label our software recorded (31,997 rows), which is less reliable.
- 186,202 rows last read in January (53.5%) carry no bedrooms, bathrooms, built area or land area: those fields were not read (flag_basic_record).
- Coordinates are present on 61.0% of rows and are not verified; 41,838 rows share their point with 9 or more others and 15 fall outside Mexico.
- Incomplete fields (share of rows with a value): parking 64.6%, construction year 41.9%, built area 41.4%, bathrooms 35.8%, bedrooms 32.6%, land area 26.4%.
- Values are as published: implausible prices, areas and rooms occur. They are flagged, not corrected; filter on the flag columns before computing averages.
- The exception: in 81 rows of the full file the price field held 10 or more digits, which is not a credible price; it was left empty and marked in flag_price_removed.
- 4,683 rows repeat the content of an earlier one; they are flagged, not removed.
- One source: listings also published on other sites are not matched or removed.
- A fixed-date file, collected January 20 to April 3, 2026: there are no later deliveries and no price history.

## License

Noctivel grants you a free, non-exclusive license to download these files and use them to evaluate the data, including in internal analyses and tests. You may not resell or redistribute them, in whole or in part. If you publish results computed from them, cite Noctivel. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source. The full file is sold under Noctivel's standard license: https://noctivel.com/en/terminos/

## Citation

Noctivel (2026). Mexico real-estate listings, portal C: aggregates and data dictionary. Version v2026.12.
