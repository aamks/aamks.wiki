**WIKI PAGES ARE CURRENTLY UNDER DEVELOPMENT**

AAMKS was designed to be used in HPC Linux clusters with star-topology. Hereafter you will find brief instructions
how to set up AAMKS environment on your machines.

First you need to do is to download AAMKS repository from this github repository.

`https://github.com/aamks/aamks`

You will need this repo only for installation launch. Minimum of required files are: `installer/worker_install.sh`
and `installer/server_install.sh`. One should also set up configuration file. An example can be find in
`installer/config`. Other files will be downloaded automatically in the process.

*To try out the version our team currently work on, please contact us at projectaamks@gmail.com.*

*Read all the scripts of software carefully before you install the software. It comes with no warranty and
you use it on your own and full responsibility.*

# Cluster installation
Our software use classic star-topology. Head-node (server), launches calculations, manages tasks queue,
hosts databases and the GUI website.
Compute-nodes (workers) of your cluster hold worker processes (as many as you want) and perform the majority
of calculations.


## Head-node (server)
1. Set up the `config` file and alter environmental variables. Use head-node IP for `AAMKS_SERVER`. Choose
 queue manager - set `redis` or `gearman` (deprecated) as `AAMKS_WORKER`.

2. Install AAMKS and set up all variables - run `worker_install.sh`, check all the settings and proceed. Use `--help`
 if you are not sure.

3. Set up server configuration - run `server_install.sh`. Check all the settings and proceed. Use `--help` if you are
 not sure what do do next.

4. Share `/home/aamks_users` in your local network. This is the location where all output files will be stored. Configure an NFS Server on the server machine and mount this location in `/mnt/aamks_users` on the workers. Usually it requires adding relevant line to `/etc/exports`. 

5. Alter your `postgresql` settings. It will allow web GUI and workers to log data into it. Change authentication
method for `aamks` database to `md5`. Usually it requires adding/changing relevant line in
`/etc/postgresql/[version]/main/pg_hba.conf`.

6. Set up `apache2` server to host web GUI. Usually it requires linking `$AAMKS_PATH/gui` apache directory...
Additional steps are required to host GUI on Internet. 

7. Set up your network - modify `/etc/aamksconf.json`. And exemplary file can be found in `installer/aamksconf.json`
in the repository.
    * `AAMKS_SERVER` should be set to IP of your machine. `AAMKS_NETCOF` is a section where compute-nodes whereabouts
are saved. 
    * You set how many worker processes you will demand from each of `networks` nodes in `enabled_networks` section.
    * In `networks` you can define as many networks as you like. For each network you should specify MAC address of
 nodes' network interfaces, IPs (local in case of redis or gearman LAN nodes, global in case of gearman WAN nodes).

## Compute-node (worker)
You can use `manager/manager.py` and `redis_aamks/manager.py` scripts to manage AAMKS on your cluster remotely.

1. Set up the `config` file and alter environmental variables. Use head-node IP for `AAMKS_SERVER`. Choose
 queue manager - set `redis` or `gearman` (deprecated) as `AAMKS_WORKER`.

2. Install AAMKS and set up all variables - run `worker_install.sh`, check all the settings and proceed. Use `--help`
 if you are not sure.

3. Mount server's `/home/aamks_users` (by default) directory to `/mnt/aamks_users`. This is usually done with `mount`
command. Consider adding relevant line to `/etc/fstab` in order to mount this catalogue on startup.

## Set up email service
In order to provide resilient service we come with email verification. It is not necessary step for AAMKS to work, however
firmly advised in order to avoid mistakes and allow password reset function to work properly.

To sending emails from AAMKS server we chose ElasticEmail with their Email API. This service is free in certain
limits. Refer to ElacticEmail website for more information on pricing and licensing.
1. Register free account on [Elastic Email](https://elasticemail.com/).
2. Verify your email address or domain for sending emails. In Settings go to Domains tab, Manage domains and click 
button Start verification. Check your mailbox for link to confirm address. Edit `vi /etc/apache2/envvars` and set 
`AAMKS_MAIL_SENDER` as your verified email.
3. Create an API Key in Settings. Go to API tab and create additional API key. Enter name and choose permissions level.
"Send email via HTTP" is required. Save API Key to your `vi /etc/apache2/envvars` to `AAMKS_MAIL_API_KEY` variable and
 restart apache `sudo systemctl restart apache2`.
4. Create templates. You can use our templates or make your own. From `gui/mail_template` folder you can copy code and 
images and upload them to ElasticEmail server. We use `activation` and `password_reset` names and passing `url` parameter. 
Now, make sure that `AAMKS_USE_MAIL` is set to 1 and you can sending emails for activation new accounts and for resetting 
passwords.

# Docker installation
Visit this site to learn more about docker-based installation: https://aamks.szach.in/?node=download. Be informed that
this is not the latest version of the software that is hosted there. If you need an up-to-date docker continer
contact us at projectaamks@gmail.com

# Local installation
Run local and worker installation on the same machine. Remember to set up `AAMKS_WORKER` to `local` and
 worker/server IPs to `localhost`.
