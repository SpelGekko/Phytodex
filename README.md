<img src="docs/phytodex-mark.svg" width="56" height="56" alt="Phytodex logo">

# e-Phy, cleaned: the French pesticide register as clean, documented tables

A weekly, cleaned copy of the [ANSES e-Phy open data](https://www.data.gouv.fr/datasets/575e9fac88ee38072a640390),
the French catalogue of plant protection products, fertilisers, adjuvants and their authorised uses.
It is the free dataset of [Phytodex](https://phytodex.eu).

> **En français.** Une copie nettoyée et documentée des données ouvertes e-Phy de l’ANSES, mise à
> jour chaque semaine : identifiants stables, historique des changements, dictionnaire de
> données complet, en CSV et Parquet. Gratuite, sous Licence Ouverte Etalab 2.0.

What this adds to the official CSV files:

- **Stable IDs.** Every product is `fr:<authorisation number>`. Every use gets a deterministic
  `use_id`, and parallel trade permits are linked to their French reference product.
- **A data dictionary.** Every field has an English name, its original French column, a type, a unit
  and a definition, published as [Markdown](docs/data_dictionary.md) and [JSON Schema](docs/schema.json).
- **Typed, tidy tables.** Dates are ISO, numbers are numbers, and coded values are English codes.
  Active substances are split into their own table with CAS numbers.
- **History.** A weekly [change log](CHANGELOG.md) with field-level changes in `data/changes.csv`.
  Withdrawn uses that e-Phy drops are kept until their end-of-use date has passed.
- **Parquet** as well as UTF-8 CSV.

> **Not an official source.** Phytodex is not affiliated with ANSES. Only the official ANSES
> authorisation decisions are legally binding. Check [ephy.anses.fr](https://ephy.anses.fr) before relying on a dose, a date or a
> buffer zone. Every row carries the date of the e-Phy export it came from, and
> [`data/manifest.json`](data/manifest.json) records the archive URL and SHA-256 hash.

## Phytodex API

This dataset is free and stays free. [Phytodex](https://phytodex.eu) is building a paid API on top
of it: the same clean tables for France, then the Netherlands and Spain, with a weekly change feed
and EPPO codes for crops and targets. If you need that,
[join the waitlist on phytodex.eu](https://phytodex.eu/?lang=en#waitlist) and tell us what you need.

## Tables

| File | One row per | Rows (export of 2026-12-09) |
|---|---|---|
| `products` | product, authorised or withdrawn | 15,198 |
| `product_substances` | product × active substance | 22,245 |
| `uses` | use (product × crop × treatment × target × conditions) | 81,925 |
| `parallel_permits` | parallel trade permit | 2,079 |
| `parallel_permit_origins` | permit × imported foreign product | 2,769 |
| `product_hazard_statements` | product × H/EUH statement | 9,543 |
| `product_conditions` | product × condition of use | 30,069 |
| `fertiliser_uses` | use of a fertiliser, growing medium or mixed product | 6,066 |
| `fertiliser_components` | fertiliser × declared or claimed component | 5,740 |
| `changes` | weekly change to one field of one record | cumulative |

CSV files are in [`data/`](data). Parquet files, with the same columns and proper types, are attached
to each weekly [release](../../releases). Field definitions are in the
[data dictionary](docs/data_dictionary.md).

### Quick start

```python
import duckdb
duckdb.sql("""
    SELECT p.trade_name, u.crop, u.target_pest, u.max_dose, u.dose_unit, u.pre_harvest_interval_days
    FROM 'products.parquet' p JOIN 'uses.parquet' u USING (product_id)
    WHERE u.usable AND u.crop = 'Vigne' AND u.target_pest = 'Mildiou(s)'
""")
```

## How the IDs work

- **`product_id`** is `fr:` + the authorisation number (AMM). Tank mixes list two numbers in e-Phy
  (`2190686/2161101`, `2090092 + 2110144`, `2060088 - 2100111`); these become `fr:2190686+2161101`.
- **`use_id`** is a hash of the product, the usage label, the decision date and every condition
  (dose, unit, BBCH stages, harvest interval, number of applications, buffer zones, condition text).
  The status and end dates are not hashed, so a withdrawn use keeps its ID. A change of dose
  gives a new ID, and the change log shows it as one use removed and one added.
  e-Phy's own `(product, usage label)` pair is not unique: 6,761 pairs appear more than once with
  different conditions.
- **Fertiliser uses** get a `use_id` of the form `fr-fuse:` + a hash of every field except the status.
- **`usage_code`** is e-Phy's own 8-digit code for a usage label (crop × treatment × target), from
  the file of authorised uses. It identifies the usage, not the product's use of it, and it is
  missing for labels no authorised product uses any more (4.5% of rows).

## Cleaning notes

These are the data-quality issues found in the export of 2026-12-09 and how they are handled.

- **Encoding.** The UTF-8 archive is used. The Windows-1252 archive is lossy: it replaces `αβ`, `≤`
  and `‟` with `?`. It is still read each week to cross-check record counts.
- **Stray control characters.** Some UTF-8 text contains C1 control characters from an upstream
  double-encoding (e.g. `puits,\x85en`). These are mapped back through Windows-1252 (`…`), and
  undefined ones are dropped.
- **Duplicates.** Active substances listed twice in one product, 4 exact duplicate rows in the
  conditions file, and 11 fertiliser-use rows that differ only in spacing are removed.
- **Odd values.** One AMM has a leading space. Seven products give `N/A` as their reference
  product. Seventeen parallel permits have no reference number. Reference fields can list
  several products (`2140139 | 2120193`).
- **CAS numbers.** These are looked up in e-Phy's substances file by English name, then by French
  variant. About 81% of substance rows get one; e-Phy itself has no CAS number for many old
  substances.
- **Not in the open data.** The website shows two things per use that the CSV export lacks: the
  safety distance for residents and bystanders, and whether the crop is attractive to bees in
  flower (arrêté du 20/11/2021). They are not in these tables.
- **Typos kept in the source names** are documented in the dictionary (`tade cultural max (BBCH)`).

## Validation

Each build fails, and nothing is published, when any of the following happens:

- A source column is missing, or a coded field has an unknown value.
- A date or number cannot be parsed.
- A row count differs from the source files, or the Windows-1252 archive has different counts.
- A key is duplicated, a required field is empty, or a row points at an unknown product.
- An export is older than the one already published.

New, unused source columns produce a warning in the manifest.

Each build also compares a random sample of 20 authorised plant protection products with their
pages on ephy.anses.fr; see [`validation/web_check.md`](validation/web_check.md). It checks the
authorisation number, status, first authorisation date, holder and substance concentrations. For
every authorised use it checks the dose and unit, number of applications, BBCH stages, harvest
interval, the three buffer zones, the interval between applications and the usage code. For the
export of 2026-12-09, all 20 products match: 167 uses and about 1,900 values. A difference there
does not block publishing, because the website can be up to a week ahead of the export.
[`validation/hand_check.md`](validation/hand_check.md) lists the same sample for checking by hand.

## Updates

e-Phy publishes a new export every Tuesday night. This repository is updated every Wednesday:
the tables in [`data/`](data), the [changelog](CHANGELOG.md), `data/changes.csv` and a new
[release](../../releases) with Parquet files. A week where nothing changed in e-Phy produces no commit.

## Licence

The data is derived from ANSES e-Phy open data and published under the same
[Licence Ouverte / Etalab 2.0](https://www.etalab.gouv.fr/licence-ouverte-open-licence/). Reuse it
freely, including commercially, and credit "ANSES – e-Phy, cleaned by Phytodex". See [LICENSE](LICENSE).
