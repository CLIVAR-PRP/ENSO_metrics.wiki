## DJF_TS_teleconnection: structure of boreal winter TS anomalies between 60°S-60°N
### Description:
Computes the spatial root mean square error (RMSE) of global (60°S-60°N) surface temperature anomalies (TSA) during boreal winter (DJF averaged) between model and observations
### [Reference observations:](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/Reference-Observations)
ERA-Interim 1979-2018 (main)

TS: 20CRv2 1871-2012, NCEP2 1979-2018
### [Region:](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/Reference-Regions)
Niño3.4, global60
### Regridding:
model and observations regridded toward a generic 1°x1° grid (using cdms esmf linear method)
### Steps (computation):
#### Niño3.4 SSTA
 - seasonal cycle removed
 - detrending (if applicable)
 - spatial average
#### TSA global (60°S-60°N)
 - seasonal cycle removed
 - detrending (if applicable)
 - regridding (if applicable)
#### ENSO pattern
 - DJF Niño3.4 SSTA regressed onto DJF TSA global (60°S-60°N)
 - RMSE computation
### Time frequency:
monthly
### Units:
°C/°C
### Variable name:
surface temperature (TS)
### Dive down Level 1:
The first level shows the diagnostic used to compute the metric and highlight the main differences between the model and the reference.
<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoSstMapDjf_diagnostic_divedown01_v2.png" width="10000">

**Figure 1**: structure of surface temperature anomalies (TSA) on Earth (between 60°S-60°N), showing the location of TSA associated with ENSO. Usually the teleconnection pattern is ok (rmse ~ 0.23°C/°C). The left and right maps show respectively the reference and the model. The main metric derived is the spatial RMSE between the model map and the reference map.
### Dive down Level 2:
The second level shows the same diagnostic with La Niña (norm. December Niño3.4 SSTA < -0.75) and El Niño (norm. December Niño3.4 SSTA > 0.75) events composites.
<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoSstMapDjf_diagnostic_divedown02_v2.png" width="10000">

**Figure 2**: structure of surface temperature anomalies (TSA) on Earth (between 60°S-60°N), showing the location of TSA associated with La Niña (top) and El Niño (bottom). It shows that teleconnections are not totally symmetric (e.g. East Africa, southeastern South America, USA). It also shows that some model biases are more related to one phase of ENSO than the other: here the teleconnection bias over the Indian Ocean and USA are more related to too strong teleconnections during La Niña.

### Dive down Level 3:
The Third level focusses on teleconnections over key land regions: southern half of Africa, North America, South America, South East Asia, Australia.
<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoSstMapDjf_diagnostic_divedown03.png" width="10000">

**Figure 3**: surface temperature anomalies (TSA) over the southern half of Africa. The reference shows a positive teleconnection (more than 1°C/°C) over southern Africa (South of 15°S) and a small negative teleconnection (up to -0.5°C/°C) over eastern Africa (Kenya). Here, the spatial teleconnection pattern is quite well simulated but the positive teleconnection over southern Africa is too weak (around 0.5°C/°C). The left and right maps show respectively the reference and the model.

<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoSstMapDjf_diagnostic_divedown08.png" width="10000">

**Figure 4**: same as **Figure 3** with La Niña (norm. December Niño3.4 SSTA < -0.75) and El Niño (norm. December Niño3.4 SSTA > 0.75) events composites.

<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoSstMapDjf_diagnostic_divedown04.png" width="10000">

**Figure 5**: surface temperature anomalies (TSA) over North America. The reference shows a positive teleconnection (up to 1°C/°C) over Canada and a negative teleconnection (up to -0.5°C/°C) over Mexico and the south of the USA. Here, the model simulates a pattern close to the observed one but the negative teleconnection is too strong and extends too far north and east, and the over positive teleconnection is too weak and too far north over Canada. The left and right maps show respectively the reference and the model.

<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoSstMapDjf_diagnostic_divedown09.png" width="10000">

**Figure 6**: same as **Figure 5** with La Niña (norm. December Niño3.4 SSTA < -0.75) and El Niño (norm. December Niño3.4 SSTA > 0.75) events composites.

<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoSstMapDjf_diagnostic_divedown05.png" width="10000">

**Figure 7**: surface temperature anomalies (TSA) over South America. The reference shows a strong positive teleconnection around the Amazon river and in Colombia (both reach more than 1°C/°C), and a negative teleconnection (around -0.4°C/°C) over southern South America (Uruguay & Argentina). Here, the model simulates a pattern close to the observed one but the teleconnections are too weak (divided by two) and the negative teleconnection over southern South America does not reach the southern end of the continent. The left and right maps show respectively the reference and the model.

<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoSstMapDjf_diagnostic_divedown10.png" width="10000">

**Figure 8**: same as **Figure 7** with La Niña (norm. December Niño3.4 SSTA < -0.75) and El Niño (norm. December Niño3.4 SSTA > 0.75) events composites.

<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoSstMapDjf_diagnostic_divedown06.png" width="10000">

**Figure 9**: surface temperature anomalies (TSA) over South East Asia. The reference shows a positive teleconnection in India, Indochinese peninsula, Indonesia (up to 0.4°C/°C), and a negative teleconnection over southwestern China (up to -0.4°C/°C). Here, the model simulates a pattern close to the observed one but the positive teleconnection India and the Indochinese peninsula is too strong by a factor of two. The left and right maps show respectively the reference and the model.

<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoSstMapDjf_diagnostic_divedown11.png" width="10000">

**Figure 10**: same as **Figure 9** with La Niña (norm. December Niño3.4 SSTA < -0.75) and El Niño (norm. December Niño3.4 SSTA > 0.75) events composites.

<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoSstMapDjf_diagnostic_divedown07.png" width="10000">

**Figure 11**: surface temperature anomalies (TSA) over Australia. The reference shows positive teleconnections over this region with maxima western and eastern Australia (both up to 1°C/°C). Here, the model simulates a too strong teleconnection centered in the middle of Australia. The left and right maps show respectively the reference and the model.

<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoSstMapDjf_diagnostic_divedown12.png" width="10000">

**Figure 12**: same as **Figure 11** with La Niña (norm. December Niño3.4 SSTA < -0.75) and El Niño (norm. December Niño3.4 SSTA > 0.75) events composites.