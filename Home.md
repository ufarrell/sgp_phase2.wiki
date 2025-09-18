Phase 2 of the Sedimentary Geochemistry and Paleoenvironments Project (SGP) data collection ended in February 2025. A static version of the database was archived, and made available to collaborators through the [SGP search website](http://sgp-search.io/).

The Phase 2 SGP data freeze includes **126006** samples with **4132371** publicly available results.

Breakdown of total samples in the SGP database at the end of Phase 2 is as follows: 
* 129820 samples total.
* 126006 samples are publicly available in the Phase 2 data freeze: a subset has been hidden in keeping with [CARE](https://www.gida-global.org/care) (Collective benefit, Authority to control, Responsibility, and Ethics) principles.
* 121047 of publicly available samples have data (4222032 results): some samples are entered into the database but not yet linked to data.
* 120499 samples have data from analytes that are visible on the website (4132371 results): some unusual/less useful analytes have data stored in the database, but not presented on the website.

The [SGP database](https://github.com/ufarrell/sgp_phase2/wiki/A.-Database-description) design was inspired by several existing data models in the geological and natural history museum communities. Tables and relationships for analytical geochemistry are from the British Geological Survey (BGS) geochemistry data model, with minor modifications (Watson et al. 2014). Tables for geological, geographical and sample details are modeled on established collection management databases [Specify6](https://www.specifysoftware.org) and [Arctos](https://arctosdb.org/), in addition to the [Observations Data Model 2](https://github.com/ODM2/ODM2), an information model for earth observations. See [A. Database description](https://github.com/ufarrell/sgp_phase2/wiki/A.-Database-description) for more details.

There are six primary sources of data:

1. [SGP](https://github.com/ufarrell/sgp_phase2/wiki/1.-SGP): curated published and unpublished data from [SGP Collaborative Team](https://github.com/ufarrell/sgp_phase2/wiki/1.2-SGP-Collaborators).
2. [USGS-NGDB](https://github.com/ufarrell/sgp_phase2/wiki/2.-USGS%E2%80%90NGDB): a subset of data from the USGS National Geochemical Database: Rock.
3. [USGS-CMIBS](https://github.com/ufarrell/sgp_phase2/wiki/3.-USGS%E2%80%90CMIBS): a subset of data from the USGS Critical Metals in Black Shale project.
4. [OZCHEM](https://github.com/ufarrell/sgp_phase2/wiki/4.-OZCHEM): a subset of data from the Geoscience Australia OZCHEM National Whole Rock Geochemistry Dataset.
5. [AGS](https://github.com/ufarrell/sgp_phase2/wiki/5.-AGS): six datasets from Alberta Geological Survey Digital Data.
6. [DM-SED](https://github.com/ufarrell/sgp_phase2/wiki/6.-DM%E2%80%90SED): a subset of data compiled for the Deep-Time Marine Sedimentary Element Database of Lai et al. 2025 https://doi.org/10.5194/essd-17-1613-2025.

Samples are linked to a data sources through batches of data. The same sample can in theory be linked to multiple data sources - so far this is the case for just two USGS standards: SGR-1 and SDO-1.

## Geography
**19734** sites from **84** countries/oceans (for 126006 public samples)

**Map of all sites by data source**
![](https://github.com/ufarrell/sgp_phase2/blob/121955e97fcff184939c686de36be76036f72dba/wiki_figs/phase2_map_all_sources.png)

The majority of sites are outcrop sites. However, core sites tend to have larger numbers of associated samples: 49% samples are from outcrop, 43% are from core (8% unknown/modern/other). 

**Site type - grouped by number of sites and by number of samples**

![](https://github.com/ufarrell/sgp_phase2/blob/c15e2d966e12c0265e15510fd12cb60617346e76/wiki_figs/phase2_sitetype.png)

## Age

**Samples through time, by phase** (age based on interpreted age in Ma)
![](https://github.com/ufarrell/sgp_phase2/blob/c8aea11e5075360f90d032b95a53b79c74561d00/wiki_figs/phase1_phase2.png)

**Samples through time, by data source** (age based on interpreted age in Ma)
![](https://github.com/ufarrell/sgp_phase2/blob/c8aea11e5075360f90d032b95a53b79c74561d00/wiki_figs/phase2_by_age.png)

(114687 samples - of 126006 public samples, 11318 have no interpreted age - though note 4654 of those samples are associated with a geological age of some level, see table below)

**Count samples** based on interpreted age in Ma firstly, and geological age bin where interpreted age is not available.
|geol age           |all   |sgp  |usgs-ngdb|usgs-cmibs|ozchem|ags |dm-sed|
|-------------------|------|-----|---------|----------|------|----|------|
|Cenozoic           |17137 |667  |14420    |591       |4     |9   |1219  |
|Mesozoic           |23011 |4174 |9683     |2558      |6     |2895|2783  |
|Paleozoic          |46488 |17257|17069    |6299      |456   |1015|2679  |
|Phanerozoic (indet)|2     |2    |0        |0         |0     |0   |0     |
|Neoproterozoic     |14389 |12588|85       |349       |366   |0   |778   |
|Mesoproterozoic    |7221  |4460 |1170     |482       |157   |0   |201   |
|Paleoproterozoic   |8050  |4208 |149      |515       |2996  |0   |119   |
|Proterozoic (indet)|233   |0    |0        |159       |74    |0   |0     |
|Neoarchean         |1818  |1040 |9        |432       |146   |0   |189   |
|Mesoarchean        |389   |96   |0        |154       |100   |0   |34    |
|Paleoarchean       |123   |29   |0        |52        |13    |0   |27    |
|Eoarchean          |20    |0    |0        |20        |0     |0   |0     |
|Archean (indet)    |461   |0    |0        |461       |0     |0   |0     |
|NULL               |6664  |3633 |0        |204       |1495  |273 |0     |
|TOTAL                  |126006|48154|42585    |12276     |5813  |4192|8029  |

(note that samples are associated with data sources through batches of data, and therefore the totals for each data source will be less than the total for "all", which includes all samples in the database with or without data).

## Lithology

**Lithology for all samples**

![](https://github.com/ufarrell/sgp_phase2/blob/5bf60f77613de3dd4f65549a9aeba851f7bc8ce7/wiki_figs/phase2_lithologies_all.png)


**Lithology by data source**

![](https://github.com/ufarrell/sgp_phase2/blob/be9bc0a479b7e07237f445c14925e50e0bde21aa/wiki_figs/lithologies_phase2.png)

## Data

The diagram below summarizes the count of individual results for each category of analytes. Categories are based on those used on our search website (http://sgp-search.io/). See [C. Analyses](https://github.com/ufarrell/sgp_phase2/wiki/C.-Analyses) for details.

![](https://github.com/ufarrell/sgp_phase2/blob/051737d444cc419108592b4af11729dbef9f189c/wiki_figs/phase2_anacat_bydatasource.png)


***

Update - in September 2025, after the initial data release, some 'calculated' metal isotope data for analytes DELTA_Cr53_AUTH, DELTA_Fe56_AUTH, DELTA_Mo98_AUTH and DELTA_U238_AUTH were moved from the data table to the "proxy" table (see [database description](https://github.com/ufarrell/sgp_phase2/wiki/A.-Database-description#proxy)), thus changing the publicly available data from 4132705 to 4132371 (334 data points moved from SGP).
