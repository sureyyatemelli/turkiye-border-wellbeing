# Border Accessibility, Economic Activity, and Environmental Wellbeing: Evidence from Türkiye’s European Frontier

## Project Overview

This repository contains the data-processing workflow, analytical notebooks, statistical results, and publication outputs associated with the study of border accessibility, local economic activity, and environmental wellbeing along Türkiye’s European frontier.

The analysis covers Edirne, Kırklareli, and Tekirdağ provinces and uses a balanced panel of 18,919 spatial grid cells at a 1 × 1 km resolution, observed annually from 2014 to 2025 (227,028 grid-year observations).

Border accessibility is measured using road-network travel time, road-network distance, and Euclidean distance to international border crossings. Local economic activity is proxied by VIIRS nighttime light intensity, while environmental wellbeing is measured using a satellite-based Environmental Wellbeing Index (EWI) combining greenness, a thermal component, and air quality.

The empirical framework incorporates district and year effects, Conley spatial HAC standard errors, alternative accessibility measures, and robustness checks.

## Repository Structure

- `notebooks/`: Sequential data-processing, index-construction, spatial-analysis, robustness, and publication-output notebooks.
- `data/raw/`: Raw spatial boundaries and border-crossing data.
- `data/interim/`: Intermediate datasets, metadata, and quality-control outputs.
- `data/processed/`: Processed satellite indicators and grid-year datasets.
- `figures/`: Quality-control and supplementary figures.
- `tables/`: Main estimation results and supplementary robustness tables.
- `outputs/`: Model summaries, spatial diagnostics, and publication-ready tables and figures.

## Terminology and Variable Naming

The terminology used in the revised manuscript has been harmonized with the conceptual scope of the study. Legacy variable names and selected filenames are retained to ensure backward compatibility with the archived datasets and the original computational workflow.

| Legacy variable | Interpretation in the revised manuscript |
|---|---|
| `swi_main` | Environmental Wellbeing Index (EWI), main winsorized specification |
| `swi_raw` | Non-winsorized EWI, robustness specification |
| `mean_swi` | Grid-level mean EWI |
| `wb_greenness` | Greenness component |
| `wb_thermal` | Thermal component (negative standardized summer daytime land surface temperature) |
| `wb_air` | Air-quality component (negative standardized aerosol optical depth) |
| `ln_viirs` | Proxy for local economic activity, ln(1 + VIIRS radiance) |

The thermal component measures satellite-observed surface heat conditions rather than perceived thermal comfort. The EWI captures the objective environmental dimension of wellbeing rather than subjective wellbeing or overall quality of life.

These terminology updates do not alter the construction of the indicators, the underlying data, the empirical specifications, or the estimation results.

## Data Availability

The processed grid-year dataset underlying this study is publicly available through Zenodo.

**DOI:** [Insert Zenodo DOI]

The archived dataset and the analytical notebooks provided in this repository enable the reproduction of the empirical results reported in the manuscript.

## Reproducibility

The notebooks are organized sequentially, from spatial data preparation and satellite indicator processing to index construction, spatial econometric analysis, robustness checks, and publication outputs.

The publication outputs correspond to the revised manuscript, which contains three main tables and three figures. Robustness results for alternative accessibility measures are incorporated into Table 2.
