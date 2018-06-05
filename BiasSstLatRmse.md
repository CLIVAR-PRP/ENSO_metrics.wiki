## Equatorial SST zonal RMSE
### Description:
Computes the meridional root mean square error (RMSE) of equatorial climatological (time and zonal average) SST between model and observations.
### Reference observations:
ERA-Interim, HadISST
### Region:
Niño3.3_LatExt
### Regridding:
model regridded toward observational grid (using cdms esmf linear method)
### Steps (computation):
 - temporal average
 - regridding
 - Zonal average
 - RMSE computation
### Time frequency:
monthly
### Units:
°C
### Variable name:
sea surface temperature (SST)