# Media Framing of the EU AI Act in the Spanish Press (2021–2025)

Replication code and R pipeline for the MA thesis *Media Framing of the EU AI Act in the Spanish Press (2021–2025)* (Erasmus Mundus Joint Master in Journalism, Media and Globalisation, University of Amsterdam, 2026).

## Overview

This project examines how major Spanish newspapers (*El País*, *ABC*, and *La Vanguardia*; *N* = 192 relevant articles from a sampling pool of 464) framed the European Union Artificial Intelligence Act across three legislative phases from April 2021 to December 2025. Following Matthes and Kohring's (2008) element-based approach to media framing, 31 binary framing elements (legislative actors, issues/values, and stakeholders) are coded and grouped via Ward's hierarchical cluster analysis (`ward.D2`, Euclidean distance) into five media frames:

1. **Constraint on Surveillance**
2. **Europe's Bid for Leadership**
3. **Enforceable Rights Safeguard**
4. **Response to Big Tech**
5. **Residual**

## Repository Structure

```text
.
├── 01_data_cleaning_and_sampling.Rmd  # Factiva RTF metadata extraction & stratified sampling
├── 02_analysis.Rmd                    # Reliability checks, hierarchical clustering & figures
├── data/                              # Coded dataset & saved cluster structure (no full texts)
│   ├── Supplementary_Material_Coding_Workbook.xlsx
│   ├── cluster_assignment.csv
│   ├── hc_merge.csv
│   ├── hc_height.csv
│   ├── hc_order.csv
│   └── hc_labels.csv
├── output/
│   ├── figures/                       # Generated PNG plots (elbow, dendrogram, heatmap, phase trends)
│   └── tables/                        # Generated CSV summary & cross-tabulation tables
└── README.md
```

## Data Availability & Copyright Notice

In compliance with newspaper copyright and Factiva licensing agreements, **raw full-text news articles and `.rtf` exports are not included** in this repository. Only anonymized article IDs, human-coded variables, and derived clustering outputs are provided for full analytical reproducibility.

## How to Reproduce

1. Clone this repository and open the project root in RStudio.
2. Install the required R packages:
   ```r
   install.packages(c(
     "striprtf", "stringr", "dplyr", "readr", "lubridate", "tidyr",
     "readxl", "ggplot2", "scales", "irr", "dendextend", "showtext"
   ))
   ```
3. **Corpus & Sampling (`01_data_cleaning_and_sampling.Rmd`):** Documents how raw Factiva `.rtf` exports are parsed into metadata and how the stratified random sample (plus 15% reliability subsample, `set.seed(20260510)`) is drawn.
4. **Analysis & Figures (`02_analysis.Rmd`):** Place the coded Excel workbook and clustering CSVs in `data/`, then knit `02_analysis.Rmd` to HTML. All tables and figures will be exported automatically to `output/tables/` and `output/figures/`.

## Note on Numerical Reproducibility

Because binary indicator matrices contain numerous tied Euclidean distances, Ward's hierarchical clustering can produce minor tie-breaking differences across operating systems and R builds. To guarantee exact replication of the thesis figures and tables, the exact dendrogram structure (`hc_*.csv`) and article-level assignments (`cluster_assignment.csv`) are included in `data/`.

## Citation

Wang, R. (2026). *Media Framing of the EU AI Act in the Spanish Press (2021–2025)* [Master's thesis, University of Amsterdam].
