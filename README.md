# FLOAT — Field and Laboratory Offline Archaeobotany Toolkit

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Archaeobotanical data from the sample to QGIS: one offline form, one folder per site, nothing typed twice.**

**FLOAT** stands for *Field and Laboratory Offline Archaeobotany Toolkit*. The name recalls flotation, the way charred wood and seeds are recovered from the sediment.

FLOAT is the toolkit we use to record archaeobotanical samples in the field and in the
laboratory and to see the results on a map. Each piece of information is written once, in
the form, and reaches the database tables and QGIS from there.

No installation, no server: the forms are HTML files that run in a web browser (Chrome or
Edge: they write directly into the data folder) and store data as R-ready CSV. QGIS reads
the database tables.

**This repository is a complete, empty data folder.** Download it (*Code → Download ZIP*),
unzip it, open `FLOAT/FLOAT.html` and choose the unzipped folder: everything else
is found by itself.

## From the sample to the map

| Step | Where | What is written |
|---|---|---|
| 1. Field | the FLOAT form, tabs FIELD | the site, points of current vegetation, the samples (trench, SU, context, type, volume), flotation |
| 2. Laboratory | the FLOAT form, tabs LAB | weights, volumes and counts per fraction; radiocarbon dates; sub-sampling and the order in which fragments are drawn; the state of each sample; the boxes where the material is kept |
| 3. Determinations | AnthracoForm, opened from the FLOAT form (tab DETERMINATIONS) | one row per charcoal fragment, in the folder of the site; trench, SU and context come from the sample |
| 4. Database | by itself | a new site is added with one button under its card; from then on what is saved in the form (a trench, a stratigraphic unit, a context, a point of vegetation) enters the database tables at once; the tables of finds follow the determinations, every time AnthracoForm saves a record |
| 5. Map and questions | the FLOAT form, tabs HOME and MAP; QGIS, `_DB_QGIS/FLOAT_QGIS.qgz` | HOME is a cross filter on all the sites of the database (where, one or two taxa, period, source): a few sentences, a table and a map. MAP shows where a taxon was found and follows the tables by itself. Both export what is on screen (PNG, GeoJSON, CSV) for QGIS or for a colleague. The QGIS project reads the same tables: reopen it to see what is new |

Nothing is typed twice: saving a record of determination updates the tables that the maps
and QGIS read. Two things wait for a confirmation, in the tab SITE, with a button (a dot on
the tab says that they are there): a new site, once, under its card, because its row is
written once and not changed afterwards; and rows that do not come from the form (a file of
a site changed outside it).

## Contents

| Folder | Content |
|---|---|
| [`FLOAT/`](FLOAT) | the form (`FLOAT.html`, one HTML file), its README, CHANGELOG and LICENSE |
| [`_DB_data/`](_DB_data) | the database: nine Excel tables with their columns and no rows |
| [`_DB_QGIS/`](_DB_QGIS) | the QGIS project that reads the database |
| [`_AF/`](_AF) | AnthracoForm, the form for charcoal determinations (two regional versions) |
| [`box/`](box) | the inventory of the boxes, one file per site (written by the FLOAT form, tab BOX) |
| [`docs/`](docs) | data dictionary: every file, every column, the controlled values |

The folders of the sites (`<SITE>/`, one CSV file per tab) are created by the FLOAT form in the
data folder when a site is added. Photographs of charcoal fragments can be kept there too, in
`<SITE>/photos/charcoals/`: AnthracoForm finds them by itself from section and ID in the name (`…_TRV_ID032_1.jpg`).

## Status

Pre-release (v0.9.1). Files, columns and forms are in English; every column is explained in
the data dictionary, [`docs/`](docs).
The form has not been tried on a tablet in the field yet. The form for seeds and fruits
is not part of this release.

## How to cite

Cite the version you used. A DOI is assigned by Zenodo to every release. AnthracoForm has its
own DOI: [10.5281/zenodo.20487673](https://doi.org/10.5281/zenodo.20487673).

## Authors

Ignazio Minervini, CASEs Research Group (Culture, Archaeology and Socio-Ecological
Dynamics), Universitat Pompeu Fabra, Barcelona.

## License

MIT. See [LICENSE](LICENSE).
