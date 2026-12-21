# AnthracoForm

The form for charcoal determinations, in two regional versions (reference taxa of the
Indus plain and Thar, or of the Eastern Mediterranean). The FLOAT form finds them here
(`_AF/AnthracoForm_<region>/`) and opens them from the tab DETERMINATIONS on the file of the
site, `<SITE>/<SITE>_determinations.csv`. There, the number of the sample (*id samp.*) is looked up in
`<SITE>_samplings.csv`: trench, SU and context of a fragment are those of its sample, and are not typed again.

AnthracoForm is published on its own, with its documentation (data dictionary, user guide,
laboratory protocol): https://doi.org/10.5281/zenodo.20487673. The copies here are Saharo-Sindian
v1.16 and Eastern-Mediterranean v0.17: AnthracoForm v1.15 / v0.16 (https://doi.org/10.5281/zenodo.25489891)
with the map of the taxon and the data folder, which the version published on its own does not have.
Every record is saved with the protocol in use (last column of the CSV, `protocol`; 225 columns);
the FLOAT form reads the file by column name. Replace the copies with newer versions when they come out
(the newest file of each folder is used).
