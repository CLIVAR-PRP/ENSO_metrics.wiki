## eq_SST_sea_cycle: zonal structure of the amplitude of the mean seasonal cycle of SST in the equatorial Pacific
### Description:
Computes the zonal root mean square error (RMSE) of of equatorial Pacific (150°E-90°W) amplitude (standard deviation) of the mean annual cycle (zonal 5°S-5°N average) sea surface temperature (SST) between model and observations (the time averaging creates a 12 months mean annual cycle time series from which the standard deviation is computed)
### [Reference observations:](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/Reference-Observations)
TropFlux 1979-2018 (main)

20CRv2 1871-2012, ERA-Interim 1979-2018, ERSSTv5 1854-2018, HadISST 1870-2018, NCEP2 1979-2018
### [Region:](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/Reference-Regions)
equatorial Pacific
### Regridding:
model and observations regridded toward a generic 1°x1° grid (using cdms esmf linear method)
### Steps (computation):
 - detrending (if applicable)
 - mean annual cycle computation
 - standard deviation computation
 - regridding (if applicable)
 - meridional average
 - RMSE computation
### Time frequency:
monthly
### Units:
°C
### Variable name:
sea surface temperature (SST)
### Dive down Level 1:
The first level shows the diagnostic used to compute the metric and highlight the main differences between the model and the reference
<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_perf_CNRM-CM5_r1i1p1_SeasonalSstLonRmse_diagnostic_divedown01_v2.png" width="10000">
**Figure 1**: bias in the zonal structure of the amplitude of the mean seasonal cycle of sea surface temperature (SST) in the equatorial Pacific (5°S-5°N averaged). The black and blue curves show respectively the reference and the model. The metric derived is the zonal RMSE between the model curve and the reference curve
### Dive down Level 2:
The second level shows the broader picture to better understand the spatial pattern of the bias: the map of the amplitude of the mean seasonal cycle in the equatorial Pacific
<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_perf_CNRM-CM5_r1i1p1_SeasonalSstLonRmse_diagnostic_divedown02.png" width="10000">
**Figure 2**: bias of the amplitude of the mean seasonal cycle of sea surface temperature (SST) in the equatorial Pacific. The left and right maps show respectively the reference and the model
### Dive down Level 3:
The third level shows the zonal structure of the mean seasonal cycle in a Hovmöller diagram
<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_perf_CNRM-CM5_r1i1p1_SeasonalSstLonRmse_diagnostic_divedown03.png" width="10000">
**Figure 3**: zonal structure of the mean seasonal cycle of sea surface temperature (SST) in the equatorial Pacific (5°S-5°N averaged). The left and right maps show respectively the reference and the model