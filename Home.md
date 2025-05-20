**This wiki is a work in progress, numbers and details will be changing frequently in the near term**

Phase 2 of the Sedimentary Geochemistry and Paleoenvironments Project (SGP) data collection ended in February 2025. A static version of the database was archived, and made available to collaborators through the [website](http://sgp-search.io/).

The Phase 2 SGP data freeze includes **126005** samples with **4133023** publicly available results.

Breakdown of total samples in the SGP database at the end of Phase 2 is as follows: 
* 129819 samples total.
* 126005 samples are publicly available in the Phase 2 data freeze: a subset has been hidden, see discussion about CARE principles for indigenous data governance (https://www.gida-global.org/care).
* 121046 of those samples have data (4222523 results total): some samples are entered into the database but not yet linked to data.
* 120516 samples have data from analytes that are visible on the website (4133023 results total): some unusual/less useful analytes have data stored in the database, but not presented on the website.

Throughout this wiki we present counts based on the publicly available Phase2 samples/data.

The [SGP database](https://github.com/ufarrell/sgp_phase2/wiki/Database-description) design was inspired by several existing data models in the geological and natural history museum communities. Tables and relationships for analytical geochemistry are from the British Geological Survey (BGS) geochemistry data model, with minor modifications (Watson et al. 2014). Tables for geological, geographical and sample details are modeled on established collection management databases [Specify6](https://www.specifysoftware.org) and [Arctos](https://arctosdb.org/), in addition to the [Observations Data Model 2](https://github.com/ODM2/ODM2), an information model for earth observations.

There are six primary sources of data:

1. [SGP](https://github.com/ufarrell/sgp_phase2/wiki/1.-SGP): curated published and unpublished data from [SGP Collaborative Team](https://github.com/ufarrell/sgp_phase2/wiki/1.2-SGP-Collaborators).
2. [USGS-NGDB](https://github.com/ufarrell/sgp_phase2/wiki/2.-USGS%E2%80%90NGDB): a subset of data from the USGS National Geochemical Database: Rock.
3. [USGS-CMIBS](https://github.com/ufarrell/sgp_phase2/wiki/3.-USGS%E2%80%90CMIBS): a subset of data from the USGS Critical Metals in Black Shale project.
4. [OZCHEM](https://github.com/ufarrell/sgp_phase2/wiki/4.-OZCHEM): a subset of data from the Geoscience Australia OZCHEM National Whole Rock Geochemistry Dataset.
5. [AGS](https://github.com/ufarrell/sgp_phase2/wiki/5.-AGS): six datasets from Alberta Geological Survey Digital Data.
6. [DM-SED](https://github.com/ufarrell/sgp_phase2/wiki/6.-DM%E2%80%90SED): a subset of data compiled for the Deep-Time Marine Sedimentary Element Database of Lai et al. 2025 https://doi.org/10.5194/essd-17-1613-2025.

Samples are linked to a data sources through batches of data. The same sample can in theory be linked to multiple data sources - so far this is the case for just two USGS standards: SGR-1 and SDO-1.

## Geography
**19734** sites from **84** countries/oceans.

**Map of all sites by data source**
![](https://github.com/ufarrell/sgp_phase2/blob/d6ae10ce4c00ccf89ff9038d6034086fdcf8b526/wiki_figs/map_all_sources2.png)

The majority of sites are outcrop sites. However, since core sites tend to have larger numbers of associated samples. Therefore, 49% samples are from outcrop, 43% are from core (7% unknown, 1% modern/other). 

**Site type - by number of sites and by number of samples**
![](https://github.com/ufarrell/sgp_phase2/blob/b78fc9153d623dd738c5e13e0e318a7958f7c112/wiki_figs/phase2_site_type.png)

## Age

**Samples through time, by phase** (age based on interpreted age in Ma)
![](https://github.com/ufarrell/sgp_phase2/blob/c8aea11e5075360f90d032b95a53b79c74561d00/wiki_figs/phase1_phase2.png)


**Samples through time, by data source** (age based on interpreted age in Ma)
![](https://github.com/ufarrell/sgp_phase2/blob/c8aea11e5075360f90d032b95a53b79c74561d00/wiki_figs/phase2_by_age.png)


**Count samples** (based on interpreted age in Ma, geological age bin where interpreted age is not available)
|age           |all   |sgp  |ngdb |cmibs|ozchem|ags |dmsed|
|-------------------|------|-----|-----|-----|------|----|-----|
|Cenozoic           |16514 |697  |14015|591  |4     |9   |1198 |
|Mesozoic           |21890 |4144 |9742 |2551 |24    |2895|2534 |
|Paleozoic          |44653 |17277|16884|6306 |438   |1015|2733 |
|Phanerozoic (indet)|2     |2    |0    |0    |0     |0   |0    |
|Neoproterozoic     |13295 |11723|87   |359  |366   |0   |760  |
|Mesoproterozoic    |6467  |4455 |1184 |466  |157   |0   |205  |
|Paleoproterozoic   |8323  |4524 |149  |540  |2996  |0   |114  |
|Proterozoic (indet)|233   |0    |0    |159  |74    |0   |0    |
|Neoarchean         |1477  |723  |9    |413  |146   |0   |186  |
|Mesoarchean        |383   |95   |0    |154  |100   |0   |34   |
|Paleoarchean       |110   |29   |0    |41   |13    |0   |27   |
|Eoarchaen          |31    |0    |0    |31   |0     |0   |0    |
|Archean (indet)    |461   |0    |0    |461  |0     |0   |0    |
|NULL               |5586  |3616 |0    |204  |1495  |273 |0    |
|TOTAL              |119425|47285|42070|12276|5813  |4192|7791 |


## Lithology

**Lithology for all samples**

![](https://github.com/ufarrell/sgp_phase2/blob/6fea56761be2754678e5ce7c513ae9d80196aab9/wiki_figs/phase2_liths_all.png)


**Lithology by data source**

![](https://github.com/ufarrell/sgp_phase2/blob/be9bc0a479b7e07237f445c14925e50e0bde21aa/wiki_figs/lithologies_phase2.png)

## Data

The diagram below summarizes the count of individual results for each category of analytes. Categories are based on those used on our search website (http://sgp-search.io/).

![](https://github.com/ufarrell/sgp_phase2/blob/051737d444cc419108592b4af11729dbef9f189c/wiki_figs/phase2_anacat_bydatasource.png)

A full table of analytes and the number of results is available here (LINK). Note that we store data as reported in the original publications. Thus we have, for example, values for both Al and Al2O3. On the SGP search website the original data can be found within the "Analyses" search. In "Simple" and "Detailed" searches the oxides are converted to elements, units are standardized and replicates are averaged.


***

*Counts on this wiki are for samples which are a) publicly available and b) have associated data. The live database includes some samples which do not yet have associated data, and some samples/data which are not public - e.g. see discussion about CARE principles for indigenous data governance https://www.gida-global.org/care. Note that some samples (USGS standards) are associated with multiple data sources.
