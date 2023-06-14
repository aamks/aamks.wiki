# What results are available in AAMKS v2.0.0?
AAMKS offers a variety of statistics to quantify and describe comprehensively the level of fire safety in the building. As Monte Carlo approach is used to evaluate those quantities the vast majority of parameters is expressed as probabilities functions or risks. However, this section provides the description of parameters and methods used to evaluate those summaries.

Results can be accessed in web-based GUI in "Simulations" section at the moment. Keep in mind that the software is extensively developed at the moment and some fundamental changes may be introduced in the future.


## Fire environment
AAMKS software uses CFAST zone model by NIST to calculate fire behaviour. You can find detailed documentation of CFAST [here](https://pages.nist.gov/cfast/manuals.html). However, issues of the most significant importance for AAMKS post-process will be revoked here.

CFAST returns two sets of results functions, uniform in each layer (accordingly named upper and lower or hot and cold). Default time resolution for result output coded in our scripts is 10 s. (Note that `.smv` animation is written every 100 s). We use the following data from each iteration to evaluate conditions in the building:

* gas temperature;
* smoke obscuration;
* concentrations of the following species:
    * carbon monoxide ($CO$),
    * carbon dioxide ($CO_2$),
    * hydrogen cyanide ($HCN$),
    * hydrogen chloride ($HCl$),
    * oxygen ($O_2$).

This detailed data is not directly available from user-level interface of AAMKS. More advanced users, however, can easily access it from worker-level directories, ie. `/home/aamks_users/user1/project1/scenario1/workers/*/` (see chapter ???about catalogues structure???).

### ASET (Available Safe Egress Time)



## Evacuation statistics
We use our own A-Evac model to calculate the egress process. This is simple hydraulic agent model with collision-avoiding implemented via RVO2 library. Also the model is in active development stage at the moment and major improvements will be introduced in the future. Although, the aim of the model will remain the same: to calculate the position of each agent at certain timestep. Detailed description of the model can be found [here].

### RSET (Required Safe Egress Time)
The evacuation process is assumed to be finished when all evacuees escaped from building. This time is assumed to be _RSET (Required Safe Egrees Time)_ in the whole post-processing. 

However, there are particular and isolated cases when some agents are "stuck". In order to prevent endless evacuation due to the error that cannot be predicted we introduced also another criterion for RSET. If the first criterion (all out) is not met we assume RSET is the time when 98% of agents evacuated successfully plus 30 s. 


## ~~Structure behaviour (not supported at the moment)~~

# How results are processed?
Iteration output data are processed on each node right after finishing the fire and evacuation calculations. Next, processed results are collected and send to the server in order to be written to overall database. Server gathers preliminary processed iteration results consequently from each node. It is user's call when this data will be prepared to be visualised. One can run visualisation script at any moment and look up the results summary in "Simulations" section. Keep in mind that at early stage of multisimulation not all results may be available.


## Probability functions
Basic output statistics are _PDFs (Probability Density Functions)_ and _CDFS (Cumulated Distribution Functions).

### CDF of RSET 
Each iteration returns integer value of RSET. Those values gathered together are used

### CDF of ASET
### Smoke layer temperature
### Smoke layer height
###
## Risk assessment
### Individual risk
### Societal risk
## Heatmaps
# How to interpret the results?
## Threshold values
## Life Cost Optimisation (LCO)
## As Low As Reasonable Applicable (ALARP)