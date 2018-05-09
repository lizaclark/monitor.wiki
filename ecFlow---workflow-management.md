The workflow for the hydrologic portion of the [Climate Toolbox](https://climatetoolbox.org/tool/Climate-Mapper) is controlled by the [ecFlow](https://software.ecmwf.int/wiki/display/ECFLOW) workflow manager. An ecFlow server is run on a master node and submits jobs that are triggered by time, event, or completion of other tasks. Tasks are divided into families, each of which can have its own variables.

ecFlow has a fantastic [tutorial](https://software.ecmwf.int/wiki/display/ECFLOW/Tutorial), so instructions for using ecFlow will not be duplicated here, just some commands for everyday use.

### Families for UW Hydro portion of Climate Toolbox:
* *processes:* This is the over-arching suite name. It is broken into 3 sub-families, one which holds shared tasks and scripts, and the other two of which farm out tasks based on the region of interest.
  * *[main](https://github.com/lizaclark/monitor/tree/develop/tools/bin/ecflow/processes/main):* This directory includes all of the python scripts that are shared between families
    * *[meteorological](https://github.com/lizaclark/monitor/tree/develop/tools/bin/ecflow/processes/main/meteorological):* python scripts to get, regrid, and disaggregate meteorological data to be useable as VIC inputs. [details](https://github.com/lizaclark/monitor/wiki/Meteorology)
    * *[models](https://github.com/lizaclark/monitor/tree/develop/tools/bin/ecflow/processes/main/models):* python scripts to run VIC. [details](https://github.com/lizaclark/monitor/wiki/Hydrology)
    * *[post_processing](https://github.com/lizaclark/monitor/tree/develop/tools/bin/ecflow/processes/main/post_processing):* python scripts to merge data in time (one file per year, updated each day), calculate percentiles, and then merge percentiles in space, then to transfer the percentiles to the NKN data server. [details](https://github.com/lizaclark/monitor/wiki/Percentiles)
  * *[US](https://github.com/lizaclark/monitor/tree/develop/tools/bin/ecflow/processes/US):* The WORKING_CFG_FILE here is defined to point to directories and files specific to the U.S. portion of the PNW domain.
    * *[meteorological](https://github.com/Ulizaclark/monitor/tree/develop/tools/bin/ecflow/processes/US/meteorological):* ecflow scripts to get, regrid, and disaggregate meteorological data to be useable as VIC inputs for US
    * *[models](https://github.com/lizaclark/monitor/tree/develop/tools/bin/ecflow/processes/US/models):* ecflow scripts to run VIC for US
    * *[post_processing](https://github.com/lizaclark/monitor/tree/develop/tools/bin/ecflow/processes/US/post_processing):* ecflow scripts to merge data in time (one file per year, updated each day), calculate percentiles for US, then to transfer the percentiles to the NKN data server.
  * *[BC](https://github.com/lizaclark/monitor/tree/develop/tools/bin/ecflow/processes/BC):* The WORKING_CFG_FILE here is defined to point to directories and files specific to the British Columbia portion of the PNW domain.
The purpose for dividing the families this way is that the U.S. domain has data available earlier than the B.C. domain, so they can be run essentially in parallel with an offset in start time. Both domains use the same workflow and scripts, with 3 exceptions: 1) the meteorological data for BC is formatted differently at its source and requires a different set of data download scripts, 2) Climate Toolbox does not have meteorological forecast data for BC, and 3) after calculating percentiles for BC, the percentile maps for BC and US are merged before being transferred. This happens in the B.C. family, which finishes after the U.S. family.
    * *[meteorological](https://github.com/lizaclark/monitor/tree/develop/tools/bin/ecflow/processes/BC/meteorological):* ecflow scripts to get, regrid, and disaggregate meteorological data to be useable as VIC inputs for British Columbia
    * *[models](https://github.com/lizaclark/monitor/tree/develop/tools/bin/ecflow/processes/BC/models):* ecflow scripts to run VIC for British Columbia
    * *[post_processing](https://github.com/lizaclark/monitor/tree/develop/tools/bin/ecflow/processes/BC/post_processing):* ecflow scripts to merge data in time (one file per year, updated each day), calculate percentiles for British Columbia, and then merge percentiles in space (BC + US), then to transfer the percentiles to the NKN data server.

### Steps for starting a suite in an ecflow server:
```
# start the server, run from climate_toolbox/server_logs. All other commands can be run anywhere
ecflow_server &

# check server status
ecflow_client --stats

# change server status from "HALTED" to "RUNNING"
ecflow_client --restart

# load suite definition file
ecflow_client --load monitor/tools/bin/ecflow/def_files/suite.def

# start suite named "processes"
ecflow_client --begin=/processes

# get information on current suite status, including variable values, server time
ecflow_client --get_state

# return status of just the tasks
ecflow_client --get_state | grep task

# If you need to start the suite manually (if after 1:30 pm or running previous day or testing something)
# this task will set off a chain of tasks in family US. 
ecflow_client --run /processes/US/meteorological/get_metdata

# If you add BC, also run the following. This task will set off a chain of tasks in family BC.
ecflow_client --run /processes/BC/meteorological/get_metdata
```
### Other quick and easy ecflow commands
`ecflow_client --help`: get a list of commands available from the command line interface (CLI)<br>
`ecflow_client --force=aborted /processes/family1/family2/task`: change job status to aborted. Useful if a job is no longer running but failed in a way that did not trigger the `ecflow_client abort=trap` command such that the status is "active". On a queued system, the `ecflow_client --kill` command should run `qdel jobid`, but it doesn't tell the server that the job is no longer active.<br>