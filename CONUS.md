# Overview
Daily [gridMet](http://www.climatologylab.org/gridmet.html) data is available for the entire continental United States (CONUS), and the majority of the derived products on the [Climate Toolbox](https://climatetoolbox.org/) are available for the entire CONUS domain. One goal of the UW-Hydro portion of the Climate Toolbox is to provide daily updates to simulated hydrologic states and runoff over the entire CONUS as well.

# VIC parameters and forcings
The gridMet data have been regridded to 1/16th degree and disaggregated to 3-hourly time steps using [MetSim](https://metsim.readthedocs.io) for CONUS. The [VIC parameters and domain](http://ciresgroups.colorado.edu/livneh/data) were taken from Livneh et al. (2013) (see also Maurer et al., 2002; Zhu et al., 2007; and Tang et al., 2012). The example ipython notebook from VIC was used for the conversion of these parameters from VIC4 to VIC5. This parameter set is different from the one that is currently run in real-time for the Pacific Northwest, which was provided by Oriana Chegwidden and Bart Nijssen. **Further consideration of which parameter data set to use will likely be needed.**

# Tasks and status
1. _Retrieve historical gridMet data -- COMPLETE_
2. _Regrid historical gridMet data with `cdo` -- COMPLETE_
3. _Disaggregate historical gridMet data to subdaily using `MetSim` -- COMPLETE_
4. _Run VIC from 1979-2015 as a spinup over CONUS -- IN PROGRESS_
5. Initialize VIC with the state at the end of #4 and run from 1979-2015.
6. Extract total column soil moisture, runoff (=runoff + baseflow), snow water equivalent (SWE), and total moisture (SWE + soil moisture) for 1981-2010 and save to an intermediate netCDF file. Using this file will save >20 minutes per day in calculating percentiles versus the full VIC flux file.
7. Repeat steps 1-3 for 2016-present.
8. Initialize VIC with the state at the end of #5 and simulate 2016-present, saving each year in a separate file (for use in water year and calendar year percentile calculations. It doesn't have to be this way, but that is how the code is written).
9. Create a python_CONUS.cfg file that points to directories containing correct information for CONUS.
10. Update the suite def file to look for python_CONUS.cfg and working_python_CONUS.cfg.
11. Reload the suite `ecflow_client --replace=/processes new_suite.def`
12. Begin the suite `ecflow_client --begin=/processes`
13. Start the first task for testing the workflow `ecflow_client --run /processes/US/meteorological/get_metdata`



#### References
Livneh B., E.A. Rosenberg, C. Lin, B. Nijssen, V. Mishra, K.M. Andreadis, E.P. Maurer, and D.P. Lettenmaier, 2013: A Long-Term Hydrologically Based Dataset of Land Surface Fluxes and States for the Conterminous United States: Update and Extensions, Journal of Climate, 26, 9384–9392.

Maurer E. P., A.W. Wood, J.C. Adam, D.P. Lettenmaier, and B. Nijssen, 2002: A Long-Term Hydrologically Based Dataset of Land Surface Fluxes and States for the Conterminous United States*. Journal of Climate, 15, 3237–3251.

Zhu, C., T. Cavazos, and D.P. Lettenmaier, 2007: Role of antecedent land surface conditions in warm season precipitation over northwestern Mexico.Journal of climate, 20(9), 1774-1791.

Tang, Q., E.R. Vivoni, F. Muñoz-Arriola, and D.P. Lettenmaier, 2012: Predictability of evapotranspiration patterns using remotely sensed vegetation dynamics during the North American monsoon. Journal of Hydrometeorology,13(1), 103-121.