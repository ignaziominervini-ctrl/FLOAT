# Boxes

One file per site, `<SITE>_box.csv`, written by the FLOAT form (tab BOX): where the material of
the site is kept, one row per bag or per item in a box. Columns: `box`, `% full` (how full),
`location` (where the box is), `bag`, `ID item`, `description`.

An Excel file `<SITE>_box.xlsx` with the same columns in its first sheet is read too; it is
never modified: at the first change saved in the tab BOX the form writes the CSV next to it.
