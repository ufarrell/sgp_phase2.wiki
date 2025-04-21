## Alberta Geological Survey (AGS)

Search Alberta Geological Survey Publications here: https://ags.aer.ca/publications/all-publications

Seven datasets were chosen for inclusion in SGP in 2022, selected based on their alignment with SGP goals

| Publication ID | Publication Name                                                                                                                                                                                                             | Authors                                                  | Published Date | Link                                                           |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- | -------------- | -------------------------------------------------------------- |
| DIG 2013-0003  | Rock Eval and Total Organic Carbon of Sedimentary Rocks in Alberta (tabular data, tab-delimited format)                                                                                                                      | Rokosh, C.D., Crocq, C.S., Pawlowicz, J.G., Brazzoni, T. | 2013-06-06     | https://ags.aer.ca/publications/all-publications/dig-2013-0003 |
| DIG 2016-0001  | Inorganic Geochemistry of Alberta Geological Units for Shale- and Siltstone-Hosted Hydrocarbon Evaluation (tabular data, tab-delimited format)                                                                               | Rokosh, C.D., Crocq, C.S., Pawlowicz, J.G., Brazzoni, T. | 2016-07-12     | https://ags.aer.ca/publication/dig-2016-0001                   |
| DIG 2016-0003  | Bulk Mineralogy from X-Ray Diffraction Analysis of Alberta Stratigraphic Units Evaluated for Shale- and Siltstone-Hosted Hydrocarbon Resource Potential (tabular data, tab-delimited format)                                 | Rokosh, C.D., Crocq, C.S., Pawlowicz, J.G., Brazzoni, T. | 2017-04-23     | https://ags.aer.ca/publication/dig-2016-0003                   |
| DIG 2016-0006  | Clay Mineral X-Ray Diffraction Analysis Results of Outcrop Samples from Alberta Stratigraphic Units Evaluated for their Shale- and Siltstone-Hosted Hydrocarbon Resource Potential (tabular data, tab delimited format)      | Rokosh, C.D., Crocq, C.S., Pawlowicz, J.G., Brazzoni, T. | 2017-04-23     | https://ags.aer.ca/publication/dig-2016-0006                   |
| DIG 2016-0007  | Bulk Rock Geochemistry Data from X-Ray Fluorescence Analysis of Samples from Alberta Stratigraphic Units Evaluated for their Shale- and Siltstone-Hosted Hydrocarbon Resource Potential (tabular data, tab-delimited format) | Rokosh, C.D., Crocq, C.S., Pawlowicz, J.G., Brazzoni, T. | 2016-07-12     | https://ags.aer.ca/publication/dig-2016-0007                   |
| DIG 2019-0021  | Clay Mineral X-Ray Diffraction Analysis Results of Outcrop Samples from Alberta Stratigraphic Units Evaluated for their Shale- and Siltstone-Hosted Hydrocarbon Resource Potential (tabular data, tab delimited format)      | Lopez, G.P., Rokosh, C.D., Weiss, J.A., Pawlowicz, J.G.. | 2020-11-03     | https://ags.aer.ca/publication/dig-2019-0021                   |

### Data summary

5813 samples with 277588 results from Alberta, Canada.

73% fine-grained siliciclastics (shale, mudstone, siltstone), 13% carbonate (limestone, lime mudstone, carbonate).

Data were grouped together in batches based on publication (as above), lab and lab method code. Each batch has one or more analyses based on experimental and analytical methods. Batch details are avaialble here: LINK

### Data processing

Samples
Data sheets were initally processed to remove duplicate samples in individual files (LIST here). Samples from all sheets were then pasted together with the same column headers. Complete duplicate rows were deleted using the ‘delete duplicates’ function in Excel. This left a number of duplicates where there were slight differences in lithology, or differences in what was included in a data spreadsheet. For instance, some samples will have Depth_Unit_of_Measure while others don’t have that filled out (and thus are not exact duplicate rows). Some duplicate samples had different stratigraphic units or lithologies listed (yet were still from the same stratigraphic horizon and same locality). In these cases, this was noted and the lithology or formation that best matched surrounding samples was chosen.

Sample height/depth in m. In most cases AGS samples had only one of the following, which were used to populate SGP height_depth_m and/or min and max depth fields:

• Depth_m
• EL_MASL28
• Upper_Core_Depth and Lower_Core_Depth
• Upper_Log_Depth and Lower_Log_Depth
• Top_EL_MASL28 and Base_EL_MASL28

Any measurements in feet were converted to m. See below for exact translation of these columns into the SGP format.

Sample standards were also included (242 samples).

Sites
In order to identify unique sites the following columns were extracted (standards removed): Sample_ID, Site_Type, Site_Type2, Material, UWI_Label, Rig_Release_Date, Site_Name, Lat_NAD83, Long_NAD83, Lat_short, Long_short, KB_MASL28, Depth_m, EL_MASL28, Stratigraphic_Unit. Individual sites were best represented by unique combinations of Site_Name, Site_Type, Lat_NAD83, Long_NAD83.

Some contradictions/inconsistencies were cleaned as follows.

*Some sites existed with the same exact lat-long but different names. In all cases the site names were clearly related. One name was chosen, the other is stored in the site notes (LIST HERE)
*Rock Eval data sheet (DIG 2013-0003) provided Site_IDs and dates which were not available in other sheets. Site_IDs appear to distinguish between related outcrop sites with the same name but different lat-longs. In these cases the Site_ID was added to the section name to help match the correct version of the site and coordinates to the corresponding samples e.g. Birch Mountains - Alice Creek, NTS 84I/03 (9000027), Birch Mountains - Alice Creek, NTS 84I/03 (9000080).
*In some outcrop sections samples were linked to the same site with different lat-longs, but with no Site_ID. Where stratigraphy was different it was added to the site name in brackets e.g. Bolton Creek(Brazeau), Bolton Creek (Paskapoo), Bolton Creek (Scollard).
*In rare cases where site name AND stratigraphy were the same, the sample IDs were added in brackets e.g. Cadomin area (sample 13197), Cadomin area (sample 13196).
\*Some minor inconsistencies were cleaned up - e.g. Bighorn River - subsection A = Bighorn River, subsection A.

SGP excel templates were used to format and import AGS data.

### Interpreted Age

Interpreted ages for 3109 samples were determined by Erik Sperling and Edward Huang, using a combination of sources including, but not limited to, Macrostrat and Weblex (Natural Resources Canada Lexicon of Geologic Units). The justification and logic for age calls was recorded in every case (‘interpreted age justification’), meaning that a user can see exactly why a sample was given a specific age. 289 samples from 13 stratigraphic units remain without an interpreted age.

### Data entry - AGS vs. SGP

An effort was made to match AGS columns to SGP columns (see table below), but in some cases compromises were required e.g. concatenating data into one SGP column. Where information was particularly important (e.g. stratigraphical names, lithology names) the data was cleaned so that it could be matched to the existing dictionaries, although verbatim was also included.

The table below is a summary based on the metadata provided by AGS. Most of the datasets share the column names listed here. However, there are some minor differences, including new column names and additional columns in later publications. In addition, full methodology details were provided for DIG 2019-0021 in a separate file. Information from that table was matched to columns in SGP batch and analysis tables (e.g. lab, lab method code, experimental method). Full metadata is available for each publication from AGS (see links above).
