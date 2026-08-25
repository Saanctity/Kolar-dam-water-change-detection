# Kolar Dam Water Change Detection — Madhya Pradesh (Sentinel-2)

Tracking surface water extent of Kolar Dam reservoir, near Bhopal, Madhya Pradesh, from 2019–2025 using Sentinel-2 satellite imagery and NDWI, and testing whether the pattern is explained by rainfall.

## Problem

Reservoir surface area is a practical, remotely-observable proxy for water stress — Kolar Dam alone supplies roughly 60% of Bhopal city's drinking water, so tracking how much its extent varies year to year gives an early, low-cost signal for water security planning, without needing ground sensors. This project tests whether satellite-derived water extent can be explained by rainfall, or whether it points to other structural factors worth investigating further.

## Data

- **Source:** Sentinel-2 Surface Reflectance (COPERNICUS/S2_SR_HARMONIZED), accessed via Google Earth Engine
- **Region:** Kolar Dam reservoir, Sehore district, MP (~22.96°N, 77.31°E) — AOI manually drawn over the full reservoir extent to avoid clipping its irregular, branching shape
- **Time points:** 2019, 2021, 2023, 2025, all sampled within ±15 days of May 15 (pre-monsoon) to compare years at the same point in the seasonal cycle — this captures each year's *low point*, i.e. how much water survived the dry season, which is the more policy-relevant number for drinking-water security than a post-monsoon peak
- **Supplementary:** CHIRPS daily rainfall, aggregated to annual totals, for correlation analysis

## Method

1. Cloud-masked Sentinel-2 median composites pulled per year via Earth Engine, filtered to <20% cloud cover per image
2. NDWI computed: `(Green − NIR) / (Green + NIR)` using bands B3/B8, thresholded at 0.1 to generate a binary water mask
3. Water surface area quantified per year (km²) via pixel-area summation over the water mask
4. Cross-referenced against rainfall — with a one-year lag correction: a May reading reflects the *prior* year's monsoon (June–Sept), not that calendar year's rainfall, so each water-extent value is compared against the previous year's total rainfall rather than the same year's

## Results

![Water surface area over time](water_area_timeseries.png)
![Water area vs rainfall](water_vs_rainfall.png)

Water surface area was 4.86 km² in 2019, then rose and stabilized in the 13–15 km² range for 2021 (13.31), 2023 (13.20), and 2025 (15.40). Against naive same-year rainfall, this pattern looked inverted — 2019 had the *highest* rainfall of the four years but the lowest water extent. Applying the one-year lag (comparing each May reading to the prior year's total rainfall) resolved this: 2019's low water extent corresponds to 2018's low rainfall (1052mm, the lowest in the set), while 2021, 2023, and 2025 all follow years of higher, more comparable rainfall (1355–1902mm). The corrected relationship is consistent with rainfall-driven reservoir recovery, and the lag correction itself is a useful methodological finding — same-year rainfall would have given a misleading, inverted read.

## Limitations

- NDWI threshold (0.1) was manually tuned by visual inspection, not statistically optimized — turbid or shallow water can be misclassified
- AOI was hand-drawn based on visual inspection of one basemap, not sourced from an official reservoir boundary/shapefile
- Only 4 time points (2019, 2021, 2023, 2025), each a single seasonal snapshot — intermediate years and within-year variation aren't captured
- Rainfall was averaged over the AOI's bounding box, not the reservoir's actual upstream catchment — the catchment (508 km²) extends well beyond the AOI used for water extent
- No ground-truth validation (e.g. no in-situ reservoir level records to cross-check against)
- Single reservoir — the rainfall-lag relationship found here isn't yet validated on other water bodies

## Stack

Google Earth Engine (Python API), geemap, NumPy, Matplotlib

## Reusability

The pipeline (cloud masking → NDWI → thresholding → area quantification → rainfall correlation) is not specific to Kolar Dam — pointing it at a different water body requires only: (1) a new hand-drawn AOI over the target reservoir, and (2) a quick visual check that the NDWI threshold still cleanly separates water from land, since turbidity varies by water body.

## Possible extensions

- Run Segment Anything on image crops for automated water body segmentation, benchmark against the NDWI threshold method
- Extend to multiple MP reservoirs for a regional water-stress index
- Incorporate Sentinel-1 SAR data for cloud-independent monitoring, removing the cloud-cover constraint on image availability
- Source rainfall against the actual upstream catchment geometry rather than the AOI bounding box
