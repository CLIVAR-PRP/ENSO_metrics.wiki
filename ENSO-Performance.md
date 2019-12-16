## Metric collection "El Niño - Southern Oscillation (ENSO) performance in historical simulations"

### Description
This metric collection evaluates climate models for both the background climatology (time mean and seasonal cycle) and ENSO properties.

### Common properties
Pre-processing of data:
* detrending: linear
* frequency: monthly
* minimum length of simulation: 100 years

### Metrics list

Annual-mean climate (RMSE):
* Zonal mean equatorial Pacific precipitation (PR) ([BiasPrLonRmse](https://github.com/eguil/ENSO_metrics/wiki/BiasPrLonRmse))
* Zonal mean equatorial Pacific sea surface temperature (SST) ([BiasSstLonRmse](https://github.com/eguil/ENSO_metrics/wiki/BiasSstLonRmse))
* Zonal mean equatorial Pacific zonal wind stress (Taux) ([BiasTauxLonRmse](https://github.com/eguil/ENSO_metrics/wiki/BiasTauxLonRmse))
* Meridional mean eastern Tropical Pacific precipitation (PR) ([BiasPrLatRmse](https://github.com/eguil/ENSO_metrics/wiki/BiasPrLatRmse))

Seasonal cycle amplitude (RMSE):
* Zonal seasonal cycle's amplitude of precipitation (PR) in the equatorial Pacific ([SeasonalPrLonRmse](https://github.com/eguil/ENSO_metrics/wiki/SeasonalPrLonRmse))
* Zonal seasonal cycle's amplitude of sea surface temperature (SST) in the equatorial Pacific ([SeasonalSstLonRmse](https://github.com/eguil/ENSO_metrics/wiki/SeasonalSstLonRmse))
* Zonal seasonal cycle's amplitude of zonal wind stress (Taux) in the equatorial Pacific ([SeasonalTauxLonRmse](https://github.com/eguil/ENSO_metrics/wiki/SeasonalTauxLonRmse))
* Meridional seasonal cycle's amplitude in the eastern Tropical Pacific Seasonality meridional RMSE ([SeasonalPrLatRmse](https://github.com/eguil/ENSO_metrics/wiki/SeasonalPrLatRmse))

ENSO amplitude:
* Niño3 SST standard deviation ([EnsoAmpl](https://github.com/eguil/ENSO_metrics/wiki/EnsoAmpl))

ENSO phase:
* Niño3 SSTA time series of El Niño composite temporal RMSE ([NinoSstTsRmse](https://github.com/eguil/ENSO_metrics/wiki/NinoSstTsRmse))
* Niño3 SSTA time series of La Niña composite temporal RMSE ([NinaSstTsRmse](https://github.com/eguil/ENSO_metrics/wiki/NinaSstTsRmse))
* Equatorial SSTA of El Niño composite zonal RMSE ([NinoSstLonRmse](https://github.com/eguil/ENSO_metrics/wiki/NinoSstLonRmse))
* Equatorial SSTA of La Niña composite zonal RMSE ([NinaSstLonRmse](https://github.com/eguil/ENSO_metrics/wiki/NinaSstLonRmse))
