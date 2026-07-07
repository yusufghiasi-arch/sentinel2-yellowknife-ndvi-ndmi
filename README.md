# Sentinel-2 NDVI and NDMI — Yellowknife Region

This project demonstrates a reproducible Earth observation workflow for
deriving median NDVI and NDMI composites from Sentinel-2 Level-2A imagery.

## Study area

Yellowknife region, Northwest Territories, Canada.

## Analysis period

July 1 to August 31, 2025.

## Purpose

The workflow derives seasonal vegetation-greenness and moisture indicators
for cross-validation with another Earth observation experiment.

## Data

- Sentinel-2 Level-2A surface reflectance
- Microsoft Planetary Computer STAC catalogue
- Bands B04, B08, B11, and Scene Classification Layer

## Workflow

1. Search Sentinel-2 imagery through the STAC API
2. Load imagery using Stackstac
3. Mask clouds and invalid observations using SCL
4. Calculate NDVI and NDMI for each scene
5. Create pixel-level temporal median composites
6. Calculate valid-observation counts
7. Export GeoTIFF products for ArcGIS Pro

## Indices

NDVI = (B08 - B04) / (B08 + B04)

NDMI = (B08 - B11) / (B08 + B11)

## Tools

Python, Jupyter Notebook, Microsoft Planetary Computer, Pystac Client,
Stackstac, Xarray, Dask, Rioxarray, Rasterio, Pandas, and Matplotlib.

## Outputs

- Median NDVI composite
- Median NDMI composite
- Valid-observation-count raster
- ArcGIS Pro portfolio layout

## Limitations

The results represent seasonal median spectral conditions and should not be
interpreted as standalone vegetation-health, drought, wildfire, or utility-risk
classifications without additional validation and contextual data.
