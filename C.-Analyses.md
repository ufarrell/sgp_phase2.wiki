## Analytes

The diagram below summarizes the count of individual results for each category of analytes. Categories are based on those used on our search website (http://sgp-search.io/).

![](https://github.com/ufarrell/sgp_phase2/blob/051737d444cc419108592b4af11729dbef9f189c/wiki_figs/phase2_anacat_bydatasource.png)

A full table of analytes and the number of results is available here (LINK). Note that we store data as reported in the original publications. Thus we have, for example, values for both Al and Al2O3. On the SGP search website the original data can be found within the "Analyses" search. In "Simple" and "Detailed" searches the oxides are converted to elements, units are standardized and replicates are averaged.

## Analytical Methods

The diagram below illustrates the proportion of individual results for each analytical method. Some methods have been simplified/concatenated for clarity (e.g. XRF includes ED-XRF WD-XRF and XRF). See here (LINK) for a full list of analytical methods.

## Experimental Methods

This category describes any experimental methods applied before a sample is analyzed - for example, acid digestion before ICP:MS.

Creating unique, simple, yet informative codes, is a particular challenge in this case. As a result this dictionary has been extensively revised since Phase 1, prompted in particular by the addition of new carbonate and metal isotope data, and based on discussions with collaborators most familiar with the data. Further revision is anticipated as we continue these discussions and add new kinds of data. While we aim to maintain stability in our dictionary terms, improving data quality is the first priority — so users should be aware that this dictionary in particular may not remain static.

In the case of SGP data, information from the published methods section is cut-and-paste into the free text 'analysis_notes' column.

Some analytical methods are not necessarily associated with an experimental method, which partly accounts for the relatively high proportion of empty (NULL) values.

Iron and Sulfur

Key Method Papers
Poulton and Canfield 2005 https://doi.org/10.1016/j.chemgeo.2004.09.003
Canfield et al. 1986 https://doi.org/10.1016/0009-2541(86)90078-1
Rice et al. 1993 https://doi.org/10.1016/0009-2541(93)90103-P
Aller et al. 1986, Lord 1982, Raiswell (1994, 2011), Berner 1970

Labs
Stanford University
University of Southern Denmark
University of California Riverside
State China University of Geosciences Wuhan
Harvard University
Newcastle University
Virginia Tech
University of Leeds
McGill University
Chinese Academy of Sciences Beijing
China University of Geosciences Beijing
Chinese Academy of Sciences Nanjing
Central Michigan University
University of Waterloo

Notes
In SGP the overwhelming majority of sequential iron/targeted iron extractions are done using the method of Poulton and Canfield 2005, (SeqA, SeqB, SeqC), along with pyrite-iron measurements sensu Canfield et al. 1986 (CRS).

Some studies have modified the SeqA method for Fe-carb extraction by time or temperature. In one case carbonate iron is defined based on the cold HCl method of Raiswell. Similarly, there is one modification of SeqB by time (6h instead of 2h).

One other outlier is Calvert and Karlin 1991, where Fe-py was measured in the following way: “Soluble iron was measured by leaching samples with 12N HCl for 1 min (Raiswell et al. 1988), separating the aqueous phase by centrifugation and determining the dissolved iron concentration by flame atomic absorption spectrophotometry. The S in the acid-leached residues was then determined by combustion/amperometric titration. These S values were corrected for weight loss during acid treatment and for elemental S, the latter using the method of Bartlett and Skoog (1954), and were assumed to represent pyrite-S.” This was coded as HCl(12N/1min/boil) and “CAT”.

Pyrite-iron, pyrite, sulfur and pyrite-sulfur are sometimes ambiguously named in tables and/or not mentioned in the methods e.g. tables with “pyrite” or “py” in a header instead of “Fe-py”, or a column for sulfur but no discussion of method, such that it could be S-py, or S measured along with carbon/other elements.

In 2025, after the addition of “-carb” analytes, which represent targeted carbonate phases, after a light acid digest, the analyte codes for sequentially extracted iron were changed to Fe-carb(seq), Fe-ox(seq), Fe-mag(seq), to avoid confusion between Fe-carb from SeqA method and Fe-carb from a light leach.

| analyte_codes         | exp_method_id | exp_method_code        | exp_method_translation                                              | exp_method_desc                                                                                                                                                                                           | ana_methods                                         | count_res |
| --------------------- | ------------- | ---------------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- | --------- |
| Fe-carb(seq)          | 3             | SeqA                   | Sodium acetate extraction, 48hr, 50degC (Poulton and Canfield 2005) | 1M sodium acetate solution (at 50degC) buffered with acetic acid to pH 4.5 for 48 hours                                                                                                                   | AAS, FSP, ICP:ES, ICP:MS, N/A, Q-ICP:MS, QQQ-ICP:MS | 15741     |
| Fe-carb(seq)          | 1             | SeqA(24h)              | Sodium acetate extraction, 24hr                                     | 1M sodium acetate solution buffered with acetic acid to pH 4.5 for 24 hours                                                                                                                               | AAS, Q-ICP:MS                                       | 135       |
| Fe-carb(seq)          | 143           | SeqA(RoomTemp)         | Sodium acetate extraction, 48hr, room temperature                   | 1M sodium acetate solution buffered with acetic acid to pH 4.5 for 48 hours, at room temperature                                                                                                          | ICP:MS                                              | 59        |
| Fe-ox(seq)            | 4             | SeqB                   | Sodium dithionite extraction, 2hr (Poulton and Canfield 2005)       | 2 hrs with 50g/L sodium dithionite solution buffered with 0.35M acetic acid and 0.2M sodium citrate to pH4.8                                                                                              | AAS, FSP, ICP:ES, ICP:MS, N/A, Q-ICP:MS, QQQ-ICP:MS | 15613     |
| Fe-ox(seq)            | 30            | SeqB(6h)               | Sodium dithionite extraction, 6hr                                   | Citrate-buffered (pH 4.8) sodium dithionite solution, 6hr (modified step in Poulton and Canfield 2005 sequential extraction)                                                                              | AAS                                                 | 201       |
| Fe-mag(seq)           | 5             | SeqC                   | Ammonium oxalate extraction, 6hr (Poulton and Canfield 2005)        | 6hrs with 0.2M ammonium oxalate and 0.17M oxalic acid solution buffered with ammonium hydroxide to pH 3.2                                                                                                 | AAS, FSP, ICP:ES, ICP:MS, N/A, Q-ICP:MS, QQQ-ICP:MS | 15719     |
| Fe-py                 | 13            | CRS                    | Chromous chloride reduction (Canfield et al. 1986)                  | Heated with 6M HCl and chromium choride under anoxic conditions, sulfur trapped by silver nitrate, precipitated as silver sulfide.                                                                        | EA-CF-IRMS, STOICH                                  | 15273     |
| Fe-py                 | 210           | Lord1982               | Pyrite sensu Lord 1982                                              | Pretreatment with citrate-bicarbonate-dithionite solution, followed by a hydrofluoric-boric acid solution, quantitatively dissolved in quartz-distilled nitric acid, atomic absorption spectrophotometry. | ICP:ES                                              | 5         |
| Fe-py                 | 19            | CB                     | Combustion/ashing                                                   | Combustion/ashing                                                                                                                                                                                         | STOICH                                              | 38        |
| Fe-AVS                | 18            | AVS_HCl(6N/hot)\_SnCl2 | Hot 6N HCl acid-volatile sulfur extraction (Rice et al. 1993)       | Hot 6N HCl and SnCl2 method of Rice et al. (1993)                                                                                                                                                         | STOICH                                              | 10        |
| Fe-AVS                | 154           | AVS_HCl(6N)            | 6N HCl distillation for acid volatile sulfur                        | 6M HCl distillation to extract acid volatile sulfur such as pyrrhotite, sphalerite, mackinawite, greigite                                                                                                 | STOICH                                              | 22        |
| Fe-HCl, Fe-py         | 6             | HCl(12N/1min/boil)     | Boiling 12N HCl for 1min (Berner 1970)                              | Boiled for 1min in concentrated HCl, method of Berner 1970.                                                                                                                                               | AAS, CAT, FSP, ICP:MS, N/A                          | 698       |
| Fe-AVS, Fe-HCl, Fe-py | NULL          | NULL                   | NULL                                                                | NULL                                                                                                                                                                                                      | CS-EA, N/A                                          | 282       |
