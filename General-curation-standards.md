# Plant experiments

### Required plant metadata
The minimum information required to describe the properties of the source material used in a plant genomics experiment is the following:
| Property | Ontology |  Notes
|----------|-------|----------|
| organism | NCBITaxon term that should be also in EFO | |
| ecotype or cultivar | EFO | |
| age |  EFO | number + unit[time unit] |
| developmental stage | EFO| |
| organism part | PO term that should be also in EFO | |

**Ecotype**: Columbia (Col-0) is the most popular ecotype of Arabidopsis thaliana and has been widely used for various studies in the molecular and genetic fields (Meyerowitz 1989). Other frequently used ecotypes are Landsberg erecta (Ler) and Wassilewskija (Ws-0). Sometimes it is not easy to know if something like cop-1 is a genotype (cop1 mutant?) or an ecotype. You can check the ecotype in this web page: https://www.arabidopsis.org. For example, Col-0 as 'genetic background' should be curated as Characteristics [ecotype] -> Col-0

For cultivated plants (mainly food crop or cash crop like cut flowers), use **cultivar** as their variation is due to selective cultivation (breeding) by humans. For Arabidopsis, use ecotype.

**Age** (EFO_0000246): is a temporal measurement of the time period elapsed since an identifiable point in the life cycle of an organism. If a developmental stage is specified, the identifiable point would be the beginning of that stage. Otherwise the identifiable point must be specified such as planting (e.g. 3 days post planting). In plant biology there are different ways of describing the 'moment' the sample is taken: DAP (day after pollination) and DPA (day post anthesis). It could be consider as ‘sampling time point’ 

**Developmental stage** (EFO_0000399): For a complete review of ‘developmental stage’ in Arabidopsis see  Growth Stage–Based Phenotypic Analysis of Arabidopsis: A Model for High Throughput Functional Genomics in Plants
A common term in plant biology is seedling that is a developmental stage, see seedling developmental stage

Characteristics [organism part] -> 4-day old seedling should be curated as: 

    Characteristics [age] -> 4; Unit [time unit] -> day
    Characteristics [developmental stage] -> seedling
    Characteristics [organism part] -> whole organism

**Organism part**: Check if the term used is in EFO. For example, 'root tip tissue' should be 'root tip' and 'embryo' should be 'plant embryo'.


### Optional plant metadata
According to the study design, the following information is required in order to describe the plant sample:

| Property | Ontology | 
|----------|----------|
   | genotype ||
   | phenotype|
   | compound| CHEBI term that should be also in EFO|
   | infect | NCBITaxon term that should be also in EFO|
   | growth condition||

Genotype design (EFO_ 0001748) is a study design type that compares genotype, haplotype, or other individual genetic characteristics. The sample attribute is genotype (EFO_0000513). In plant biology, there are two main types of plant material in a genotype design experiment:

    Mutant plants. Mutant plants could be identified by the 'mutant name’ typically associated with the ‘mutated gene name’, for example, spl7 mutant. 
    Transgenic plants. Transgenic plants could be identified with the ‘promoter name’ and the ‘gene name’, for example 35S::PdGA20ox1 or DX15::PdGA20ox1

The term phenotype (EFO_0000651), as the detectable outward manifestations of a specific genotype, allows describing in more detail the plant sample studied. 

Genetic modification design (EFO_0001758), that is, a design type where an organism(s) has had genetic material removed, rearranged, mutagenized or added, such as knock out. The sample attribute is genetic modification (EFO_0000510). There are two main strategies to study the biological function of a gene or set of genes in plant functional genomics:

    Loss of function strategy (decreasing gene expression levels) to obtain gene knock out (EFO_0000506, MI_0788) or gene knock down (MI_0789) 
    Gain of function strategy (increasing gene expression levels), for example, overexpression of a gene in a transgenic plant 

Compound treatment design (EFO_0001755), where the response to administration of a compound or chemical (including biological compounds such as hormones) is assayed. The sample attribute is compound (is not in EFO). The most similar term in EFO is chemical compound (CHEBI_37577) and compound based treatment (EFO_0000369). 

Pathogenicity design (EFO_0001761), where an infective agent such as a bacterium, virus, protozoan, fungus etc. infects a host organism(s) and the infective agent is assayed. The sample attribute is infection (EFO_0000544). For example, Characteristics [infect] -> Xanthomonas oryzae pv. Oryzae

Stimulus or stress design (EFO_0001762), where the response of an organism(s) to the stress or stimulus is studied, e.g. osmotic stress, heat shock, radiation exposure, etc. Instead of using the general term 'stimulus' use the following ones:

    environmental stress (EFO_0000470) > use as value terms from the Plant Environment Ontology (EO) includes a set of plant treatments (EO_0001001) 
    irradiate (EFO_0000554) > number + unit[irradiation unit] > Gray
    temperature (EFO_0001702) > number + unit[temperature unit] > degree celsius



# Human cell line experiments

Cell line experiments are the ones involving immortalized cell lines and naturally immortal cell lines (e.g. stem cell lines). This category does not include primary cell lines and plant cell lines. 

### Required cell line metadata:
| Property | Ontology | 
|----------|----------|
|organism | NCBITaxon term that should be also in EFO |
|cell line | should be in EFO. The cell line term that you use to annotate your samples must be exactly the term used in EFO |
|disease | EFO
|organism part | UBERON term that should be also in EFO |
|cell type | CL term that should be also in EFO |

Comments:

    disease > this term captures the disease(s) that the individual from which the cell line originated was suffering from.

Special cases:

    biosource provider > company name. Can be added as a characteristics if the cell line is a primary cell line that is commercially available but does not have a specific cell line name (e.g. Human aortic endothelial cells (HAECs) in E-MTAB-6605)


What to do when a cell line is not in EFO?

    Create a a ticket in the Pivotal project ‘AE2/Atlas Curation’ called ‘Cell lines to be added to EFO – weekXX_yearXXXX’
    Upload a spreadsheet to that Pivotal ticket with one cell line per row and the following information per columns:

    cell line
    cell type > CL (should be also in EFO)
    organism part > UBERON (should be also in EFO)
    organism > NCBITaxon (should be also in EFO)
    sex > EFO
    disease > EFO
    definition > e.g. human leukemia cell line established from the bone marrow of a 57-year-old woman with plasma cell leukemia (IgA1kappa) at diagnosis in 1987 (DSMZ catalog number ACC 541)
    synonyms > - definition citation

Tips:

    Google search the cell line name and the words "cell line" e.g. "AMO-1 cell line". Results from cell line repositories such as Cellosaurus, ATCC, DSMZ, Sigma-Aldrich or ECACC General Cell Collection are good references to find the information.

    Add the catalog number at the end of the definition in brackets: e.g. (DDSMZ catalog number ACC 583), (ATCC CRL-2780), (Sigma catalog number 04072103), (ECACC catalog number 86012804)

    Check Cellosaurus (http://web.expasy.org/cellosaurus/) for synonyms

    The definition citation should be just the URL of the webpage where you found the information.

    Sometimes all that comes back is some research papers -- if this is all you find put the PubMed ID in the definition citation column.

    If you use more that one term per column separate them using two vertical lines, e.g. A-549||A 549||NCI-A549||hA549



# Mouse experiments

Required metadata:

    organism > NCBITaxon that should be also in EFO)
    strain > EFO
    age > number + unit[time unit] > EFO || developmental stage > EFO
    sex > EFO
    organism part > UBERON (should be also in EFO)
    genotype
    disease > EFO

Optional metadata:

    individual
    cell type > CL (should be also in EFO)
    phenotype
    growth condition
    sampling site

# Human experiments
## Human disease experiments


Required metadata:

    organism > NCBITaxon that should be also in EFO)
    individual (if applicable)
    age > number + unit[time unit] > EFO || developmental stage > EFO
    sex > EFO
    organism part > UBERON (should be also in EFO)
    disease > EFO


Optional metadata:

    ethnic group

Please tag these experiments as 'atlas curation' and ‘OpenTargets’ in the Pivotal project ‘AE2/Atlas Curation’ so we can easily find them.


