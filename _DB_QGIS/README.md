# QGIS project

`FLOAT_QGIS.qgz` reads the tables of `../_DB_data` (paths are relative: keep the two folders
side by side). Made with QGIS 3.44; opens with 3.28 or later.

| Group | Layers |
|---|---|
| FLOAT / id | sites, trenches, SU and contexts as points (from `lat` and `lon`; a context without coordinates takes those of its SU) |
| FLOAT / finds | the finds of each site, trench, SU and context, split into charcoal (`antraco`), seeds and fruits (`carpo`) and other remains |
| curr_veg | the points of current vegetation |
| Base maps | OpenStreetMap, OpenTopoMap, Esri Light Gray (online) |
| Excel tables | the nine tables as they are (no geometry): the data source of everything above |

**Open it once the database has its first site.** An Excel table with only its header row
cannot be read by QGIS (GDAL takes the header for a data row), so with the empty database
the point layers show as unavailable. They work as soon as the FLOAT form has written a row in
the table (a new site with the button under its card, in the tab SITE; a sample with its trench,
SU and context when it is saved; a record of determination for the finds; FIELD → VEGETATION
for `curr_veg`).

A site, trench, SU or context without coordinates is in the tables but not on the map.

**New data**: QGIS does not read the tables again by itself: reopen the project. (F5 redraws
the map, but in QGIS 3.34 it did not read the Excel files again.) For a quick look without
QGIS, the tabs HOME and MAP of the FLOAT form follow the tables by themselves and export
what they show as GeoJSON and CSV.
