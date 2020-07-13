# InfluxDB

A good installtion guide for InfluxDB [can be found here](https://docs.influxdata.com/influxdb/v1.8/introduction/install/).

By default, InfluxDB uses the following network ports:

* TCP port 8086 is available for client-server communication using the InfluxDB API.
* TCP port 8088 is available for the RPC service to perform back up and restore operations.

In addition to the ports above, InfluxDB also offers multiple plugins that may require custom ports. All port mappings can be modified through the [configuration file](https://docs.influxdata.com/influxdb/v1.8/administration/config), which is located at `/etc/influxdb/influxdb.conf` for default installations.

## Installation

Add the InfluxData repository with the following commands:

```shell
wget -qO- https://repos.influxdata.com/influxdb.key | sudo apt-key add -
source /etc/lsb-release
echo "deb https://repos.influxdata.com/${DISTRIB_ID,,} ${DISTRIB_CODENAME} stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
```

Then, install InfluxDB


```shell
sudo apt-get update && sudo apt-get install influxdb
```
and start the service

```shell
sudo service influxdb start
```

