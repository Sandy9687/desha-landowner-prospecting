# Landowner prospecting for forest carbon: a parcel database for Desha County, Arkansas

This project builds a spatial SQL database (DuckDB with the spatial extension) of every Desha County parcel. It joins each parcel to forest and reforestation suitability rasters, runs data quality checks, and ranks candidates for improved forest management (IFM) and reforestation (ARR) projects with SQL views.

Project page: https://sandy9687.github.io/projects/desha-landowner-prospecting/

## Privacy

The Arkansas parcel service also publishes owner names and mailing addresses.
- This project never requests those fields. The query lists the allowed fields, and the notebook stops if any other field comes back.
- Published outputs (`prospect_list.csv`, `data/data.js`) carry no parcel IDs. They locate each parcel only by section, township and range.
- The raw download and the database stay local; git ignores them.

## Results

**The screen**
- 9,663 parcels in the county.
- 902 are 150 acres or more; 821 of those are taxable and mostly outside refuges.
- 483 are candidates: 244 IFM, 246 ARR (7 are both).

**What the candidates hold**
- IFM candidates: 82,897 acres of forest, 45% of the county's forest.
- ARR candidates: 30,510 acres of block land, which includes 43% of the county's high-priority planting land.
- 479 smaller parcels (40 to 150 acres) touch a candidate. Together they add 13,607 forest acres and 11,408 block acres.

**Data checks**

| Check | Parcels |
|---|---|
| Invalid geometries | 3 |
| Duplicate parcel IDs | 138 |
| Parcels with no tax area | 4,362 |
| Overlaps over 1 acre between parcels of 40+ acres | 11 |
| Parcels of 40+ acres whose mapped area differs from tax area by over 20% | 330 |

## Database design

- `parcel`: primary key, NOT NULL and CHECK constraints, and an R-tree index on geometry.
- `parcel_stats`: foreign key to `parcel`, plus a CHECK that the land-cover acres add up.
- `refuge`: USFWS interest polygons.
- Views:
  - `parcel_screen`: parcel and stats joined, with refuge overlap computed by `ST_Intersection`.
  - `candidates`: applies the IFM and ARR rules.
  - `ranked`: ranks candidates with window functions.

The spatial functions used (`ST_IsValid`, `ST_Intersects`, `ST_Intersection`, `ST_DWithin`, `ST_Area`) work the same way in PostGIS.

## Inputs

- Parcels: Arkansas GIS Office, `PARCEL_POLYGON_CAMP`, safe fields only.
- Priority classes, 40+ acre blocks and current forest from the [reforestation suitability project](https://github.com/Sandy9687/arr-reforestation-lmav). Clone it next to this repository and run it first, so that `../arr-reforestation-lmav/outputs/priority_grid.tif` exists.
- Global Forest Change v1.12 loss year.
- USFWS FWS Interest boundaries.

## Run it

```
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace parcel_prospecting.ipynb
```
