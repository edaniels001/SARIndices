# Sentinel-1 SAR vegetation indices: one scene vs. a 3-scene average

**Study area:** forest near Houghton / Keweenaw Bay, Michigan

**Data:** Sentinel-1 IW GRD dual-polarization (VV + VH) scenes from the Copernicus Data Space Ecosystem and the Copernicus 30 m DEM (COP30) from OpenTopography.org

**Processing:** ArcGIS Pro Image Analyst (`arcpy.ia`)

The program does the following:

1. Searches Copernicus for Sentinel-1 scenes over the study area (for only one relative orbit, so every date has the same viewing geometry)
2. Downloads the first 3 scenes and a DEM for the area of interest
3. Processes each scene: orbit correction, thermal noise removal, radiometric calibration, radiometric terrain flattening, despeckle, geometric terrain correction, and clips to the study area
4. Computes two radar vegetation indices from the **VV** and **VH** backscatter (linear power):

   $$RVI = \frac{4\,VH}{VV + VH} \qquad\qquad RFDI = \frac{VV - VH}{VV + VH}$$

   RVI is high where the signal is depolarized by many randomly oriented scatterers (leaves, branches: dense vegetation) and low over smooth surfaces such as open water. RFDI is large for surfaces that mostly reflect in VV (bare or smooth) and smaller for vegetation. With only two polarizations, $RVI = 2 - 2\,RFDI$, so the two indices carry the same information in a different scale.
5. Compares the indices from one scene with the indices from the average of 3 scenes

SAR images have *speckle*, a grainy noise that comes from the radar imaging process and not from the ground. Speckle is different in every acquisition, but the ground (a forest in summer) barely changes between dates 6 days apart. Averaging N scenes will reduce the noise by about $\sqrt{N}$.

You will need to create a .env file in the same directory as this script with the following variables: 
CDSE_CLIENT_ID, CDSE_CLIENT_SECRET, OPENTOPO_API_KEY, CDSE_USERNAME, CDSE_PASSWORD
