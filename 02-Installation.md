**WIKI PAGES ARE CURRENTLY UNDER DEVELOPMENT**

# Local installation
Run local and worker installation on the same machine. Remember to set up `AAMKS_WORKER` to local and worker/server IPs to localhost.
# Network installation
To try out the version our team currently work on, please contact us at projectaamks@gmail.com.
## Docker installation
Visit this site to learn more about docker-based installation: https://aamks.szach.in/?node=download. Be informed that this is not the latest version of the software.
## Server
Download the software and run `server_install.sh` from `installer`.
## Workers
Download the software and run `worker_install.sh` from `installer`.
## Gearman configuration
Add all workers to gearman using `manager.py` from `manager`.
## Network configuration
Since 2023-09-20 AAMKS is designed to operate in local networks. One should configure server and workers to share resources and communicate with each other.
### Mounting resources
### Setting up communication protocols
### Whatever else should be done
# Set up email service
To sending emails from AAMKS server we choose ElasticEmail with their Email API. 
## Register account on ElasticEmail 
Register free account on [Elastic Email](https://elasticemail.com/).
## Verify your domain
Verify your email address or domain to sending emails. In Settings go to Domains tab, Manage domains and click button Start verification. Check your mailbox for link to confirm address. Edit `vi /etc/apache2/envvars` and set "AAMKS_MAIL_SENDER" as your verified email.
## Create an API Key
Create API Key in Settings go to API tab and create additional API key. Enter name and choose permissions level. "Send email via HTTP" is required. Save API Key to your `vi /etc/apache2/envvars` to "AAMKS_MAIL_API_KEY" variable and restart apache `sudo systemctl restart apache2`.
## Create templates
You can using our templates. From gui/mail_template folder you can copy code and images and upload them to ElasticEmail server. We use "activation" and "password_reset" names and passing "url" parameter. 
Now, make sure that "AAMKS_USE_MAIL" is set to 1 and you can sending emails for activation new accounts and for resetting passwords.
