# General Description
In the course of the ICEDIG project, a dataset of herbarium specimens was assembled from 9 different European collection holding institutes for a total of 1.800 specimens (Dillen et al. 2019). Images of these specimens along with metadata according to the Darwin Core data standard were published to [Zenodo](https://zenodo.org/communities/icedigtest). A subset of 250 specimens was annotated manually to indicate the location of labels and other features such as colorcharts within the specimen image. These annotations were made available as color-coded PNG derivatives of the original images.

Later, the same dataset was processed through Google Cloud Vision (GCV) to segment out text lines and trancribe the text using either OCR or handwriting recognition algorithms built into the GCV API at the time. On the same subset of 250 specimens that was annotated earlier, manual validation of the GCV results was performed per text line. This included the creation of a gold standard for the textual content of the specimen by the validator insofar that was possible (some handwritten text may be ambiguous or impossible to transcribe).

During validation, repetitive and trivial elements such as numbers on rulers or brand info on colorcharts were ignored. These have GCV output data (which has a high likelitude of being correct), but no Gold Standard equivalent. Also, validation was performed per text line, whereas GCV defined bounding boxes at a finer scale than these.

To help train algorithms that recognize data entities within the transcribed text, the text lines were annotated with 6 different entities based on the Darwin Core data that was available. Fuzzy matching of selected Darwin Core property values with character length greater than 1 was performed into each text line of the Gold Standard. The mapping was done as such:

`location = c("locality","county","country","verbatimLocality","stateProvince","higherGeography","municipality")`

`date = c("year","verbatimEventDate")`

`taxon = c("genus","specificEpithet","scientificName","infraspecificEpithet","scientificNameAuthorship")`

`person= c("recordedBy","identifiedBy")`

`barcode = c("catalogNumber","otherCatalogNumbers")`

`typestatus = c("typeStatus")`

# Metadata of the .json file

https://github.com/matdillen/sdr-datasets/tree/main/herbarium

(Note that empty fields are omitted from the JSON)

The JSON file has entries for each of the 250 specimens identified through the specimen's `catalogNumber`. Each entry has a `goldstandard` and `gcvoutput` section. The former lists the annotated Gold Standard data, the latter the raw output of GCV which is often at a finer scale.

| goldstandard | description |
|-----------------------|------|
|gcv | raw text line transcription by GCV |
|gold | gold standard as approximated by manual validators |
|ignored | checked (with x) if this line was ignored for validation |
|unint | checked (with x) if this line was considered to be unintelligible |
|comment | free text comments by the validators |
|id | numeric id for the line in the gold standard |
|bb | bounding box for the gold standard (or ignored) line |
|ht | whether the line was typed (t), handwritten (h) or a combination of both (ht). for the latter category, (th) may also be used erroneously. |
|score | line accuracy score of 0, 0.5 or 1. 0,5 may occur as well. |
|note | Darwin Core terms (&#124;-separated) whose GBIF-published values were positively matched in the text line |
|location | positive presence of this entity is indicated with the value of the recognized Darwin Core term |
|data| positive presence of this entity is indicated with the value of the recognized Darwin Core term |
|taxon| positive presence of this entity is indicated with the value of the recognized Darwin Core term |
|barcode| positive presence of this entity is indicated with the value of the recognized Darwin Core term |
|person| positive presence of this entity is indicated with the value of the recognized Darwin Core term |
|typestatus| positive presence of this entity is indicated with the value of the recognized Darwin Core term |

| gcvoutput| description |
|-----------------------|------|
|raw | raw output of GCV, separated by bounding box segmentation |
|id | numeric id for the bounding box as provided by GCV |
|bb | bounding box coordinates |
|char | number of characters in the raw output for the bounding box |

# References

Dillen M, Groom Q, Chagnoux S, Güntsch A, Hardisty A, Haston E, Livermore L, Runnel V, Schulman L, Willemse L, Wu Z, Phillips S (2019) A benchmark dataset of herbarium specimen images with label data. Biodiversity Data Journal 7: e31817. https://doi.org/10.3897/BDJ.7.e31817