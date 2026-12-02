# NYC Urban Data Analysis

## Project Overview

This Tableau project analyzes recycling collection, reported rat sightings, and waste generation across New York City's boroughs and community districts. It includes **six visualizations across three interactive workbooks** to compare locations and highlight differences in urban environmental data.

## Interactive Tableau Dashboards

Open any Tableau Public link below to explore the visualizations. For workbooks with multiple views, use the sheet tabs to switch between charts.

### 1. NYC Recycling Collection — <https://public.tableau.com/app/profile/atabek.rysbekov/viz/NYCRecyclingCollection/NYCRecyclingCollectionbyBorough#2>

This dot chart compares **metal, glass, and plastic (MGP) recycling** collected by borough in September 2011. **Queens ranked first (5,483 tons)**, followed by **Brooklyn (5,234 tons)**, while **Staten Island collected the least (1,591 tons)**.

![MGP recycling collection by NYC borough](Figures/recycling-collection.png)

### 2. NYC Rat Sightings (2010–2013) — <https://public.tableau.com/app/profile/atabek.rysbekov/viz/NYCRatSightings20102013/RatSightingsHeatmap20102013#4>

Three views compare reported rat sightings across boroughs and years. **Brooklyn had the highest counts in 2010–2012**, while **Staten Island had the lowest**. The sharp decrease in 2013 may reflect incomplete data rather than an actual decline in sightings.

**Rat sightings by borough and year:** grouped bars compare boroughs within each year.

![Rat sightings by borough and year](Figures/rat-sightings-by-year.png)

**Annual rat sightings:** stacked bars show each borough's contribution to the yearly total.

![Annual rat sightings by borough](Figures/annual-rat-sightings.png)

**Rat sightings heatmap:** a highlight table uses color intensity to compare reported counts.

![Rat sightings heatmap](Figures/rat-sightings-heatmap.png)

### 3. NYC Recycling & Waste Analysis — <https://public.tableau.com/app/profile/atabek.rysbekov/viz/NYCRecyclingWasteAnalysis/Paper-to-MGPRecyclingRatiobyDistrict#3>

This workbook compares recycling composition and non-recyclable waste across community districts using calculated fields and rankings.

**Paper-to-MGP recycling ratio:** `SUM(PaperTonsCollected) / SUM(MGPTonsCollected)` measures paper recycling relative to metal, glass, and plastic. **Brooklyn Community District 12 ranked highest (2.3)**, with several Manhattan districts also near the top.

![Paper-to-MGP recycling ratio by community district](Figures/paper-to-mgp-ratio.png)

**Non-recyclable waste per person:** sanitation records were combined with district population data to estimate pounds of non-recyclable trash per person. **Staten Island Community District 3 ranked highest (61.0 lb per person)**, while **Manhattan Community District 1 ranked lowest (19.8 lb per person)** in this analysis.

![Non-recyclable waste per person by community district](Figures/waste-per-person.png)

## Data & Methods

Built in **Tableau** using NYC sanitation collection records, reported rat sightings, and community-district population data. Methods include data-source matching, filtering, calculated fields, sorting, and `INDEX()` rankings. Findings describe patterns in the provided datasets and do not establish their causes.
