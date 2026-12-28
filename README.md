# Football transfers in Europe as a spatial network

A university project in spatial data analysis. It turns the European transfer market into a **graph on a map**: clubs are nodes placed at their stadiums, and transfers are the edges between them. The report itself is in Polish.

![Network of transfers between clubs](figures/mapa_sieci.png)

**Scope:** 177 clubs and 1,393 transfers between first-division clubs of England, Spain, Germany, Italy, France and Poland, seasons 2021/22 to 2025/26.

## Questions and findings

1. **Are the best-connected clubs also the biggest spenders?** Mostly not. The five best-connected clubs are all Italian (Monza, Salernitana, Empoli, Como, Genoa), while four of the five biggest spenders are English.
2. **Are transfers local or long-distance?** Mostly moderate: the median distance is 357 km, 41% are under 300 km and 11% are over 1,000 km.
3. **Do clubs form trading communities?** Yes. The Louvain algorithm finds 5 communities that largely follow national leagues (modularity 0.59).
4. **Which countries are net buyers?** England spends about €123M more than it earns. France (€70M) and Spain (€49M) earn the most on balance.

| Communities of clubs | Balance by country (red = net buyer) |
|---|---|
| ![Club communities](figures/mapa_wspolnoty.png) | ![Transfer balance by country](figures/kartogram_bilans.png) |

**Limitation:** only transfers where both clubs play in the analysed leagues are counted, and missing fees lower the totals.

## Files

| Path | Contents |
|---|---|
| `report.qmd` | Main report (Quarto), rendered to HTML |
| `R/01_load_clean.R` | Loads and cleans the raw transfer data |
| `R/02_geocode.R` | Finds club coordinates in OpenStreetMap (Nominatim) |
| `R/02b_fix_coords.R` | Corrects by hand the clubs that geocoding missed |
| `R/03_graph.R` | Builds the graph and network metrics |
| `R/04_analysis.R` | Answers the four research questions |
| `R/05_viz.R` | Draws the maps |
| `data/processed/` | Cleaned data and geocoding cache, enough to render the report |
| `figures/` | Generated maps and charts |
| `references.bib` | Bibliography |
| `setup.R` | Installs the required packages |
| `renv.lock`, `renv/` | Record of package versions |
| `_quarto.yml` | Report settings |

## How to run

You need R (4.2 or newer) and Quarto (1.4 or newer).

1. Clone the repository and open `AnalizaDanych.Rproj` in RStudio.
2. Install the packages: `source("setup.R")`.
3. Render the report: `quarto render`. The result appears in `_output/`.

To rebuild everything from raw data, download [Football Data from Transfermarkt](https://www.kaggle.com/datasets/davidcariboo/player-scores) from Kaggle, put `transfers.csv`, `clubs.csv` and `competitions.csv` in `data/raw/`, then run the scripts in `R/` in numerical order. Raw data is not stored in this repository.

## Authors

Antoni Handschuh and Antoni Mirkowski

Tools: R, `sf`, `igraph`, `tidyverse`, `tidygeocoder`, `rnaturalearth`, Quarto
