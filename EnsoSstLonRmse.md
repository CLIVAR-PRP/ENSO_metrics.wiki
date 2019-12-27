## Zonal structure of boreal winter SST anomalies in the equatorial Pacific
### Description:
Computes the zonal root mean square error (RMSE) of equatorial Pacific (150°E-90°W) sea surface temperature anomalies (SSTA; meridional 5°S-5°N average) during boreal winter (December value smoothed with a 5-month triangular-weighted moving average) between model and observations
### [Reference observations:](https://github.com/eguil/ENSO_metrics/wiki/Reference-Observations)
TropFlux 1979-2018 (main)

ERA-Interim 1979-2018, HadISST 1870-2018
### [Region:](https://github.com/eguil/ENSO_metrics/wiki/Reference-Regions)
Niño3.4, equatorial Pacific
### Regridding:
model and observations regridded toward a generic 1°x1° grid (using cdms esmf linear method)
### Steps (computation):
#### Niño3.4 SSTA
 - seasonal cycle removed
 - detrending (if applicable)
 - smoothed with time running average
 - spatial average
#### SSTA along the equator
 - seasonal cycle removed
 - detrending (if applicable)
 - smoothed with time running average
 - regridding (if applicable)
 - meridional average
#### ENSO pattern
 - December Niño3.4 SSTA regressed onto December SSTA along the equator
 - RMSE computation
### Time frequency:
monthly
### Units:
°C/°C
### Variable name:
sea surface temperature (SST)
### Dive down Level 1:
The first level shows the diagnostic used to compute the metric and highlight the main differences between the model and the reference.
<img src="https://github.com/eguil/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_perf_CNRM-CM5_r1i1p1_EnsoSstLonRmse_diagnostic_divedown01_v2.png" width="10000">
**Figure 1**: bias in the zonal structure of sea surface temperature (SST) in the equatorial Pacific (5°S-5°N averaged), showing mainly the cold tongue bias (usually too warm off South America and too cold further west). The black and blue curves show respectively the reference and the model. The metric, derived is the zonal RMSE between the model curve and the reference curve.
### Dive down Level 2:
The second level shows the broader picture to better understand the spatial pattern of the bias: the map of the time-mean in the equatorial Pacific.
<img src="https://github.com/eguil/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_perf_CNRM-CM5_r1i1p1_EnsoSstLonRmse_diagnostic_divedown02.png" width="10000">
**Figure 2**: bias of time-mean sea surface temperature (SST) in the equatorial Pacific, showing mainly the cold tongue bias (too warm off South America and too cold further west). The left and right maps show respectively the reference and the model.