**This wiki is a work in progress, numbers and details will be changing frequently in the near term**

Phase 2 of the Sedimentary Geochemistry and Paleoenvironments Project (SGP) data collection ended in February 2025. A static version of the database was archived, and made available to collaborators through the [website](http://sgp-search.io/). 

The Phase 2 data freeze includes **126005** samples, with **4197774** analytical results.

The [SGP database](https://github.com/ufarrell/sgp_phase2/wiki/Database-description) design was inspired by several existing data models in the geological and natural history museum communities. Tables and relationships for analytical geochemistry are from the British Geological Survey (BGS) geochemistry data model, with minor modifications (Watson et al. 2014). Tables for geological, geographical and sample details are modeled on established collection management databases [Specify6](https://www.specifysoftware.org) and [Arctos](https://arctosdb.org/), in addition to the [Observations Data Model 2](https://github.com/ODM2/ODM2), an information model for earth observations.

There are six primary sources of data:

1. [SGP](https://github.com/ufarrell/sgp_phase2/wiki/1.-SGP): curated published and unpublished data from [SGP Collaborative Team](https://github.com/ufarrell/sgp_phase2/wiki/1.2-SGP-Collaborators).
2. [USGS-NGDB](https://github.com/ufarrell/sgp_phase2/wiki/2.-USGS%E2%80%90NGDB): a subset of data from the USGS National Geochemical Database: Rock.
3. [USGS-CMIBS](https://github.com/ufarrell/sgp_phase2/wiki/3.-USGS%E2%80%90CMIBS): a subset of data from the USGS Critical Metals in Black Shale project.
4. [OZCHEM](https://github.com/ufarrell/sgp_phase2/wiki/4.-OZCHEM): a subset of data from the Geoscience Australia OZCHEM National Whole Rock Geochemistry Dataset.
5. [AGS](https://github.com/ufarrell/sgp_phase2/wiki/5.-AGS): six datasets from Alberta Geological Survey Digital Data.
6. [DM-SED](https://github.com/ufarrell/sgp_phase2/wiki/6.-DM-SED): a subset of data compiled for the Deep-Time Marine Sedimentary Element Database of Lai et al. 2025 https://doi.org/10.5194/essd-17-1613-2025.

## Map all sites, markers sized by number of samples

**19734** sites from **84** countries/oceans

![](https://github.com/ufarrell/sgp_phase2/blob/1ff63f925d4cb6ed04a65397cf95c26b51177e77/wiki_figs/map_all_sources2.png)

## Lithology

![](https://github.com/ufarrell/sgp_phase2/blob/3f8c43a4f9ca9e4d031ff9a86656526f76bfb77b/wiki_figs/Phase2_all_liths.png)

## Lithologies by Data Source

![](https://github.com/ufarrell/sgp_phase2/blob/be9bc0a479b7e07237f445c14925e50e0bde21aa/wiki_figs/lithologies_phase2.png)

## Samples by Phase through time (based on interpreted age)

![](https://github.com/ufarrell/sgp_phase2/blob/c8aea11e5075360f90d032b95a53b79c74561d00/wiki_figs/phase1_phase2.png)


## Samples by Data Source through time (based on interpreted age)

![](https://github.com/ufarrell/sgp_phase2/blob/c8aea11e5075360f90d032b95a53b79c74561d00/wiki_figs/phase2_by_age.png)
## Count samples by age
Counts are based first on interpreted age, then on ICS age bin where interpreted age not available.
|age            |all|sgp|ngdb|cmibs|ozchem|ags|dmsed|
|--------------------|-----------------|---------|----------|-----------|------------|---------|-----------|
|Cenozoic            |17024            |698      |14279     |591        |4           |9        |1219       |
|Mesozoic            |23072            |4144     |9754      |2551       |24          |2895     |2793       |
|Paleozoic           |47080            |17780    |17123     |6306       |438         |1015     |2691       |
|Phanerozoic (indet) |2                |2        |0         |0          |0           |0        |0          |
|*Subtotal Phanerozoic*|*87178*            |*22624*    |*41156*     |*9448*       |*466*         |*3919*     |*6703*       |
|Neoproterozoic      |13853            |12078    |87        |359        |366         |0        |760        |
|Mesoproterozoic     |7218             |4455     |1184      |466        |157         |0        |205        |
|Paleoproterozoic    |8390             |4526     |149       |540        |2996        |0        |114        |
|Proterozoic (indet) |233              |0        |0         |159        |74          |0        |0          |
|*Subtotal Proterozoic*|*29694*            |*21059*   |*1420*      |*1524*       |*3593*        |*0*        |*1079*       |
|Neoarchean          |1477             |723      |9         |413        |146         |0        |186        |
|Mesoarchean         |388              |95       |0         |154        |100         |0        |34         |
|Paleoarchean        |112              |29       |0         |41         |13          |0        |27         |
|Eoarchaen           |31               |0        |0         |31         |0           |0        |0          |
|Archean (indet)     |461              |0        |0         |461        |0           |0        |0          |
|*Subtotal Archean*    |*2469*             |*847*      |*9*         |*1100*       |*259*         |*0*        |*247*        |
|NULL                |6664             |3632     |0         |204        |1495        |273      |0          |
|TOTAL               |126005           |48162    |42585     |12276      |5813        |4192     |8029       |



