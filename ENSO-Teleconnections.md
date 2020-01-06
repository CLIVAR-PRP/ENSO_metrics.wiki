## Metric collection "El Niño - Southern Oscillation (ENSO) teleconnections in historical simulations"

### Description
This metric collection evaluates climate models for teleconnections patterns.

### Common properties
Pre-processing of data:
* detrending: linear
* frequency: monthly
* minimum length of simulation: 100 years

### Metrics list

ENSO pattern (RMSE):
* Zonal SSTA during ENSO ([EnsoSstLonRmse](https://github.com/eguil/ENSO_metrics/wiki/EnsoSstLonRmse))

ENSO properties (absolute value of the relative difference):
* ENSO amplitude ([EnsoAmpl](https://github.com/eguil/ENSO_metrics/wiki/EnsoAmpl))

ENSO teleconnections pattern (correlation and RMSE):
* spatial precipitation pattern ([EnsoPrMap](https://github.com/eguil/ENSO_metrics/wiki/EnsoPrMap), i.e. EnsoPrMapCorr and EnsoPrMapRmse)
* spatial surface temperature pattern ([EnsoSstMap](https://github.com/eguil/ENSO_metrics/wiki/EnsoSstMap), i.e. EnsoSstMapCorr and EnsoSstMapRmse)