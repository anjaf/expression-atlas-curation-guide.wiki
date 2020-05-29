MAGE-TAB files include several fields, usually comments, that contain accessions to data in other primary archives. Here is an overview of all accession fields and what content is expected.

## Accession fields in the IDF

### Comment[ArrayExpressAccession]
The accession of the experiment in ArrayExpress with the pattern `E-[A-Z]{4}-\d+`. 

### Comment[ExpressionAtlasAccession]
For experiments that are not from ArrayExpress, we'll add the accession number used for Expression Atlas. Usually in same style as ArrayExpress accessions (see above).

### Comment[SecondaryAccession]
Accessions for the _same_ experiment in another archive. For sequencing experiments this will always contain the accession of the underlying study in the INSDC (so the ENA or SRA study accession). Other archives and accession codes include 
* GEO series accession (GSE number) for GEO-imported experiments
* Human Cell Atlas (UUID of the project)
* EGA study or dataset accession for access-controlled data
* PRIDE proteomics archive (for Expression Atlas proteomics experiments)

### Comment[RelatedExperiment]
Accessions of studies that are similar to the experiment or use the same samples for a different type of analysis, e.g. in a multi-omics study. Thus accessions in this field can be other ArrayExpress, Expression Atlas accessions or point to different archives, such as PRIDE, MetaboLights or ENA. 
