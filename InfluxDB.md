# InfluxDB

A good installtion guide for InfluxDB [can be found here](https://docs.influxdata.com/influxdb/v1.8/introduction/install/).

By default, InfluxDB uses the following network ports:

* TCP port 8086 is available for client-server communication using the InfluxDB API.
* TCP port 8088 is available for the RPC service to perform back up and restore operations.

In addition to the ports above, InfluxDB also offers multiple plugins that may require custom ports. All port mappings can be modified through the [configuration file](https://docs.influxdata.com/influxdb/v1.8/administration/config), which is located at `/etc/influxdb/influxdb.conf` for default installations.

## Installation of InfluxDB

Add the InfluxData repository with the following commands (for an ubuntu user):

```bash
wget -qO- https://repos.influxdata.com/influxdb.key | sudo apt-key add -
source /etc/lsb-release
echo "deb https://repos.influxdata.com/${DISTRIB_ID,,} ${DISTRIB_CODENAME} stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
```
For a debian user, we utilize

```bash
wget -qO- https://repos.influxdata.com/influxdb.key | sudo apt-key add -
source /etc/os-release
echo "deb https://repos.influxdata.com/${DISTRIB_ID,,} ${DISTRIB_CODENAME} stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
```

Make sure that the `apt-transport-https` package is installed as it is required to obtain influxDB:

```bash
sudo apt-get install apt-transport-https ca-certificates
```

Then, install InfluxDB and register it being started at the boot up

```bash
sudo apt-get update && sudo apt-get install influxdb
sudo systemctl unmask influxdb.service
```
and start the service

```shell
sudo service influxdb start
```

Check the status of influxDB b

```bash
sudo service influxdb status
```
(You can end the status display with `:q`.)

## Creating a Database and User

Run the database service with `influx`, now in the appearing terminal we will create a `grafana` user with the following statements:

```influx
create database homedata
use homedata

create user grafana with password '<passwordhere>' with all privileges
grant all privileges on homedata to grafana

show users

user admin
---- -----
grafana true
```

Note that the `grafana` user is now an admin user. To exit the `influx` command line, enter `exit`, done.

## Configuring InfluxDB OSS

The system has internal defaults for every configuration file setting. View the default configuration settings with the `influxd config` command.

Note: If InfluxDB is being deployed on a publicly accessible endpoint, we strongly recommend authentication be enabled. Otherwise the data will be publicly available to any unauthenticated user. The default settings do NOT enable authentication and authorization. Further, authentication and authorization should not be solely relied upon to prevent access and protect data from malicious actors. If additional security or compliance features are desired, InfluxDB should be run behind a third-party service. Review the authentication and authorization settings.

Most of the settings in the local configuration file (/etc/influxdb/influxdb.conf) are commented out; all commented-out settings will be determined by the internal defaults. Any uncommented settings in the local configuration file override the internal defaults. Note that the local configuration file does not need to include every configuration setting.

There are two ways to launch InfluxDB with your configuration file:

Point the process to the correct configuration file by using the -config option:

influxd -config /etc/influxdb/influxdb.conf
Set the environment variable INFLUXDB_CONFIG_PATH to the path of your configuration file and start the process. For example:

echo $INFLUXDB_CONFIG_PATH
/etc/influxdb/influxdb.conf

influxd
InfluxDB first checks for the -config option and then for the environment variable.

See the Configuration documentation for more information

## Installation of Python bindings

In case the pip manager does not exists, install it first

```bash
sudo apt install python-pip
```

And then use pip to install the python packages `psutil` and `influxdb`:

```bash
sudo pip install psutil influxdb
```
Now, you have the python bindings. With the following script `stats-influx.py` below, you can obtain data from the system, connect to the database and write them into the database.

```python
#!/usr/bin/env python

import datetime
import psutil
from influxdb import InfluxDBClient

# influx configuration - edit these
ifuser = "grafana"
ifpass = "<yourpassword>"
ifdb   = "home"
ifhost = "127.0.0.1"
ifport = 8086
measurement_name = "system"

# take a timestamp for this measurement
time = datetime.datetime.utcnow()

# collect some stats from psutil
disk = psutil.disk_usage('/')
mem = psutil.virtual_memory()
load = psutil.getloadavg()

# format the data as a single measurement for influx
body = [
    {
        "measurement": measurement_name,
        "time": time,
        "fields": {
            "load_1": load[0],
            "load_5": load[1],
            "load_15": load[2],
            "disk_percent": disk.percent,
            "disk_free": disk.free,
            "disk_used": disk.used,
            "mem_percent": mem.percent,
            "mem_free": mem.free,
            "mem_used": mem.used,
        }
    }
]

# connect to influx
ifclient = InfluxDBClient(ifhost,ifport,ifuser,ifpass,ifdb)

# write the measurement
ifclient.write_points(body)
```

If you want to make this script executable, apply

```bash
chmod +x stats-influx.py
```
to it.




# References

1. InfluxdB official documentation
https://docs.influxdata.com/influxdb/v1.8/introduction/install/
2. Installing InfluxDB & Grafana on Raspberry Pi
https://simonhearne.com/2020/pi-influx-grafana/
3. 
