## DJF_PR_teleconnection: structure of boreal winter PR anomalies between 60°S-60°N
### Description:
Computes the spatial correlation and root mean square error (RMSE) of global (60°S-60°N) precipitation anomalies (PRA) during boreal winter (DJF averaged) between model and observations
### [Reference observations:](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/Reference-Observations)
TropFlux and GPCPv2.3 1979-2018 (main)

SST: 20CRv2 1871-2012, ERA-Interim 1979-2018, ERSSTv5 1854-2018, HadISST 1870-2018, NCEP2 1979-2018
PR: 20CRv2 1871-2012, CMAP 1979-2018, ERA-Interim 1979-2018, NCEP2 1979-2018
### [Region:](https://github.com/CLIVAR-PRP/ENSO_metrics/wiki/Reference-Regions)
Niño3.4, global60
### Regridding:
model and observations regridded toward a generic 1°x1° grid (using cdms esmf linear method)
### Steps (computation):
#### Niño3.4 SSTA
 - seasonal cycle removed
 - detrending (if applicable)
 - spatial average
#### PRA global (60°S-60°N)
 - seasonal cycle removed
 - detrending (if applicable)
 - regridding (if applicable)
#### ENSO pattern
 - DJF Niño3.4 SSTA regressed onto DJF PRA global (60°S-60°N)
 - correlation computation
 - RMSE computation
### Time frequency:
monthly
### Units:
mm/day/°C
### Variable name:
precipitation (PR)
sea surface temperature (SST)
### Dive down Level 1:
The first level shows the diagnostic used to compute the metric and highlight the main differences between the model and the reference.
<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoPrMapDjf_diagnostic_divedown01_v2.png" width="10000">

**Figure 1**: structure of precipitation anomalies (PRA) on Earth (between 60°S-60°N), showing the location of PRA associated with ENSO. Usually the teleconnection pattern is ok - corr ~ 0.5, rmse ~ 0.25mm/day/°C - but it is too weak in southern Africa, North and South Pacific, USA and South America, and too strong in the Indian Ocean. The left and right maps show respectively the reference and the model. The main metric derived is the spatial RMSE between the model map and the reference map. The second metric derived is the spatial correlation between the model map and the reference map.
### Dive down Level 2:
The second level shows the same diagnostic with La Niña (norm. December Niño3.4 SSTA < -0.75) and El Niño (norm. December Niño3.4 SSTA > 0.75) events composites.
<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoPrMapDjf_diagnostic_divedown02_v2.png" width="10000">

**Figure 2**: structure of precipitation anomalies (PRA) on Earth (between 60°S-60°N), showing the location of PRA associated with La Niña (top) and El Niño (bottom). It shows that teleconnections are not totally symmetric (e.g. East Africa or South-East South America). It also shows that some model biases are more related to one phase of ENSO than the other: here the teleconnection bias in the South Pacific is more related to a too weak increase of PR during El Niño and the bias in South Africa is more related to an absence of teleconnection during La Niña.

### Dive down Level 3:
The Third level focusses on teleconnections over key land regions: southern half of Africa, North America, South America, South East Asia, Australia.
<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoPrMapDjf_diagnostic_divedown03.png" width="10000">

**Figure 3**: precipitation anomalies (PRA) over the southern half of Africa. The reference shows a negative teleconnection (up to 0.8mm/day/°C) over southern Africa (South of 15°S) and a positive teleconnection (around 0.6mm/day/°C) over eastern Africa (Kenya & Tanzania). Usually the models simulate a weak negative teleconnection (around -0.1 or -0.2mm/day/°C) South of 10°S and a weak positive teleconnection (around 0.1 or 0.2mm/day/°C) North of 10°S. Here, the spatial teleconnection pattern is quite well simulated but the negative teleconnection over southern Africa is too weak (around -0.2mm/day/°C). The left and right maps show respectively the reference and the model.

<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoPrMapDjf_diagnostic_divedown08.png" width="10000">

**Figure 4**: same as **Figure 3** with La Niña (norm. December Niño3.4 SSTA < -0.75) and El Niño (norm. December Niño3.4 SSTA > 0.75) events composites.

<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoPrMapDjf_diagnostic_divedown04.png" width="10000">

**Figure 5**: precipitation anomalies (PRA) over North America. The reference shows a positive teleconnection (up to 0.6mm/day/°C) over southeast USA (around the Gulf of Mexico). Usually the models simulate this pattern but weaker (0.3 to 0.4mm/day/°C) and extends too far west in Mexico, in addition, they simulate a negative teleconnection (around -0.3mm/day/°C) in the Southwest Canada-Northwest USA. The left and right maps show respectively the reference and the model.

<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoPrMapDjf_diagnostic_divedown09.png" width="10000">

**Figure 6**: same as **Figure 5** with La Niña (norm. December Niño3.4 SSTA < -0.75) and El Niño (norm. December Niño3.4 SSTA > 0.75) events composites.

<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoPrMapDjf_diagnostic_divedown05.png" width="10000">

**Figure 7**: precipitation anomalies (PRA) over South America. The reference shows a strong negative teleconnection around the Amazon river and in Colombia (both up to -1mm/day/°C), and a strong positive teleconnection (around 1mm/day/°C) over southeastern South America (Uruguay and South Brazil). Usually the models simulate this pattern but its intensity is weaker (divided by two). The left and right maps show respectively the reference and the model.

<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoPrMapDjf_diagnostic_divedown10.png" width="10000">

**Figure 8**: same as **Figure 7** with La Niña (norm. December Niño3.4 SSTA < -0.75) and El Niño (norm. December Niño3.4 SSTA > 0.75) events composites.

<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoPrMapDjf_diagnostic_divedown06.png" width="10000">

**Figure 9**: precipitation anomalies (PRA) over South East Asia. The reference shows a negative teleconnection in Indochinese peninsula, Indonesia and Philippines (minimum around -1mm/day/°C), and weaker positive teleconnections over Southeast China and West Borneo (both around 0.5mm/day/°C). Usually the models simulate this pattern but its intensity is weaker (divided by two). Here the model simulates a pattern close to the "usual" simulated pattern but the positive teleconnection over Borneo is very weak and the one over Southeast China extends too far West. The left and right maps show respectively the reference and the model.

<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoPrMapDjf_diagnostic_divedown11.png" width="10000">

**Figure 10**: same as **Figure 9** with La Niña (norm. December Niño3.4 SSTA < -0.75) and El Niño (norm. December Niño3.4 SSTA > 0.75) events composites.

<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoPrMapDjf_diagnostic_divedown07.png" width="10000">

**Figure 11**: precipitation anomalies (PRA) over Australia. The reference shows negative teleconnections over this region with minima over New Guinea (around -1mm/day/°C), northwestern and northeastern Australia (both around -0.6mm/day/°C). Usually the models simulate a quite well the reference pattern but the negative teleconnection over New Guinea is too weak and even positive over the northern half of New Guinea (up to 0.8mm/day/°C). Here the model simulates quite well the reference reference pattern but does not simulate the negative teleconnection northwestern Australia and simulate a positive teleconnection over the South Island of New Zealand (up to 0.3mm/day/°C). The left and right maps show respectively the reference and the model.

<img src="https://github.com/CLIVAR-PRP/ENSO_metrics/blob/master/misc/cmip5_historical_ENSO_tel_CNRM-CM5_r1i1p1_EnsoPrMapDjf_diagnostic_divedown12.png" width="10000">

**Figure 12**: same as **Figure 11** with La Niña (norm. December Niño3.4 SSTA < -0.75) and El Niño (norm. December Niño3.4 SSTA > 0.75) events composites.