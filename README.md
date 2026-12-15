# PM2.5, Neighborhood Poverty, and Asthma Emergency Visits Across California Counties

Yasaman Ebrahimi  
Date of submission: December 14, 2026

## Project Overview

This project uses CalEnviroScreen 5.0 to compare two multiple regressions for the natural log of the age-adjusted asthma emergency department visit rate. The additive model includes PM2.5, poverty, and ozone; the alternative also includes a PM2.5-by-poverty interaction. The analysis compares them using a nested-model F-test and leave-one-county-out cross-validation, and reports county-clustered uncertainty and regression diagnostics.

Project Repository: https://github.com/yasamanebrahimi-byte/Math261AProject2

## Repository Structure

- `paper2.qmd` - report, data preparation, models, validation, and figures
- `paper2.pdf` - rendered report
- `references.bib` - data, literature, and software references
- `calenviroscreen50_070126.csv` - original CalEnviroScreen data, read directly by `paper2.qmd`
- `data/calenviroscreen50_data_dictionary.pdf` - original data dictionary
- `Math 261A Project 2 Proposal.pdf` - original project proposal

## Data

The data is from the July 1, 2026 CalEnviroScreen 5.0 release from the California Office of Environmental Health Hazard Assessment (OEHHA). Each row represents a 2020 California census tract. The analysis uses the fields `tract`, `county`, `asthma`, `pm`, `pov`, and `ozone`. Files were obtained December 5, 2026.

License and usage rights: The dataset page lists "License not specified" and states "No restrictions on public use."

- Dataset page: https://publish.data.ca.gov/dataset/calenviroscreen-5-0
- CSV: https://publish.data.ca.gov/dataset/72b28c84-ceac-4886-9f71-d422470d2223/resource/c4e277e0-cf23-4a8f-b07e-c8544c5d3d2b/download/calenviroscreen50_070126.csv

## Reproducing the Report

1. Open paper2.qmd in RStudio or another Quarto-compatible R environment.
2. Download the July 1, 2026 CalEnviroScreen 5.0 as `calenviroscreen50_070126.csv` and place it in the project folder.
3. Download the required packages.
4. Render the Quarto file to PDF.

The analysis uses `tidyverse`, `ggpubr`, `sandwich`, `knitr`, and `scales` packages.

## External Resources and Generative AI

I used ChatGPT to help with making sure the citations were in the right format, and also used codex to install the dependencies for this project. I also used Grammarly to help with proofreading the text of this paper.
