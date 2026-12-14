# Roosevelt Elk (*Cervus canadensis roosevelti*): A Quantitative Ecology and Species Distribution Research Project

**Project status:** Ongoing
**Study region:** California, Oregon, and Washington, USA  
**Primary species:** Roosevelt elk (*Cervus canadensis roosevelti*)  
**Data source:** [Global Biodiversity Information Facility (GBIF)](GBIF.org (22 August 2026) GBIF Occurrence Download https://doi.org/10.15468/dl.ykkrmq)  
**Tools:** R, RStudio, Quarto, `tidyverse`, `sf`, `terra`, and QGIS (planned)

---

## 1. Project Overview

This project investigates the geographic distribution and environmental ecology of Roosevelt elk (*Cervus canadensis roosevelti*) across the western United States.

The project began with the acquisition, cleaning, validation, and exploratory analysis of biodiversity occurrence records obtained from the Global Biodiversity Information Facility (GBIF).

The initial phase focuses on understanding the quality, taxonomic consistency, spatial distribution, temporal coverage, and geographic limitations of the available occurrence data. This provides a reproducible foundation for subsequent ecological analyses.

The next phase will integrate environmental and anthropogenic predictors, including climate, vegetation, topography, and human disturbance, to investigate their relationships with Roosevelt elk occurrence patterns.

Ultimately, the project aims to develop a quantitative ecological framework that can contribute to understanding species distributions, environmental associations, and potential conservation implications under changing environmental conditions.

## 2. Research Objectives

The project is being developed around the following objectives:

1. Compile and validate Roosevelt elk occurrence records from GBIF.
2. Investigate spatial and temporal patterns in the available occurrence records.
3. Assess coordinate uncertainty, taxonomic consistency, and potential sampling limitations.
4. Integrate environmental predictors, including climate, vegetation, and topography.
5. Investigate relationships between environmental conditions and Roosevelt elk occurrence.
6. Develop and evaluate appropriate species distribution models (SDMs).
7. Explore the potential implications of environmental change for Roosevelt elk conservation.

Objectives involving environmental relationships and SDMs are planned research directions and have not yet been completed.

## 3. Study Area

The primary study region comprises three states in the western United States:

- California
- Oregon
- Washington

The initial GBIF dataset also contained a small number of records from Alaska. These records were retained in the broader validated dataset but excluded from the primary spatial analysis because the main study area was restricted to the contiguous western states.

The final spatial analysis dataset contains **4,064 focal-taxon occurrence records** across California, Oregon, and Washington.

## 4. Data and Sources

### Biodiversity occurrence data

The primary biodiversity dataset was obtained from GBIF.

The original download included records associated with two taxonomic interpretations:

- *Cervus canadensis*
- *Cervus elaphus*

The records were examined using their taxonomic classifications and verbatim scientific names. The focal analysis subsequently retained records interpreted as *Cervus canadensis*, with the Roosevelt elk subspecific designation preserved in the original occurrence information.

### Future environmental datasets

The following environmental datasets are being considered for subsequent research phases:

| Environmental component | Potential variables |
|---|---|
| Climate | Temperature, precipitation, seasonality |
| Topography | Elevation, slope, terrain ruggedness |
| Vegetation | NDVI, vegetation productivity, forest cover |
| Land cover | Forest, shrubland, grassland, developed areas |
| Human disturbance | Roads, settlements, human footprint |
| Conservation | Protected-area coverage and spatial relationships |

Specific datasets, spatial resolutions, and temporal periods will be selected after evaluating their ecological relevance and suitability for the research questions.

## 5. Current Workflow and Progress

The initial occurrence-data workflow has been completed through six Quarto documents.

| File | Description | Status |
|---|---|---|
| `01_data_import.qmd` | GBIF data acquisition and import | Completed |
| `02_data_cleaning.qmd` | Data cleaning, standardization, and preparation | Completed |
| `03_data_validation.qmd` | Taxonomic and occurrence-data validation | Completed |
| `04_exploration.qmd` | Exploratory and descriptive data analysis | Completed |
| `05_analysis.qmd` | Spatial processing, validation, and preparation of the analysis dataset | Completed |
| `06_results.qmd` | Descriptive and spatial results | Completed |

### Key preliminary findings

The initial workflow established the following:

- Original occurrence dataset: 4,120 records.
- Focal taxon: 4,071 records interpreted as *Cervus canadensis*.
- Records with complete geographic coordinates in the focal dataset: 4,071.
- Final primary spatial analysis dataset: 4,064 records.
- Primary study states: California, Oregon, and Washington.
- Final spatial reference system: EPSG:5070 (NAD83 / Conus Albers).
- Coordinate uncertainty was assessed and classified.
- Spatial validation was conducted against state boundaries.

These findings describe the available occurrence records and their data characteristics. They should not be interpreted as estimates of population abundance or habitat suitability.

## 6. Planned Research Development

The project will progress from descriptive occurrence-data analysis towards environmental modelling.

### Phase I — Biodiversity data preparation

**Status: Completed**

- GBIF data acquisition.
- Data cleaning and standardization.
- Taxonomic validation.
- Spatial and temporal exploration.
- Coordinate uncertainty assessment.
- Spatial data preparation.

### Phase II — Environmental data integration

**Status: Planned**

- Acquire climate datasets.
- Obtain digital elevation models (DEM).
- Derive relevant topographic variables.
- Integrate vegetation and land-cover datasets.
- Investigate human disturbance and accessibility.
- Harmonize spatial resolutions, projections, and temporal coverage.

### Phase III — Ecological analysis and modelling

**Status: Planned**

Potential analytical approaches include:

- Species distribution modelling.
- Presence-background modelling.
- Environmental predictor assessment.
- Spatially explicit statistical modelling.
- Model comparison and evaluation.
- Spatial cross-validation and uncertainty assessment.

The final modelling framework will be determined by the research questions, data characteristics, and suitability of the available occurrence and environmental datasets.

### Phase IV — Ecological interpretation and conservation implications

**Status: Planned**

- Interpret environmental associations.
- Investigate potential distribution patterns.
- Examine conservation-relevant geographic patterns.
- Evaluate model uncertainty and limitations.
- Develop research outputs suitable for scientific publication.

## 7. Methodological Considerations

An important consideration in this project is that GBIF occurrence records represent documented observations, not a complete representation of species distribution.

The absence of an occurrence record at a location does not establish the absence of Roosevelt elk.

Consequently, future modelling will need to consider:

- Uneven sampling effort.
- Spatial clustering of occurrence records.
- Observer accessibility and collection bias.
- Coordinate uncertainty.
- Taxonomic and data-source differences.
- Temporal compatibility between occurrence records and environmental predictors.
- Spatial autocorrelation and model validation.

These considerations will guide the selection of appropriate statistical and species distribution modelling approaches.

## 8. Tools and Technologies

The project is being developed using an open and reproducible ecological data-science workflow.

| Tool | Application |
|---|---|
| R | Data processing and statistical analysis |
| RStudio | R development environment |
| Quarto | Reproducible analytical documentation |
| `tidyverse` | Data manipulation and visualization |
| `sf` | Vector-based spatial analysis |
| `terra` | Planned raster and environmental data processing |
| QGIS | Planned spatial visualization and GIS analysis |
| Git and GitHub | Version control and project documentation |

## 9. Repository Structure

The repository is organized around sequential analytical stages.

```text
USA-Roosevelt-Elk/
│
├── 01_data_import.qmd
├── 02_data_cleaning.qmd
├── 03_data_validation.qmd
├── 04_exploration.qmd
├── 05_analysis.qmd
├── 06_results.qmd
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── environmental/       # Planned
│
├── outputs/
│   ├── figures/
│   └── tables/
│
├── README.md
└── .gitignore
```

*The directory structure above represents the intended organization; actual folders and files may evolve as the project develops.*

## 10. Project Philosophy

This project is being developed as a progressive quantitative ecology research exercise, emphasizing reproducibility, methodological transparency, ecological reasoning, and appropriate statistical inference.

Rather than beginning with a complex predictive model, the workflow starts by understanding the biodiversity data, assessing its limitations, and establishing a defensible analytical foundation.

The longer-term objective is to integrate ecological knowledge, spatial analysis, environmental data, and statistical modelling to investigate species-environment relationships.

## 11. Acknowledgements and Data Citation

Biodiversity occurrence data are sourced from the [Global Biodiversity Information Facility (GBIF)](GBIF.org (22 August 2026) GBIF Occurrence Download https://doi.org/10.15468/dl.ykkrmq).

The specific GBIF download citation and DOI will be included here once finalized. 

---

**Project status:** Ongoing — biodiversity occurrence-data preparation completed; environmental data integration and ecological modelling are the next development stages.