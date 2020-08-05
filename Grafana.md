# Grafana


## Install Grafana

Make at first sure to be on the newest version

```bash
sudo apt-get update && sudo apt-get upgrade
```

Add the correct packages to obtain grafana via apt. Add the gpg key to install signed packages:

```bash
sudo wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -

```
and add this repo for the stable releases:

```bash
echo "deb https://packages.grafana.com/oss/deb stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list 
```

Make sure that your GPG key was correctly added to your key repository, enter `sudo apt-key list` to obtain 

```bash
pub   rsa2048 2017-01-24 [SC]
      4E40 DDF6 D76E 284A 4A67  80E4 8C8C 34C5 2409 8CB6
uid           [unknown] Grafana <info@grafana.com>
sub   rsa2048 2017-01-24 [E]
```

Now, install grafana binaries

```bash
sudo apt-get update && sudo apt-get install grafana
```

## Start the service

Start the service with init.d as

```bash
sudo service grafana-server start
```

and check the status of the service by:

```bash
sudo service grafana-server status
```
(with `:q` you can leave the display.)

Configure now the grafana service to start at boot

```bash
sudo update-rc.d grafana-server defaults
```
sometimes, you have to apply to other command to register it in the system control:

```bash
sudo systemctl enable grafana-server
```

## Add Database to Grafana

You can add a present database to grafana directly in the user interface of the admin panel in grafana.

By assuming that your influxDB database is called `home` and the user `grafana` is the user with the appropriated privileges, we can set up the `localhost` being the URL of the request (equivalent to 127.0.0.1). Influx service uses the default port 8086 to communicate the results. The whole setup look the like this

![](https://simonhearne.com/images/grafana1.png)



![](https://simonhearne.com/images/grafana2.png)

## Properly configuring Grafana

Before configuring any datasource for our new Grafana server, we can going to perform some mandatory steps in order to make sure that our Grafana is secure.

### Disable anonymous access

If you are using Grafana for personal usage only, you are not concerned about restricting the access to anonymous users. However, if you are running on production, you may want to restrict dashboards so that only authenticated users can see and modify them.

To configure this behaviour, we are going to disable anonymous access on our Grafana server. Navigate to your Grafana configuration file (as a reminder, located at /etc/grafana/grafana.ini if you kept default settings).

```bash
sudo nano /etc/grafana/grafana.ini
```

Search for the `[auth.anonymous]` section in the configuration file

```bash
#################################### Anonymous Auth ##########################
[auth.anonymous]
# enable anonymous access
enabled = false

# specify organization name that should be used for unauthenticated users
org_name = Main Org.

# specify role for unauthenticated users
org_role = Viewer
```
Set the enabled parameter to false, close your file, and restart your Grafana server, save the file with `CTRL + X` (confirm with `y`) and restart the service + inspect whether the status is alright:

```bash
sudo service grafana-server restart
sudo service grafana-server status
```

Revert changes if an error occurs.

### Disable new user registrations

The account that you created when you first launched your server will be used as an administrator account for your server. However, in order to prevent unallowed access, you may want to disable user registration. Natively, user registration is available at http://localhost:3000/signup

To disable user registration, head back to your configuration file

```bash
sudo nano /etc/grafana/grafana.ini
```
and perform the following changes to the section.

```bash
[users]
# disable user signup / registration
;allow_sign_up = false

# Allow non admin users to create organizations
;allow_org_create = true

# Set to true to automatically assign new users to the default organization (id 1)
;auto_assign_org = true
```

Restart and check the grafana service:

```bash
sudo service grafana-server restart
sudo service grafana-server status
```


# References

1. [Install Guide Grafana for Ubuntu 18.04](https://devconnected.com/how-to-install-grafana-on-ubuntu-18-04/)

