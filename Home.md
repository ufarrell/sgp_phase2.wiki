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

### Count samples by age (based on coded ICS age bins only, and not interpreted age)
|age                 |all   |sgp  |ngdb |cmibs|ozchem|ags |dmsed|
|--------------------|------|-----|-----|-----|------|----|-----|
|Cenozoic            |14437 |667  |11840|577  |4     |9   |1219 |
|Mesozoic            |17850 |4156 |5154 |2484 |6     |2895|2783 |
|Paleozoic           |40994 |17205|12092|5912 |436   |1015|2676 |
|Phanerozoic (indet) |226   |2    |129  |95   |0     |0   |0    |
|*Subtotal Phanerozoic*|*73507* |*22030*|*29215*|*9068*|*446*   |*3919*|*6678* |
|Neoproterozoic      |14281 |12596|0    |349  |345   |0   |778  |
|Mesoproterozoic     |5543  |4460 |0    |464  |152   |0   |201  |
|Paleoproterozoic    |7372  |4204 |0    |485  |2541  |0   |105  |
|Proterozoic (indet) |2230  |0    |1225 |207  |317   |0   |0    |
|*Subtotal Proterozoic*|*29426* |*21260*|*1225* |*1505* |*3355*  |*0*   |*1084* |
|Neoarchean          |1806  |1040 |0    |432  |143   |0   |189  |
|Mesoarchean         |388   |96   |0    |154  |99    |0   |34   |
|Paleoarchean        |123   |29   |0    |52   |13    |0   |27   |
|Eoarchean           |20    |0    |0    |20   |0     |0   |0    |
|Archean (indet)     |465   |0    |0    |461  |4     |0   |0    |
|*Subtotal Archean*    |*2802*  |*1165* |*0*    |*1119* |*259*   |*0*   |*250*  |
|NULL                |20270 |3707 |12145|584  |1753  |273 |17   |
|TOTAL             |126005|48162|42585|12276|5813|4192|8029|

### Count samples by age (based first on ICS age bin, then on interpreted age where ICS age bin not available)
|age                 |all   |sgp  |ngdb |cmibs|ozchem|ags |dmsed|
|--------------------|------|-----|-----|-----|------|----|-----|
|Cenozoic            |17137 |667  |14420|591  |4     |9   |1219 |
|Mesozoic            |23011 |4174 |9683 |2558 |6     |2895|2783 |
|Paleozoic           |46488 |17257|17069|6299 |456   |1015|2679 |
|Phanerozoic (indet) |2     |2    |0    |0    |0     |0   |0    |
|*Subtotal Phanerozoic*|*86638*|*22100*|*41172*|*9448* |*466*   |*3919*|*6681* |
|Neoproterozoic      |14388 |12597|85   |349  |366   |0   |778  |
|Mesoproterozoic     |7221  |4460 |1170 |482  |157   |0   |201  |
|Paleoproterozoic    |8050  |4208 |149  |515  |2996  |0   |119  |
|Proterozoic (indet) |233   |0    |0    |159  |74    |0   |0    |
|*Subtotal Proterozoic*|*29892* |*21265*|*1404* |*1505* |*3593*  |*0*   |*1098* |
|Neoarchean          |1818  |1040 |9    |432  |146   |0   |189  |
|Mesoarchean         |389   |96   |0    |154  |100   |0   |34   |
|Paleoarchean        |123   |29   |0    |52   |13    |0   |27   |
|Eoarchean           |20    |0    |0    |20   |0     |0   |0    |
|Archean (indet)     |461   |0    |0    |461  |0     |0   |0    |
|Subtotal Archean    |*2811*  |*1165* |*9*   |*1119* |*259*   |*0*   |*250*  |
|NULL                |6664  |3632 |0    |204  |1495  |273 |0    |
|TOTAL               |126005|48162|42585|12276|5813  |4192|8029 |

### Count samples by age (based first on interpreted age, then on ICS age bin where interpreted age not available)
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


## Count samples by site type
|site_type        |all   |sgp  |ngdb  |cmibs|ozchem|ags |dmsed|
|-----------------|------|-----|------|-----|------|----|-----|
|core             |147179|57273|59351 |5763 |14221 |6314|4257 |
|core and outcrop |57    |0    |0     |0    |0     |0   |57   |
|cuttings         |1591  |1120 |0     |470  |0     |0   |1    |
|modern           |489   |467  |0     |0    |0     |0   |22   |
|modern_freshwater|1     |0    |0     |1    |0     |0   |0    |
|modern_marine    |122   |0    |0     |122  |0     |0   |0    |
|outcrop          |213736|51804|139053|3556 |14720 |957 |3646 |
|NULL             |16138 |5061 |8383  |2364 |0     |284 |46   |

