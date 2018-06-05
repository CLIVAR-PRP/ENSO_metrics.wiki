## Equatorial SST zonal RMSE


Description:
Computes the zonal root mean square error (RMSE) of equatorial Pacific climatological (time and meridional average) SST between model and observations.
Steps:
 - temporal average
 - regridding
 - meridional average
 - RMSE computation

Reference observations: ERA-Interim, HadISST
Region: equatorial Pacific
Regridding: model regridded toward observational grid (using cdms esmf linear method)
Time frequency: monthly
Units: °C
Variable name: sea surface temperature (SST)

