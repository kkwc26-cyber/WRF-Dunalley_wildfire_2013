# WRF-Dunalley_wildfire_2013

The Weather Research and Forecasting (WRF) model v4.1.5 has been used to simulate the atmospheric environment associated with the Dunalley wildfire event at Tasmania, Australia in 2013, including the severe pyroconvection event. This repository contains the necessary model configuration files (i.e., the WPS namelist and the runtime namelist) to reproduce out model results.

Our model configuration has four nested domains (two-way coupling), with horizontal resolution 9 km, 4.5 km, 1.5 km and 0.5 km, respectively. Sixty-six hybrid vertical levels are used.

The ERA-Interim reanalysis, provided by the European Centre for Medium-Range Forecasts (ECMWF) on a regular grid spacing of 0.75° × 0.75° and temporal resolution of 6 h was used for initial and boundary conditions. The topographic data at 30 s (USGS), and a landuse (MODIS) data at 15 s were utilized. The model simulation covered the period of 72 h from 00 UTC 3 January 2013–00 UTC 6 January 2013.

The physics in the model was represented using the Mellor-Yamada-Nakanishi-Niino (MYNN2.5; Nakanishi and Niino, 2006) boundary layer (BL) scheme, in combination with the Quasi-Normal Scale Elimination PBL surface physics scheme. The shortwave and longwave radiation were respectively represented by the Dudhia scheme (Dudhia, 1989) and rapid radiative transfer model scheme (RRTM) (Mlawer et al., 1997). The microphysics was represented by Morrison double-moment scheme (MORR) (Morrison et al., 2009), while the effects of convection were described using the Kain-Fritsch scheme (outermost domain only; Kain and Kain, 2004).
