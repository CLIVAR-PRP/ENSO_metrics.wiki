## Niño3 SSTA time series of La Niña composite temporal RMSE
### Description:
Computes the temporal root mean square error (RMSE) of Niño3 (spatial average) SST interannual anomalies composited for a 6 years time series centred on La Niña events (detected when December Niño3 SSTA<-0.75) between model and observations
### [Reference observations:](https://github.com/eguil/ENSO_metrics/wiki/Reference-Observations)
ERA-Interim, HadISST
### [Region:](https://github.com/eguil/ENSO_metrics/wiki/Reference-Regions)
Niño3
### Smoothing:
time series are smoothed using a 5 months triangle method
### Steps (computation):
 - La Niña detection
   - interannual anomalies computation
   - detrending (if applicable)
   - smoothing
   - spatial average
   - La Niña years selection
 - metric computation
   - interannual anomalies computation
   - detrending (if applicable)
   - smoothing
   - spatial average
   - 6 years time series centred on La Niña events creation
   - RMSE computation
### Time frequency:
monthly
### Units:
°C
### Variable name:
sea surface temperature (SST)
### Example:
![](https://github.com/eguil/ENSO_metrics/blob/master/misc/NinaSstTsRmse.png)