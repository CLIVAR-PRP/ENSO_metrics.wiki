## Eastern Tropical Precipitation Seasonality meridional RMSE
### Description:
Computes the meridional root mean square error (RMSE) of eastern tropical Pacific mean annual cycle (time and zonal average) PR standard deviation between model and observations (the time averaging creates a 12 months mean annual cycle time series from which the standard deviation is computed)
### [Reference observations:](https://github.com/eguil/ENSO_metrics/wiki/Reference-Observations)
ERA-Interim, GPCPv2.3
### [Region:](https://github.com/eguil/ENSO_metrics/wiki/Reference-Regions)
Niño3.3_LatExt
### Regridding:
model regridded toward observational grid (using cdms esmf linear method)
### Steps (computation):
 - detrending (if applicable)
 - mean annual cycle computation
 - standard deviation computation
 - regridding (if applicable)
 - zonal average
 - RMSE computation
### Time frequency:
monthly
### Units:
mm/day
### Variable name:
precipitation (PR)
### Example:
![](https://github.com/eguil/ENSO_metrics/blob/master/misc/SeasonPrLatRmse.png)