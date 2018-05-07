# Overview
In order to route streamflow in the Columbia River Basin, we need runoff in its headwaters in British Columbia. A workflow has been developed to retrieve and process forcings for British Columbia, to run VIC over the domain, to calculate percentiles, and then to merge the map of percentiles from British Columbia with that from the U.S. John Abatzaglou's group downscales NLDAS data to daily 1/24th degree meteorological forcings for British Columbia; however, there is a notable discontinuity in the percentiles of precipitation and temperature (therefore soil moisture, SWE, and runoff) between the NLDAS (B.C.) and gridMet (U.S.) forcing data sets. The British Columbia portion of the processing chain has been paused for the time being while alternative forcings are considered.

# VIC parameters and forcings
The NLDAS data have been regridded to 1/16th degree and disaggregated to 3-hourly time steps using [MetSim](https://metsim.readthedocs.io) for the Columbia River Basin portion of British Columbia. The VIC parameters and domain were provided by Oriana Chegwidden and Bart Nijssen. The example ipython notebook from VIC was used for the conversion of these parameters from VIC4 to VIC5.

# Tasks and status
All steps will need to be redone using an alternative meteorological dataset instead of NLDAS.
1. Retrieve historical downscaled NLDAS data -- COMPLETE
2. Regrid historical downscaled NLDAS with `cdo` -- COMPLETE
3. Disaggregate historical downscaled NLDAS data to subdaily using `MetSim` -- COMPLETE
4. Run VIC from 1979-2015 as a spinup over BC -- COMPLETE
5. Initialize VIC with the state at the end of #4 and run from 1979-2015. -- COMPLETE
6. Extract total column soil moisture, runoff (=runoff + baseflow), snow water equivalent (SWE), and total moisture (SWE + soil moisture) for 1981-2010 and save to an intermediate netCDF file. Using this file will save >20 minutes per day in calculating percentiles versus the full VIC flux file. -- COMPLETE
7. Repeat steps 1-3 for 2016-present. -- COMPLETE
8. Initialize VIC with the state at the end of #5 and simulate 2016-present, saving each year in a separate file (for use in water year and calendar year percentile calculations. It doesn't have to be this way, but that is how the code is written). -- COMPLETE
9. Create a python_BC.cfg file that points to directories containing correct information for BC. -- COMPLETE
10. Update the suite def file to look for python_BC.cfg and working_python_BC.cfg. -- COMPLETE
11. Reload the suite `ecflow_client --replace=/processes new_suite.def` -- COMPLETE
12. Begin the suite `ecflow_client --begin=/processes` -- COMPLETE
13. Test in workflow `ecflow_client --run /processes/BC/meteorological/get_metdata` -- COMPLETE

# Anticipated modifications
1. `monitor/tools/bin/ecflow/processes/main/meteorological/get_BC_met[data/state].py` will need to be tested on new British Columbia data and be modified to accommodate any format or access changes.
2. Repeat steps 1-8 above using the new met data. Update python_BC.cfg as needed. Update triggers in workflow to run British Columbia.
3. Once [CONUS](https://github.com/lizaclark/monitor/wiki/CONUS) is added, a new "dummy" grid with empty variables covering the entire CONUS and British Columbia domains will be needed in order to use `cdo mergegrid` for combining percentiles. See files in `/civil/hydro/climate_toolbox/post_processing/grid_templates/`.
* Run `make_blank_grids.py` to create a dummy grid file called `vic-metdata_smpercentile_blankmerge.nc`. Edit 2 hard-coded file names. You need a netCDF file that covers the entire domain. This script could easily be modified to fill in the lat-lon values for the combined domain.
* Modify grid info file `cdo_mergegrid`
* Set the grid information in cdo : `cdo setgrid,cdo_mergegrid vic-metdata_smpercentile_blankmerge.nc vic-metdata_smpercentile_blankmerge1.nc`