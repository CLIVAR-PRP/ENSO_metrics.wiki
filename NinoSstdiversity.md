## Diversity of zonal location of the maximum SST anomalies in the equatorial Pacific
### Description:
Computes the interquartile range (IQR) of the distribution of zonal location of the maximum sea surface temperature anomalies (SSTA) in the equatorial Pacific (meridional 5°S-5°N average) during boreal winter (December value smoothed with a 5-month triangular-weighted moving average)
### [Reference observations:](https://github.com/eguil/ENSO_metrics/wiki/Reference-Observations)
TropFlux 1979-2018 (main)

ERA-Interim 1979-2018, HadISST 1870-2018
### [Region:](https://github.com/eguil/ENSO_metrics/wiki/Reference-Regions)
Niño3.4, equatorial Pacific
### Regridding:
model and observations regridded toward a generic 1°x1° grid (using cdms esmf linear method)
### Steps (computation):
#### Niño3.4 SSTA
 - seasonal cycle removed
 - detrending (if applicable)
 - smoothed with time running average
 - spatial average
#### SSTA along the equator
 - seasonal cycle removed
 - detrending (if applicable)
 - smoothed with time running average
 - regridding (if applicable)
 - meridional average
 - smoothed with zonal running average
#### El Niño events
 - detect December Niño3.4 SSTA > 0.75std
#### Diversity
 - detect the zonal location of the maximum SSTA during all El Niño peak (December)
 - compute interquartile range (IQR) of the distribution of location
 - abs((model-ref)/ref)
### Time frequency:
monthly
### Units:
% of error
### Variable name:
sea surface temperature (SST)
### Dive down Level 1:
The first level shows the diagnostic used to compute the metric and highlight the difference between the model and the reference.
<img src="https://github.com/eguil/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_perf_CNRM-CM5_r1i1p1_NinoSstDiversity_2_diagnostic_divedown01_v2.png" width="10000">
**Figure 1**: width of zonal location of the maximum SSTA during all El Niño, showing the "diversity" of El Niño events (usually smaller than the reference). The black and blue markers show respectively the reference and the model. The metric derived is the absolute value of the relative difference: abs((model-ref)/ref).
### Dive down Level 2:
The second level shows the distribution of zonal location of the maximum SSTA during El Niño peak: the ENSO diversity.
<img src="https://github.com/eguil/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_perf_CNRM-CM5_r1i1p1_NinoSstDiversity_2_diagnostic_divedown02.png" width="10000">
**Figure 2**: distributions of zonal location of the maximum SSTA during La Niña (left) and El Niño (right), showing usually a too wide distribution for La Niña and too narrow for El Niño and for both type of events the distributions are shifted eastward. The black and blue boxplots show respectively the reference and the model, the left and right panels show respectively La Niña distributions and the El Niño distributions. Boxplots: whiskers extend to the 10th and 90th percentiles; boxes encompass the 25th and 75th percentiles; and a diamond marks the mean. La Niña (El Niño) events are defined when December Niño3.4 SSTA (December value smoothed with a 5-month triangular-weighted moving average) is below -0.75 (above 0.75) standard deviation.