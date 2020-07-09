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
* Zonal mean equatorial Pacific sea surface temperature (SST) ([eq_SST_bias](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/BiasSstLonRmse))
* Zonal mean equatorial Pacific zonal wind stress (Taux) ([eq_Taux_bias](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/BiasTauxLonRmse))

ENSO pattern (RMSE):
* Zonal SSTA during ENSO ([ENSO_pattern](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/EnsoSstLonRmse))

ENSO properties (absolute value of the relative difference):
* ENSO amplitude ([ENSO_amplitude](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/EnsoAmpl))
* ENSO seasonal timing ([ENSO_easonality](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/EnsoSeasonality))
* ENSO skewness ([ENSO_asymmetry](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/EnsoSstSkew))

ENSO feedbacks (absolute value of the relative difference):
* SST-Taux feedback ([SST-Taux_feedback](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/EnsoFbSstTaux))
* Taux-SSH feedback ([Taux-SSH_feedback](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/EnsoFbTauxSsh))
* SSH-SST feedback ([SSH-SST_feedback](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/EnsoFbSshSst))
* SST-NHF feedback ([SST-NHF_feedback](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/EnsoFbSstThf))

Are oceanic processes controling ENSO? (absolute value of the relative difference):
* Proportion of oceanic processes leading to ENSO ([ocean_driven_SST](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/EnsodSstOce))