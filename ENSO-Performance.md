## Metric collection "ENSO performance in historical simulations"

### Description
This metric collection is to evaluate the models in terms of mean biases, seasonality and ability to reproduce El Niño and La Niña events.

### Common properties
Pre-processing of data:
* detrending: linear
* frequency: monthly
* minimum length of simulation: 120 years

### Metrics list

Annual-mean climate:
* Equatorial SST zonal RMSE ([BiasSstLonRmse](https://github.com/eguil/ENSO_metrics/wiki/BiasSstLonRmse))
* Equatorial precipitation zonal RMSE ([BiasPrLonRmse](https://github.com/eguil/ENSO_metrics/wiki/BiasPrLonRmse))
* Equatorial Taux zonal RMSE ([BiasTauxLonRmse](https://github.com/eguil/ENSO_metrics/wiki/BiasTauxLonRmse))
* Eastern Tropical SST meridional RMSE ([BiasSstLatRmse](https://github.com/eguil/ENSO_metrics/wiki/BiasSstLatRmse))
* Eastern Tropical precipitation meridional RMSE ([BiasPrLatRmse](https://github.com/eguil/ENSO_metrics/wiki/BiasPrLatRmse))
* Tropical Taux meridional RMSE ([BiasTauxLatRmse](https://github.com/eguil/ENSO_metrics/wiki/BiasTauxLatRmse))

Seasonal cycle:
* Equatorial SST zonal Seasonality zonal RMSE ([SeasonalSstLonRmse](https://github.com/eguil/ENSO_metrics/wiki/SeasonalSstLonRmse))
* Eastern Tropical SST meridional Seasonality meridional RMSE ([SeasonalSstLatRmse](https://github.com/eguil/ENSO_metrics/wiki/SeasonalSstLatRmse))
* Eastern Tropical meridional Seasonality meridional RMSE ([SeasonalPrLatRmse](https://github.com/eguil/ENSO_metrics/wiki/SeasonalPrLatRmse))

ENSO amplitude:
* Niño3 SST standard deviation ([EnsoAmpl](https://github.com/eguil/ENSO_metrics/wiki/EnsoAmpl))

ENSO phase:
* Niño3 SSTA time series of El Niño composite temporal RMSE ([NinoSstTsRmse](https://github.com/eguil/ENSO_metrics/wiki/NinoSstTsRmse))
* Niño3 SSTA time series of La Niña composite temporal RMSE ([NinaSstTsRmse](https://github.com/eguil/ENSO_metrics/wiki/NinaSstTsRmse))
* Equatorial SSTA of El Niño composite zonal RMSE ([NinoSstLonRmse](https://github.com/eguil/ENSO_metrics/wiki/NinoSstLonRmse))
* Equatorial SSTA of La Niña composite zonal RMSE ([NinaSstLonRmse](https://github.com/eguil/ENSO_metrics/wiki/NinaSstLonRmse))
