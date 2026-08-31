# Vehicle applicability coverage — FAPI

Coverage measurement of the FAPI applicability database, taken on **31 August 2026**.
Applicability is the recorded link between a part number and the vehicles it fits.
This repository publishes **how much of that data exists**, broken down by vehicle kind and by
make. It does not contain the applicability links themselves.

The numbers come from a full count, not an estimate.

## Headline figures

| Metric | Value |
|---|---|
| Applicability records, total | **678,968,446** |
| Of them, part → vehicle links | **661,085,279** |
| Vehicle modifications in the database | **167,326** |
| Modifications with applicability | **160,627 — 96%** |

The unit of applicability is the **modification** (`320d, 2.0, 120 kW, saloon, 2005–2010`), not the
model. A part number is linked to a modification, which is why a diesel and a petrol car of the same
model year resolve to different parts.

## Coverage by vehicle kind

| Vehicle kind | Makes with applicability | Modifications | With applicability | Applicability records | File |
|---|---:|---:|---:|---:|---|
| Passenger car | 534 | 70,858 | 70,434 — 99% | 428,741,992 | [passenger-car.csv](data/passenger-car.csv) |
| Commercial vehicle | 117 | 55,668 | 52,068 — 94% | 134,560,091 | [commercial-vehicle.csv](data/commercial-vehicle.csv) |
| Light commercial | 218 | 15,099 | 15,028 — 100% | 86,877,010 | [light-commercial.csv](data/light-commercial.csv) |
| Bus | 89 | 6,038 | 5,842 — 97% | 4,586,846 | [bus.csv](data/bus.csv) |
| Motorcycle | 191 | 12,385 | 10,810 — 87% | 2,920,711 | [motorcycle.csv](data/motorcycle.csv) |
| Tractor | 74 | 2,964 | 2,938 — 99% | 740,740 | [tractor.csv](data/tractor.csv) |
| Electric passenger car | 264 | 2,142 | 1,985 — 93% | 1,867,964 | [e-passenger-car.csv](data/e-passenger-car.csv) |
| Electric light commercial | 110 | 689 | 632 — 92% | 723,065 | [e-light-commercial.csv](data/e-light-commercial.csv) |
| Electric commercial vehicle | 18 | 467 | 367 — 79% | 53,922 | [e-commercial-vehicle.csv](data/e-commercial-vehicle.csv) |
| Electric bus | 28 | 170 | 165 — 97% | 6,181 | [e-bus.csv](data/e-bus.csv) |
| Electric motorcycle | 65 | 846 | 358 — 42% | 6,757 | [e-motorcycle.csv](data/e-motorcycle.csv) |

Passenger cars and light commercial vehicles are close to complete. The youngest segments —
electric motorcycles at 42%, electric commercial vehicles at 79% — are partial, and this is stated
here rather than discovered after a purchase.

## Links to units other than a vehicle

Some parts, mostly in the commercial-vehicle segment, are linked to an assembly instead of a whole
modification. Those links are counted separately.

| Link target | Targets | Applicability records | File |
|---|---:|---:|---|
| Engine | 37,424 | 14,720,434 | [engine.csv](data/engine.csv) |
| Axle | 7,095 | 1,720,960 | [axle.csv](data/axle.csv) |
| CV manufacturer id | 65,782 | 1,441,773 | [cv-producer-id.csv](data/cv-producer-id.csv) |

## Files

One CSV per vehicle kind in [`data/`](data/), plus [`summary.csv`](data/summary.csv) with one row per
kind. UTF-8, comma-separated, header on the first line.

| Column | Meaning |
|---|---|
| `make_name` | Make, as spelled in the catalogue |
| `modifications_total` | Modifications of that make in the database |
| `modifications_linked` | Of them, modifications carrying at least one applicability record |
| `applicability_records` | Number of applicability records |

In `engine.csv`, `axle.csv` and `cv-producer-id.csv` the second column is `targets_linked` — engines,
axles or manufacturer ids carrying applicability — and there is no modification count.

Makes with `applicability_records = 0` are kept on purpose: they answer "is this make in the database
at all", which is a different question from "is it covered".

## How to read the numbers

- **A missing link means "no record", not "the part does not fit".** A part may physically fit a
  vehicle the database does not link it to. On a product card, stating what is recorded is the
  honest option.
- **Coverage is measured against modifications present in the database.** A make absent from the
  database is absent from these files too.
- **The measurement is dated.** The database grows; a later snapshot will be published here with its
  own date.

## The product

The applicability data itself is a commercial product by FAPI: a list of vehicles per part number,
with fitment conditions, delivered as a marketplace-ready export, Excel, or SQL.

- Coverage write-up, in Russian: **https://iisis.ru/baza-primenimosti-avtozapchastej**
- Product page with pricing, in Russian: **https://fapi.iisis.ru/baza-primenimosti-avtozapchastej**
- Contact: `fapi@iisis.ru`

Tell us the makes and brands you carry, and we will check coverage against them before you buy.
