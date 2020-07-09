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
* Meridional mean eastern Tropical Pacific precipitation (PR) ([bias_double_ITCZ](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/BiasPrLatRmse))
* Zonal mean equatorial Pacific precipitation (PR) ([bias_eq_PR](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/BiasPrLonRmse))
* Zonal mean equatorial Pacific sea surface temperature (SST) ([bias_eq_SST](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/BiasSstLonRmse))
* Zonal mean equatorial Pacific zonal wind stress (Taux) ([bias_eq_Taux](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/BiasTauxLonRmse))

Seasonal cycle amplitude (RMSE):
* Meridional seasonal cycle's amplitude of precipitation (PR) in the eastern Tropical Pacific ([sea_cycle_double_ITCZ](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/SeasonalPrLatRmse))
* Zonal seasonal cycle's amplitude of precipitation (PR) in the equatorial Pacific ([sea_cycle_eq_PR](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/SeasonalPrLonRmse))
* Zonal seasonal cycle's amplitude of sea surface temperature (SST) in the equatorial Pacific ([sea_cycle_eq_SST](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/SeasonalSstLonRmse))
* Zonal seasonal cycle's amplitude of zonal wind stress (Taux) in the equatorial Pacific ([sea_cycle_eq_Taux](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/SeasonalTauxLonRmse))

ENSO pattern (RMSE):
* Zonal SSTA during ENSO ([ENSO_pattern](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/EnsoSstLonRmse))

ENSO lifecycle (RMSE):
* Temporal evolution of SSTA centered on ENSO ([ENSO_lifecycle](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/EnsoSstTsRmse))

ENSO properties (absolute value of the relative difference):
* ENSO amplitude ([ENSO_amplitude](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/EnsoAmpl))
* ENSO asymmetry ([ENSO_asymmetry](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/EnsoSstSkew))
* ENSO diversity ([ENSO_diversity](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/EnsoSstdiversity))
* ENSO duration ([ENSO_duration](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/EnsoDuration))
* ENSO seasonal timing ([ENSO_seasonality](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/EnsoSeasonality))