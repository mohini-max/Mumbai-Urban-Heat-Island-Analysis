# 🌍 Mumbai Urban Heat Island Analysis

## Project Overview
Satellite-based analysis of urban heat, vegetation cover,
built-up areas, and population distribution across Mumbai.

## Objectives
- Analyze land surface temperature (LST).
- Calculate vegetation cover using NDVI.
- Identify potential urban greening-priority areas.

## Datasets
- Landsat 8 Collection 2 Level-2 (USGS)
- Sentinel-2 Level-2A
- ESA WorldCover 2021
- WorldPop Population Data (2020)
- Mumbai Administrative Boundaries

## Tools
Python, Google Colab, Rasterio, GeoPandas,
NumPy, Matplotlib.

## Methodology
1. Processed Landsat imagery for land surface temperature.
2. Created an NDVI mosaic from four Sentinel-2 tiles.
3. Aligned land-cover and population datasets.
4. Combined indicators into a weighted priority score.

## Results
- Achieved 97.66% NDVI coverage of valid LST pixels.
- Generated a preliminary urban greening-priority map.

## Final Priority Map

![Mumbai Tree-Plantation Priority Map](mumbai_tree_priority_final.png)

## Limitations
Priority weights are illustrative. The map does not
identify verified tree-planting sites.

## Author
Mohini Thakar | BSc Geoinformatics
