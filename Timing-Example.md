**Example: Start system on May 12 (forecast downloaded on May 11 as noted)**
## MONITOR
* Each day the meteorology data is updated to the previous day. The most recent 60 days are conditional and subject to change, so we run MetSim and VIC starting 60 days prior to the current date so that they start from a state that is not based on conditional data.
<br>**Example: gridMET data is uploaded for March 12-May 11. MetSim and VIC will be run for March 12-May 11.**
* MetSim uses a state file that starts 90 days prior to the first day of the subdaily data disaggregation. For the MONITOR period, in #5 above, we download 90 days prior to the first day of the MONITOR.
<br>**Example: The MetSim state file contains daily data for Dec. 11-March 11.**
* VIC uses a state file for the day prior to the start of our available gridMET data. To generate the state file for tomorrow, the state of the simulation is saved on the first day of our available gridMET data. The state is also saved on the last day of the simulation for use as initial conditions in the medium range forecasts.
<br>**Example: Runs start from the VIC state file for March 11. One VIC state file is written on March 12. Another is written on May 11.**
* In post processing the fluxes are merged with previous simulations to make an annual flux file for use in runoff accumulation calculations.
<br>**Example: VIC output from March 12-May 11 overwrites any existing values for those dates in an annual flux file to produce a Jan. 1-May 11 flux file.**
## MED_FCST
* On the 11th of each month, 30 days of CFSv2 forecasts are downloaded. It starts the following day.
<br>**Example: CFSv2 is downloaded for May 12-June 10 on May 11.**
* On the 12th of each month, MetSim is initialized with state from MONITOR
<br>**Example: MetSim state file is created by MONITOR on May 12 and has data for Feb. 11-May 11.**
* On the 12th of each month, VIC uses a state file for the day prior to the start of our available CFSv2 data. 
<br>**Example: VIC is run on May 12 for the period May 12-June 10. Runs start from the VIC state file for May 11. One VIC state file is written on June 10.**
* On the 12th of each month, in post processing the fluxes may be merged with the annual flux file related to the MONITOR (saved to another file) to make an annual flux file for use in runoff accumulation calculations.
<br>**Example: VIC output from May 12-June 10 would be appended.**
## SEAS_FCST
* On the 11th of each month, 6 months of NMME forecasts are downloaded. It starts the first of the following month.
<br>**Example: NMME is downloaded for June 1-Dec. 31 on May 11.**
* On the 12th of each month, MetSim is initialized with state from MED_FCST
<br>**Example: MetSim state file is created by MED_FCST on May 12 and has data for March 12-June 10.**
* On the 12th of each month, VIC uses a state file written by MED_FCST to initialize runs with NMME data. 
<br>**Example: VIC is run on May 12 for the period June 11-Dec. 31. Runs start from the VIC state file from June 10. No VIC state files are written.**
* On the 12th of each month, in post-processing the fluxes may be merged with the annual flux file related to the MED_FCST (saved to another file) to make an annual flux file for use in runoff accumulation calculations.
<br>**Example: VIC output from June 11-Dec. 31 would be appended.**