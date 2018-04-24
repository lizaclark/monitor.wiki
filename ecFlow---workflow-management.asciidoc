The workflow for the hydrologic portion of the [Climate Toolbox](https://climatetoolbox.org/tool/Climate-Mapper) is controlled by the [ecFlow](https://software.ecmwf.int/wiki/display/ECFLOW) workflow manager. An ecFlow server is run on a master node and submits jobs that are triggered by time, event, or completion of other tasks. Tasks are divided into families, each of which can have its own variables. 

## Families for UW Hydro portion of Climate Toolbox:
1) processes: This is the over-arching suite name. It is broken into 3 sub-families, one which holds shared tasks and scripts, and the other two of which farm out tasks based on the region of interest.
1.1) main: This directory includes all of the python scripts that are shared between families
1.2) US: The WORKING_CFG_FILE here is defined to point to directories and files specific to the U.S. portion of the PNW domain.
1.3) BC: The WORKING_CFG_FILE here is defined to point to directories and files specific to the British Columbia portion of the PNW domain.
The purpose for dividing the families this way is that the U.S. domain has data available earlier than the B.C. domain, so they can be run essentially in parallel with an offset in start time. Both domains use the same workflow and scripts, with 3 exceptions: 1) the meteorological data for BC is formatted differently at its source and requires a different set of data download scripts, 2) Climate Toolbox does not have meteorological forecast data for BC, and 3) after calculating percentiles for BC, the percentile maps for BC and US are merged before being transferred. This happens in the B.C. family, which finishes after the U.S. family.
1.[2,3].1) meteorological: ecflow scripts to get, regrid, and disaggregate meteorological data to be useable as VIC inputs
1.[2,3].2) models: ecflow scripts to run VIC
1.[2,3].3) post_processing: ecflow scripts to merge data in time (one file per year, updated each day), calculate percentiles, and then merge percentiles in space (BC + US), then to transfer the percentiles to the NKN data server.
