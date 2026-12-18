# FLOAT — the form

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**A single-file, offline form for archaeobotanical field and laboratory data — the form of FLOAT, the *Field and Laboratory Offline Archaeobotany Toolkit*.**

`FLOAT.html` is a self-contained HTML application. It runs in the browser with no installation
and no internet connection, on a laptop or a tablet, and writes one folder per site with
CSV files designed to be analysis-ready in R. It also keeps the database tables that QGIS
reads up to date.

## Features

- **One bar of tabs**, from left to right in the order of the work: home; site; FIELD: current vegetation,
  sample, flotation; LAB: metrics, C14, sub-sample, scheduler, determinations, status, box; map
- **Home**: what is loaded (sites, SU, samples, determinations) and a cross filter on all the sites of
  the database: *Where + Taxon 1 + Taxon 2 − Period − Who* (and the kind of remain). Every list shows
  only what goes with the other choices. The answer is a few sentences, a table and a map (with two
  taxa, one colour each). Read only
- **Map of a taxon**, offline, from the same tables that QGIS reads: sites, stratigraphic units,
  present vegetation. It follows the tables by itself. *Export*: PNG, GeoJSON or CSV one file at a
  time, or everything in a folder of `_exports/` (map with title and legend, places and finds with
  coordinates, a README), ready to be dragged into QGIS
- **Samples**: trench, SU, context, type (VOL, HC, DS, STR, C14, AC), volume, dates, operators;
  trenches and SU already in the database are proposed, and a new SU is flagged
- **Metrics**: weights, volumes and numbers of fragments per fraction, heavy and light
  fraction, with the totals. When another bag of a sample already measured arrives, *Add a
  bag* adds its measures to the record cell by cell and writes in the note what was added
- **Radiocarbon dates** with one convention for the calibrated range
- **Sub-sampling** of rich cells on a grid: the squares are taken in a random order that can
  be reproduced from a seed, up to a threshold fixed before counting
- **Scheduler**: tells from which cell the next fragment is drawn, in proportion to the cells
  and with a minimum per cell; every fragment drawn is written to a file
- **Status**: one row per sample, what has been done and what was found; every column can be
  filtered (e.g. the HC samples still to determine). For a bag of hand-collected charcoal (HC),
  *hc left* says whether fragments nobody has looked at are still in the bag (Y / N). A finished
  cell can be locked (green frame): cells are selected one by one, with Ctrl or Shift, or by
  dragging, and locked together; a locked cell is not changed by a tap. Undo and redo (Ctrl+Z, Ctrl+Y)
- **Box**: the inventory of the boxes of the site, one row per bag or per item (box, where
  it is, how full, bag, item, description); when a box moves, its other rows follow
- **Database**: there is no tab for it. A new trench, SU, context or vegetation point is added
  at the end of its table as soon as the record is saved; existing rows are never changed and
  each table is copied once a day before it is written. A new site is added with one button
  under its card (its row is written once: check name and coordinates first). Rows that do not
  come from the form (a file changed outside it) wait in the tab SITE too, with a button
- **Determinations**: reads the file written by AnthracoForm in the folder of the site and
  computes the tables of finds by site, trench, SU and context. While the site is open, every
  record saved in AnthracoForm updates those tables within a few seconds, if the totals match;
  the map, HOME and *hc seen* of STATUS follow. Determinations of another site are refused, and
  a file that would take fragments away from the tables waits for a confirmation
- Lists that can be sorted by any column and filtered column by column (a button in the title of each column:
  text contained, or values to tick)
- Required fields, a copy of every table as CSV or Excel on request

## Requirements

- **Chrome or Edge** on a computer (version 86 or later): they open the data folder and
  write into it directly
- Other browsers and tablets: *Work in this browser* keeps the data in the browser; *Export
  CSV* and *Import CSV / Excel* move them to and from the folder

## Getting started

1. Download the repository (*Code → Download ZIP*) and unzip it where you keep your data.
   The unzipped folder is your **data folder**: it already holds the empty database
   (`_DB_data/`), the QGIS project (`_DB_QGIS/`), AnthracoForm (`_AF/`) and a folder for the
   inventory of the boxes (`box/`). Rename it as you like.
2. Open `FLOAT/FLOAT.html` in Chrome or Edge and choose the data folder once (the
   browser remembers it).
3. SITE → write the code of a new site and fill in its card. The site gets its own folder.
4. SAMPLE, and so on. Each tab writes one file in the folder of the site.
5. Under the card of the new site, *Add these rows to the database* (once per site). From
   then on its trenches, SU and contexts enter the database as you save the samples.
   DETERMINATIONS opens AnthracoForm on the file of the site; from then on every record
   saved there updates the tables of finds.
6. HOME and MAP answer the first questions (where was a taxon found, in which period, by
   whom) and export what they show. For more, open `_DB_QGIS/FLOAT_QGIS.qgz` in QGIS (3.28
   or later) once the database has its first site: the sites, SU, contexts and finds are on
   the map. After new data: reopen the project.

## Files

One folder per site, one CSV file per tab (comma, UTF-8): `<SITE>_samplings`,
`<SITE>_metrics`, `<SITE>_radiocarbon`, `<SITE>_status`, `<SITE>_subsamples`,
`<SITE>_scheduler`, `<SITE>_curr_veg`, `<SITE>_site`. The columns are described in
[`docs/`](../docs). The database tables are Excel files in `_DB_data/`. The inventory of
the boxes, `<SITE>_box`, is kept in a folder named `box` inside the data folder if there is
one, otherwise in the folder of the site.

## Settings

The lists (sample types, laboratories, fractions, thresholds, names of the operators) are at
the top of the script, in the block `CONFIG`. The whole program is in the HTML file.

## Author and license

Ignazio Minervini, CASEs Research Group, Universitat Pompeu Fabra. MIT: see [LICENSE](LICENSE).
