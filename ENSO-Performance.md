## Metric collection "El Niño - Southern Oscillation (ENSO) performance in historical simulations"

### Description
This metric collection evaluates climate models for both the background climatology (time mean and seasonal cycle) and ENSO properties.

### Common properties
Pre-processing of data:
* detrending: linear
* frequency: monthly
* minimum length of simulation: 100 years

### Metrics list

Time-mean climate (RMSE):
* Meridional mean eastern Tropical Pacific precipitation (PR) ([BiasPrLatRmse](https://github.com/eguil/ENSO_metrics/wiki/BiasPrLatRmse))
* Zonal mean equatorial Pacific precipitation (PR) ([BiasPrLonRmse](https://github.com/eguil/ENSO_metrics/wiki/BiasPrLonRmse))
* Zonal mean equatorial Pacific sea surface temperature (SST) ([BiasSstLonRmse](https://github.com/eguil/ENSO_metrics/wiki/BiasSstLonRmse))
* Zonal mean equatorial Pacific zonal wind stress (Taux) ([BiasTauxLonRmse](https://github.com/eguil/ENSO_metrics/wiki/BiasTauxLonRmse))

Seasonal cycle amplitude (RMSE):
* Meridional seasonal cycle's amplitude of precipitation (PR) in the eastern Tropical Pacific ([SeasonalPrLatRmse](https://github.com/eguil/ENSO_metrics/wiki/SeasonalPrLatRmse))
* Zonal seasonal cycle's amplitude of precipitation (PR) in the equatorial Pacific ([SeasonalPrLonRmse](https://github.com/eguil/ENSO_metrics/wiki/SeasonalPrLonRmse))
* Zonal seasonal cycle's amplitude of sea surface temperature (SST) in the equatorial Pacific ([SeasonalSstLonRmse](https://github.com/eguil/ENSO_metrics/wiki/SeasonalSstLonRmse))
* Zonal seasonal cycle's amplitude of zonal wind stress (Taux) in the equatorial Pacific ([SeasonalTauxLonRmse](https://github.com/eguil/ENSO_metrics/wiki/SeasonalTauxLonRmse))

ENSO pattern (RMSE):
* Zonal SSTA during ENSO ([EnsoSstLonRmse](https://github.com/eguil/ENSO_metrics/wiki/EnsoSstLonRmse))

ENSO life-cycle (RMSE):
* Temporal evolution of SSTA centered on ENSO ([EnsoSstTsRmse](https://github.com/eguil/ENSO_metrics/wiki/EnsoSstTsRmse))

ENSO properties (absolute value of the relative difference):
* ENSO amplitude ([EnsoAmpl](https://github.com/eguil/ENSO_metrics/wiki/EnsoAmpl))
* ENSO seasonal timing ([EnsoSeasonality](https://github.com/eguil/ENSO_metrics/wiki/EnsoSeasonality))
* ENSO skewness ([EnsoSstSkew](https://github.com/eguil/ENSO_metrics/wiki/EnsoSstSkew))
* ENSO duration ([EnsoDuration](https://github.com/eguil/ENSO_metrics/wiki/EnsoDuration))
* Niño diversity ([NinoSstdiversity](https://github.com/eguil/ENSO_metrics/wiki/NinoSstdiversity))