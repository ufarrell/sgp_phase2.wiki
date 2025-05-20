**This wiki is a work in progress, numbers and details will be changing frequently in the near term**

Phase 2 of the Sedimentary Geochemistry and Paleoenvironments Project (SGP) data collection ended in February 2025. A static version of the database was archived, and made available to collaborators through the [website](http://sgp-search.io/).

The Phase 2 SGP data freeze includes **126005** samples with **4133023** publicly available results.

Breakdown of total samples in the SGP database at the end of Phase 2 is as follows: 
* 129819 samples total.
* 126005 samples are publicly available in the Phase 2 data freeze: a subset has been hidden, see discussion about CARE principles for indigenous data governance (https://www.gida-global.org/care).
* 121046 of those samples have data (4222523 results total): some samples are entered into the database but not yet linked to data.
* 120516 samples have data from analytes that are visible on the website (4133023 results total): some unusual/less useful analytes have data stored in the database, but not presented on the website.

The [SGP database](https://github.com/ufarrell/sgp_phase2/wiki/Database-description) design was inspired by several existing data models in the geological and natural history museum communities. Tables and relationships for analytical geochemistry are from the British Geological Survey (BGS) geochemistry data model, with minor modifications (Watson et al. 2014). Tables for geological, geographical and sample details are modeled on established collection management databases [Specify6](https://www.specifysoftware.org) and [Arctos](https://arctosdb.org/), in addition to the [Observations Data Model 2](https://github.com/ODM2/ODM2), an information model for earth observations. See [A. Database description](https://github.com/ufarrell/sgp_phase2/wiki/A.-Database-description) for more details.

There are six primary sources of data:

1. [SGP](https://github.com/ufarrell/sgp_phase2/wiki/1.-SGP): curated published and unpublished data from [SGP Collaborative Team](https://github.com/ufarrell/sgp_phase2/wiki/1.2-SGP-Collaborators).
2. [USGS-NGDB](https://github.com/ufarrell/sgp_phase2/wiki/2.-USGS%E2%80%90NGDB): a subset of data from the USGS National Geochemical Database: Rock.
3. [USGS-CMIBS](https://github.com/ufarrell/sgp_phase2/wiki/3.-USGS%E2%80%90CMIBS): a subset of data from the USGS Critical Metals in Black Shale project.
4. [OZCHEM](https://github.com/ufarrell/sgp_phase2/wiki/4.-OZCHEM): a subset of data from the Geoscience Australia OZCHEM National Whole Rock Geochemistry Dataset.
5. [AGS](https://github.com/ufarrell/sgp_phase2/wiki/5.-AGS): six datasets from Alberta Geological Survey Digital Data.
6. [DM-SED](https://github.com/ufarrell/sgp_phase2/wiki/6.-DM%E2%80%90SED): a subset of data compiled for the Deep-Time Marine Sedimentary Element Database of Lai et al. 2025 https://doi.org/10.5194/essd-17-1613-2025.

Samples are linked to a data sources through batches of data. The same sample can in theory be linked to multiple data sources - so far this is the case for just two USGS standards: SGR-1 and SDO-1.

## Geography
**19734** sites from **84** countries/oceans (for 126005 public samples)

**Map of all sites by data source**
![](https://github.com/ufarrell/sgp_phase2/blob/d6ae10ce4c00ccf89ff9038d6034086fdcf8b526/wiki_figs/map_all_sources2.png)

The majority of sites are outcrop sites. However, core sites tend to have larger numbers of associated samples - therefore 49% samples are from outcrop, 43% are from core (7% unknown, 1% modern/other). 

**Site type - grouped by number of sites and by number of samples**
![](https://github.com/ufarrell/sgp_phase2/blob/e026a05a66a3e1ad04d63abeb581cb84f7565241/wiki_figs/phase2_site_type.png)

## Age

**Samples through time, by phase** (age based on interpreted age in Ma)
![](https://github.com/ufarrell/sgp_phase2/blob/c8aea11e5075360f90d032b95a53b79c74561d00/wiki_figs/phase1_phase2.png)

**Samples through time, by data source** (age based on interpreted age in Ma)
![](https://github.com/ufarrell/sgp_phase2/blob/c8aea11e5075360f90d032b95a53b79c74561d00/wiki_figs/phase2_by_age.png)

(114687 samples - 126005 public samples, 11318 have no interpreted age - though note 4654 of those samples are associated with a geological age of some level, see table below)

**Count samples** (based on interpreted age in Ma, geological age bin where interpreted age is not available)


## Lithology

**Lithology for all samples**

![](https://github.com/ufarrell/sgp_phase2/blob/6fea56761be2754678e5ce7c513ae9d80196aab9/wiki_figs/phase2_liths_all.png)


**Lithology by data source**

![](https://github.com/ufarrell/sgp_phase2/blob/be9bc0a479b7e07237f445c14925e50e0bde21aa/wiki_figs/lithologies_phase2.png)

## Data

The diagram below summarizes the count of individual results for each category of analytes. Categories are based on those used on our search website (http://sgp-search.io/). See [C. Analyses](https://github.com/ufarrell/sgp_phase2/wiki/C.-Analyses) for details.

![](https://github.com/ufarrell/sgp_phase2/blob/051737d444cc419108592b4af11729dbef9f189c/wiki_figs/phase2_anacat_bydatasource.png)


