## Eastern Tropical Precipitation meridional RMSE
### Description:
Computes the meridional root mean square error (RMSE) of eastern tropical Pacific climatological (time and zonal average) PR between model and observations
### [Reference observations:](https://github.com/eguil/ENSO_metrics/wiki/Reference-Observations)
ERA-Interim, GPCPv2.3
### [Region:](https://github.com/eguil/ENSO_metrics/wiki/Reference-Regions)
Niño3.3_LatExt
### Regridding:
model regridded toward observational grid (using cdms esmf linear method)
### Steps (computation):
 - detrending (if applicable)
 - temporal average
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
![](https://github.com/eguil/ENSO_metrics/blob/master/misc/BiasPrLatRmse.png)