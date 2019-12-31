## Metric collection "El Niño - Southern Oscillation (ENSO) processes in historical simulations"

### Description
This metric collection evaluates climate models for processes leading to ENSO.

### Common properties
Pre-processing of data:
* detrending: linear
* frequency: monthly
* minimum length of simulation: 100 years

### Metrics list

Time-mean climate (RMSE):
* Zonal mean equatorial Pacific sea surface temperature (SST) ([BiasSstLonRmse](https://github.com/eguil/ENSO_metrics/wiki/BiasSstLonRmse))
* Zonal mean equatorial Pacific zonal wind stress (Taux) ([BiasTauxLonRmse](https://github.com/eguil/ENSO_metrics/wiki/BiasTauxLonRmse))

ENSO pattern (RMSE):
* Zonal SSTA during ENSO ([EnsoSstLonRmse](https://github.com/eguil/ENSO_metrics/wiki/EnsoSstLonRmse))

ENSO properties (absolute value of the relative difference):
* ENSO amplitude ([EnsoAmpl](https://github.com/eguil/ENSO_metrics/wiki/EnsoAmpl))
* ENSO seasonal timing ([EnsoSeasonality](https://github.com/eguil/ENSO_metrics/wiki/EnsoSeasonality))
* ENSO skewness ([EnsoSstSkew](https://github.com/eguil/ENSO_metrics/wiki/EnsoSstSkew))

Are oceanic processes controling ENSO? (absolute value of the relative difference):
* Proportion of oceanic processes leading to ENSO ([EnsodSstOce](https://github.com/eguil/ENSO_metrics/wiki/EnsodSstOce))

ENSO feedbacks (absolute value of the relative difference):
* Total heat flux feedback ([EnsoFbSstThf](https://github.com/eguil/ENSO_metrics/wiki/EnsoFbSstThf))
* SST-to-Taux feedback ([EnsoFbSstTaux](https://github.com/eguil/ENSO_metrics/wiki/EnsoFbSstTaux))
* Taux-to-SSH feedback ([EnsoFbTauxSsh](https://github.com/eguil/ENSO_metrics/wiki/EnsoFbTauxSsh))
* SSH-to-SST feedback ([EnsoFbSshSst](https://github.com/eguil/ENSO_metrics/wiki/EnsoFbSshSst))