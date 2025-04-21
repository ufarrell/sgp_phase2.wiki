The Deep-Time Marine Sedimentary Element Database (DM-SED) is a compilation study published in Apr 2025. The project aim was to build on SGP Phase 1, and the authors added data from studies from a broad range of ages (Phanerozoic and Proterozoic) and with global coverage.

**Publication**: Lai, J., Song, H., Chu, D., Dal Corso, J., Sperling, E. A., Wu, Y., Liu, X., Wei, L., Li, M., Song, H., Du, Y., Jia, E., Feng, Y., Song, H., Yu, W., Liang, Q., Li, X., & Yao, H. (2025). Deep-Time Marine Sedimentary Element Database. Earth System Science Data, 17(4), 1613–1626. https://doi.org/10.5194/essd-17-1613-2025

**Dataset**: Lai, J., Song, H., Chu, D., Dal Corso, J., Sperling, E. A., Wu, Y., Liu, X., Wei, L., Li, M., Song, H., Du, Y., Jia, E., Feng, Y., Song, H., Yu, W., Liang, Q., Li, X., & Yao, H. (2025). Deep-Time Marine Sedimentary Element Database [Dataset]. Zenodo. https://doi.org/10.5281/ZENODO.13131676

DM-SED samples were grouped into two projects: "New Compilation" and SGP. A decision was made to incorporate New Compilation data from DM-SED into SGP, which come from publications 2017 and older, and excluding ODP/DSDP data.

### Data summary

DM-SED includes 8029 samples with 212616 results.

The samples are from 36 countries, with 25% from Canada, 21% from China and 14% from United States.

56% of samples are simply coded as 'siliciclastic', 23% are shale, 8% are carbonates (limestone, dolomite, carbonate).

33% of samples are from the Palaeozoic, 35% from the Mesozoic, 15% from the Cenozoic and 17% are Precambrian.

Data was entered in batches based on publications, no methodological information is available. Summary of batches here: LINK.

### Data processing

DM-SED version 3 data was imported into a local SQL database for processing.

Some overlap was identified between DM-SED New Compilation and SGP, based on sample names and publications (2662 samples, 39 references (LIST HERE))

#### Sites and Samples

427 distinct combinations of sitename, region, elevation_m, modlat, modlon were identified. 161 samples had no sitename. 

DM-SED has general geographical information stored in the "Region" column, with variable level of detail, often not including country. Latitude and longitude were reverse-geocoded (using OpenRefine/OpenStreetMap Nominatim API) to find country names. State/Province was also added where possible.

Site type was coded where possible based on the site names (e.g. assuming core if "core" was present in the site name), and by looking up the original publications. Some samples are compilation samples from both core and outcrop.

Missing site names were also coded from original publications where possible. Where no obvious site name was available/accessible the DM-SED Region was used as site name. 1824 samples were given revised site names. In some cases original sample names were also added or revised, and lithology types were updated, where more detail was easily available.

A summary of revisions here: LINK. 

#### References

DM-SED references were extracted, cleaned (some variations of the same reference removed, some DOIs updated where they didn't match the reference), and added to SGP. Samples are linked to original references and grouped into projects accordingly (e.g. Absar et al. 2009 (DM-SED)).

In keeping with CARE (Collective benefit, Authority to control, Responsibility, and Ethics) principles 48 DM-SED samples from 4 sites with 2428 results are not publicly availble in Phase 2. These are from sites where the decimal latitude and longitude intersect with Native-held land (identified using public TIGER/Line shape files provided by the U.S. Census Bureau - accessed through QGIS via https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/AIANNHA/MapServer).

### Interpreted Age

Interpreted ages are from DM-SED - see publication for details.

### Data entry - DM-SED vs. SGP
