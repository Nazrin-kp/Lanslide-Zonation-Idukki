# Landslide Susceptibility Mapping, Idukki District, Kerala

A landslide susceptibility map of Idukki District, Kerala, built with GIS, remote sensing and the Analytical Hierarchy Process (AHP), and checked against 2,185 mapped landslides from the 2018 Kerala monsoon (AUC = 0.74).

![Landslide susceptibility map of Idukki District](outputs/figures/Landslide_Susceptibility_Map_v2.png)

---

## Study Area

Idukki District, in the Western Ghats of Kerala. The terrain is mountainous and landslides are mostly rainfall induced.

---

## Method

Six factors were combined using AHP weights:

| Factor | Weight |
| :---- | :---- |
| Slope | 0.367 |
| Rainfall | 0.232 |
| Drainage density | 0.137 |
| Land use / land cover | 0.128 |
| NDVI | 0.081 |
| Aspect | 0.055 |

Steps:

1. Prepare the DEM and derive slope and aspect
2. Derive drainage density from the stream network
3. Prepare NDVI, land cover and rainfall layers
4. Align all layers to the same grid and score each factor from 1 (low) to 5 (high)
5. Compute AHP weights (consistency ratio 0.012, below the 0.10 limit)
6. Combine the weighted layers into a Landslide Susceptibility Index
7. Classify the index into five classes (Very Low to Very High, 20% of the district each)
8. Validate against the 2018 landslide inventory

All processing was done in Python (Google Colab), and QGIS was used to view and check the layers.

The weights and scores are expert judgement. Lithology was considered but left out, because the available geological sheet (58C13) did not cover the whole district.

---

## Data

| Layer | Source | Resolution |
| :---- | :---- | :---- |
| Elevation (DEM) | SRTM, from USGS EarthExplorer | About 30 m |
| NDVI | Sentinel-2 Level-2A (31 March 2024), Google Earth Engine | 10 m |
| Land cover | ESA WorldCover 2021 (v200), Google Earth Engine | 10 m |
| Rainfall | WorldClim V1, BIO12 (annual precipitation), Google Earth Engine | About 1 km |
| District boundary | geoBoundaries ADM2 (India) | Vector |
| Landslides (validation) | van Westen (2020), DANS | Points |

All layers were aligned to the DEM grid (about 30 m) before analysis.

Landslide inventory: van Westen, C.J. (2020). *Landslide inventory of the 2018 monsoon rainfall in Kerala, India.* DANS. [https://doi.org/10.17026/DANS-X6C-Y7X2](https://doi.org/10.17026/DANS-X6C-Y7X2) (CC BY 4.0). See also Hao et al. (2020), *Earth System Science Data*, 12, 2899.

---

## Validation

The map was checked against 2,185 landslides from the 2018 inventory, using the AUC (area under the ROC curve) and the frequency ratio (landslide share divided by area share, where above 1 means more landslides than expected by chance).

| Class | Landslides (%) | Area (%) | Frequency Ratio |
| :---- | :---- | :---- | :---- |
| Very Low | 3.6 | 20 | 0.18 |
| Low | 7.2 | 20 | 0.36 |
| Moderate | 13.9 | 20 | 0.70 |
| High | 25.4 | 20 | 1.27 |
| Very High | 49.9 | 20 | 2.49 |

- **AUC = 0.74**, which is acceptable agreement.
- The High and Very High classes cover 40% of the area and contain about 75% of the landslides.

![ROC curve and frequency ratio by class](outputs/figures/AHP_validation.png)

---

## Limitations

- The inventory covers a single event (2018).
- Many landslides are road cut and slope cut failures, so part of the pattern reflects human disturbance.
- The layers come from different years, and rainfall is a long-term average, so the map does not capture the 2018 rainfall itself.
- Soil depth, curvature and complete lithology are not included.

This map is indicative and is not a substitute for a site level geotechnical investigation.

---

## Repository and How to Run

```
notebooks/   01 to 06 (data preparation), 07 (model), 08 (validation)
outputs/     rasters, aligned rasters, figures and result tables
```

Notebooks 01 to 06 document how each layer was prepared. The processed layers are in the `outputs` folder of this repository. To reproduce the susceptibility model and its validation, copy `outputs` to Google Drive in a folder named `Landslide-Hazard-Zonation`, mount Drive in the notebook, and run notebook 07, then 08. Notebook 08 also needs the 2018 landslide inventory from the DANS link above.

---

## Future Work

- Add dynamic rainfall and soil moisture, so the map changes with the weather
- Add curvature, soil depth and distance to roads and streams
- Include lithology with complete geological data
- Compare AHP with a machine learning model using spatial cross validation

---

## Author

**Nazrin Khan P**, B.Tech Civil Engineering, Cochin University of Science and Technology (CUSAT)
