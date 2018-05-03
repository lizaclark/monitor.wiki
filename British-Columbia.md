# Overview
In order to route streamflow in the Columbia River Basin, we need runoff in its headwaters in British Columbia. A workflow has been developed to retrieve and process forcings for British Columbia, to run VIC over the domain, to calculate percentiles, and then to merge the map of percentiles from British Columbia with that from the U.S. In theory, once the [CONUS](https://github.com/lizaclark/monitor/wiki/CONUS) is added, the same merging process will be possible; however a new "dummy" grid with empty variables covering the entire CONUS and British Columbia domains will be needed in order to use `cdo mergegrid`. John Abatzaglou's group downscales NLDAS data to daily 1/24th degree meteorological forcings for British Columbia; however, there is a notable discontinuity in the percentiles of precipitation and temperature (therefore soil moisture, SWE, and runoff) between the NLDAS (B.C.) and gridMet (U.S.) forcing data sets. The British Columbia portion of the processing chain has been paused for the time being while alternative forcings are considered.

# VIC parameters and forcings
The NLDAS data have been regridded to 1/16th degree and disaggregated to 3-hourly time steps using [MetSim](https://metsim.readthedocs.io) for the Columbia River Basin portion of British Columbia. The VIC parameters and domain were provided by Oriana Chegwidden and Bart Nijssen. The example ipython notebook from VIC was used for the conversion of these parameters from VIC4 to VIC5.

# Tasks and status
All steps will need to be redone using an alternative meteorological dataset instead of NLDAS.
1. _Retrieve historical downscaled NLDAS data -- COMPLETE_
2. _Regrid historical downscaled NLDAS with `cdo` -- COMPLETE_
3. _Disaggregate historical downscaled NLDAS data to subdaily using `MetSim` -- COMPLETE_
4. _Run VIC from 1979-2015 as a spinup over BC -- COMPLETE_
5. _Initialize VIC with the state at the end of #4 and run from 1979-2015. -- COMPLETE_
6. _Extract total column soil moisture, runoff (=runoff + baseflow), snow water equivalent (SWE), and total moisture (SWE + soil moisture) for 1981-2010 and save to an intermediate netCDF file. Using this file will save >20 minutes per day in calculating percentiles versus the full VIC flux file. -- COMPLETE_
7. _Repeat steps 1-3 for 2016-present. -- COMPLETE_
8. _Initialize VIC with the state at the end of #5 and simulate 2016-present, saving each year in a separate file (for use in water year and calendar year percentile calculations. It doesn't have to be this way, but that is how the code is written). -- COMPLETE_
9. _Create a python_BC.cfg file that points to directories containing correct information for CONUS. -- COMPLETE_
10. _Update the suite def file to look for python_CONUS.cfg and working_python_CONUS.cfg. -- COMPLETE (***give version file name***)_
11. _Reload the suite `ecflow_client --replace=/processes new_suite.def` -- COMPLETE_
12. _Begin the suite `ecflow_client --begin=/processes` -- COMPLETE_
13. _Start the first task for testing the workflow `ecflow_client --run /processes/US/meteorological/get_metdata` -- COMPLETE_
