## Equatorial Precipitation zonal RMSE
### Description:
Computes the zonal root mean square error (RMSE) of equatorial Pacific climatological (time and meridional average) PR between model and observations
### [Reference observations:](https://github.com/eguil/ENSO_metrics/wiki/Reference-Observations)
ERA-Interim, GPCPv2.3
### [Region:](https://github.com/eguil/ENSO_metrics/wiki/Reference-Regions)
equatorial Pacific
### Regridding:
model regridded toward observational grid (using cdms esmf linear method)
### Steps (computation):
 - detrending (if applicable)
 - temporal average
 - regridding (if applicable)
 - meridional average
 - RMSE computation
### Time frequency:
monthly
### Units:
mm/day
### Variable name:
precipitation (PR)
### Example:
![](https://github.com/eguil/ENSO_metrics/blob/master/misc/BiasPrLonRmse.png)
### Dive down Level 1:
The first level shows the diagnostic used to compute the metric and highlight the main differences between the model and the reference.
<img src="https://github.com/eguil/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_perf_CNRM-CM5_r1i1p1_BiasPrLonRmse_diagnostic_divedown01_v2.png" width="10000">
**Figure 1**: bias in the zonal structure of time-mean precipitation (PR) in the equatorial Pacific (5°S-5°N averaged), measuring mainly the increased precipitation in the eastern Pacific and decreased precipitation in the western Pacific. The black and blue curves show respectively the reference and the model. The metric, derived is the meridional RMSE between the model curve and the reference curve.
### Dive down Level 2:
The second level shows the broader picture to better understand the spatial pattern of the bias: the map of the time-mean in the equatorial Pacific.
<img src="https://github.com/eguil/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_perf_CNRM-CM5_r1i1p1_BiasPrLonRmse_diagnostic_divedown02.png" width="10000">
**Figure 2**: bias of time-mean precipitation (PR) in the equatorial Pacific, showing mainly the double intertropical convergence zone (ITCZ) bias. The left and right maps show respectively the reference and the model.