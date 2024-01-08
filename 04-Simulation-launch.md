**WIKI PAGES ARE CURRENTLY UNDER DEVELOPMENT**

# Requirements
Environment should be configured according to [this wiki page](https://github.com/aamks/aamks/wiki/02-Installation/)
# Launching multisimulation
Hit `Launch` button in the menu. Wait until you see a green dialog `X simulations launched`. This 
may take a while, since Monte Carlo sampling process is called directly from web browser.
# Managing jobs
GUI offers limited control of your jobs processing. Switch to 'Manage jobs' in menu on the left-hand side.
## Check status
You can check what is the status of your multisimulation iterations. Click 'Check status' button.
You will find there all iterations of the scenario with their status code and short description.
### Status codes
| Code | Description                                                   |
|------|---------------------------------------------------------------|
| 0    | Iteration finished without any error                          |
| 1    | Unknown error                                                 |
| 10   | Unknown error in setting up simulation on worker              |
| 11   | Error in creating workspaces                                   |
| 12   | Downloading conf.json failed                                   |
| 13   | Downloading evac.json failed                                   |
| 14   | Downloading aamks.sqlite failed                                |
| 15   | Downloading cfast.in failed                                    |
| 16   | Downloading $AAMKS_PATH/evac/conf.json failed                  |
| 17   | Loading evac.json failed                                       |
| 20   | Unknown CFAST error                                           |
| 21   | CFAST timeout (after 600 s)                                    |
| 22   | CFAST pressure error                                          |
| 30   | Unknown Evac error                                            |
| 31   | Error in setting up floors (evac.rvo2_dto.EvacEnv)             |
| 32   | Error in connecting with smoke query (fires.partition_query.PartitionQuery) |
| 33   | Error reading smoke query record (fires.partition_query.PartitionQuery.cfast_has_time()) |
| 90   | Iteration halted remotely (cancelled at the queuing stage)    |
| 91   | Iteration halted manually (also this code has to be set by hand) |
| 100  | Job allocated succesfully    |
| 101  | CFAST simulation launched    |
| 102  | CFAST simulation finished    |


## Check convergence

Convergence check can be launched with **Check convergence** button placed in the upper part of the website. 
Convergence is calculated with individual risk parameter. Along with processing other results AAMKS will
check how mean individual risk has cumulatively changed in subsequent iterations. Those values are enclosed
by Root Mean Squared Error with 95% confidence interval boundaries. Also mean value of risk for all available
data is plotted as grey horizontal dashes.

Since whole postprocess is launched to calculate convergence all results will be available in **Summary**
section when you use **Check convergence** button. And the other way round - once you use **Launch postprocessing**
from **Summary** section convergence plot will be updated as well.

## Halting simulations
Jobs that are still queued but has not been sent to workers yet can be canceled remotely.  Push 'Remove jobs'
 button. You will see output gathered in table similar to this:

|Iteration|Halted?|Status|
|------|--------|-------------|
|632 | NO| 90|
|631 | NO| 1|
|633 | OK||
 
`632` is an example of iteration name. It corresponds to iteration name in **Animator** and CSV database downloaded from the **Summary** section.

`NO` or `OK` are general halting statuses. Both means that cancelling request was send to the server. `OK` means that server found the job in queue and will ignore it if it was not sent to worker yet (but at the moment you won't know if it did). `NO` means that your job has not been found in gearman's queue. There can be few causes of that, but the most probable is that this job has been already finished and is not present in queue anymore.

To learn more about status codes look at [this section](https://github.com/aamks/aamks/wiki/04-Simulation-launch#status-codes).

On the right hand side summary in terms of number of halted jobs is prompted.

_Note that removing jobs from queue has some latency. Once you remove all queued jobs some of them were already sent 
to compute-nodes and are calculated at the moment. While nodes will be sending results statuses of those jobs will 
change. So, you can observe slight changes in statuses some time after removing all jobs from queue.
When you hit **Remove jobs** button and in summary section there is _0 jobs removed from queue_ prompted, you
 can be sure that all jobs (iterations) of your scenario have their definite status attributed._


# Logs
There is limited access to AAMKS logs from web GUI due to its scattered architecture. Your administrator can provide you
 with some logs and you should look for the reason of errors with his/her help. 
# Troubleshooting 
*Here the most popular problems or errors with the software will be gathered as beta-tests progress.*
