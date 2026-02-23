# rye-bgc

Climate controls on cereal rye cover crop carbon input quantity and quality across the eastern United States.

## Overview

Secondary analysis of the [Huddell et al. (2024) U.S. cereal rye winter cover crop growth database](https://doi.org/10.1038/s41597-024-02996-9) — 5,695 biomass observations across 118 sites, 24 states, 2001-2022. The dataset is a data descriptor with no empirical analysis; no published work has used it for modeling.

The core question: does climate (parameterized as thermal time) predict not just how much cover crop biomass is produced, but the biogeochemical quality of that carbon input? Cereal rye terminated early (low GDD, low C:N) represents a fundamentally different substrate for soil C cycling than rye terminated late (high GDD, high C:N).

## Data sources

- **Huddell et al. (2024)** — Biomass, C:N ratio, growth stage, planting/termination dates, coordinates. DOI: 10.5061/dryad.tx95x6b3h
- **PRISM / Daymet** — Gridded daily climate (temperature, precipitation) for GDD calculation at each site-year
- **gSSURGO** (optional) — Soil texture and drainage class to fill sparse soil data in the source dataset

## Analysis plan

1. Calculate GDD (fall + spring windows) for all 5,695 observations from gridded climate
2. Model biomass = f(GDD, precipitation, management) across the full dataset
3. Model C:N = f(GDD, biomass, growth stage) for the 2,183-observation subset with tissue quality data
4. Characterize the quantity-quality tradeoff spatially across the eastern US
5. Connect to biogeochemical implications (POM vs. MAOM partitioning via literature)

## Target outlet

Short communication — Field Crops Research or Scientific Reports.

## Key references

- Crespo et al. (2024) Field Crops Research — GDD-biomass at single Iowa site (R²=0.80)
- Finney, White & Kaye (2016) Agronomy Journal — C:N ratio drives ecosystem services (457 cites)
- Zhang, Kaye et al. (2022) Global Change Biology — Cover crop functional types affect POM vs. MAOM
- Pessotto et al. (2023, 2025) — Cardinal temperatures for cover crops; GDD-biomass models in Arkansas
