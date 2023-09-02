**WIKI PAGES ARE CURRENTLY UNDER DEVELOPMENT**

# Requirements
Environment should be configured according to [this wiki page](https://github.com/aamks/aamks/wiki/02-Installation/)
# Launching multisimulation
Hit `Launch` button in the menu. Wait until you see green dialog `X simulations launched`.
# Halting simulations
Jobs that are in queue but has not been sent to workers yet can be canceled remotely. Switch to 'Halt jobs' in menu on the left-hand side and push 'Halt current scenario' button. You will see output similar to this:
```
Job ID --> Halting status
---------------------------
H:server_name:632 --> NO (halted)
H:server_name:632 --> NO ()
H:server_name:633--> OK
``` 
`H:server_name:X` is the name of gearman job.

`NO (Y)` or `OK` are halting statuses. Both means that cancelling request was send to the server. `OK` means that server found the job in queue and will ignore it if it was not sent to worker yet (but at the moment you won't know if it did). `NO (Y)` means that your job has not been found in queue and `Y` is status read from PSQL database. PSQL status `halted` means that this job has already been halted.

If `Y` is empty or if you received different output on 'Halt jobs' site than described above, please contact your administrator.

# Logs
There is limited access to AAMKS logs due to its scattered architecture. Your administrator can provide you with some logs and you should look for the reason of errors with his/her help.
# Troubleshooting 
Here the most popular problems or errors with the software will be gathered as beta-tests progress.