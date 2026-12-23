# Neonicotinoids in freshwater

Which pesticides appeared most often in the monitoring records? The [site workbook](Sites.xlsx) contains **47 site-year records from 29 distinct sites** across 2020, 2021 and 2022. Clothianidin appears in 42 records and imidacloprid in 34.

[Summary workbook](Summary.xlsx) · [Site records](Sites.xlsx) · [Interactive map file](neonicotinoid_sites_map.html) · [Charts](#charts)

## How to read the results

The dataset covers five neonicotinoids measured through liquid chromatography and mass spectrometry (LC-MS). A site can appear in several years and a single record can contain several compounds. Detection counts therefore overlap.

| Compound | Site-year records with a detection |
| --- | ---: |
| Clothianidin | 42 |
| Imidacloprid | 34 |
| Thiamethoxam | 6 |
| Thiacloprid | 3 |
| Acetamiprid | 1 |

To reproduce the counts, split the **Names of neonicotinoids found** column in `Sites.xlsx` at commas, trim spaces and count each compound once per site and year. Use **Site ID** to count distinct locations. The counts describe the supplied records. They are unsuitable for estimating prevalence across all UK waters.

## Concentrations and locations

A detection and an exceedance answer different questions. The [exceedance table](Top%2010%20sites%20by%20EQS%20exceedance.xlsx) compares reported concentrations with the annual average environmental quality standard used in the workbook. The [compound count table](Top%2010%20sites%20by%20number.xlsx) ranks records by the number of compounds detected.

Download the [HTML map](neonicotinoid_sites_map.html) and open it in a browser to explore locations. The map may require internet access for tiles.

## Charts

![Monitoring records ranked by exceedance in the supplied analysis](Bar.png)

[Concentration distributions](boxplot.png) · [Correlation matrix](correlation.png)

## Data and scope

The 2024 analysis used Environment Agency monitoring records summarised by The Rivers Trust and Wildlife and Countryside Link. Source materials included `5_neonics_summary_web_sept_2023.xlsx` and `Neonic_research_individual_chemicals_summary_web_sept_2023.docx`.

The original work used pandas, Folium and exploratory Monte Carlo simulation. This repository contains the workbooks, charts and map. The simulation code and validation split are unavailable here, so the results above are limited to observations that can be checked in the workbooks.
