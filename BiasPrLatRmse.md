## Meridional mean eastern tropical Pacific precipitation (PR)
### Description:
Computes the meridional root mean square error (RMSE) of eastern tropical Pacific (15°S-15°N) climatological (time and zonal 150°W-90°W average) PR between model and observations
### [Reference observations:](https://github.com/eguil/ENSO_metrics/wiki/Reference-Observations)
GPCPv2.3 1979-2018 (main)

ERA-Interim 1979-2018
### [Region:](https://github.com/eguil/ENSO_metrics/wiki/Reference-Regions)
eastern tropical Pacific
### Regridding:
model and observations regridded toward a generic 1°x1° grid (using cdms esmf linear method)
### Steps (computation):
 - detrending (if applicable)
 - temporal average
 - regridding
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