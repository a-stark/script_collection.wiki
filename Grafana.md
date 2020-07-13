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

## Add Database to Grafana

You can add a present database to grafana directly in the user interface of the admin panel in grafana.

By assuming that your influxDB database is called `home` and the user `grafana` is the user with the appropriated privileges, we can set up the `localhost` being the URL of the request (equivalent to 127.0.0.1). Influx service uses the default port 8086 to communicate the results. The whole setup look the like this

![](https://simonhearne.com/images/grafana1.png)



![](https://simonhearne.com/images/grafana2.png)

# References

1. [Install Guide Grafana for Ubuntu 18.04](https://devconnected.com/how-to-install-grafana-on-ubuntu-18-04/)

