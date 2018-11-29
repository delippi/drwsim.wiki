# Simulating Observations
## 1. Set up 
Edit the following:  
`namelist`  
`run.ksh` [The following configuration creates 3 simulated drw bufr files: one for 06z, 12z, and 18z.]  
* FHMIN_GFS=6
* FHMAX_GFS=18
* FHOUT_GFS=1
* FHOUT_GDAS=6

Run time: [4:10:15]

## 2. Output
Four new directories are created:
* `simbufr` [contains the observation bufr files.]
* `simsetup` [contains the setup scripts for each analysis time.]
* `simnml` [contains the namelists for each analysis time.]
* `simlog` [contains the log files.]