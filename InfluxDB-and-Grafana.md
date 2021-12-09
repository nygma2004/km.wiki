This document is part of the my [Node-Red Server setup](https://github.com/nygma2004/km/wiki/Node-Red-Server), but the topic of time series database and reporting is a big enough subject to warrant a separate document.

## InfluxDB

Besides SQLite I want to use InfluxDB for primary storage of time series data, and Grafana to display the results. These components are available as docker images and well, but I decided to install everything manually. 

I have updated this section as earlier links was pointing to installing InfluxDB 1.x, but now 2.1 is also available. So I have uninstalled InfluxDB 1.8 and used [this article](https://citizix.com/how-to-install-and-configure-influxdb2-in-debian-11/) on how to install InfluxDB 2.1. You can follow the article as well, but I copied the important steps here:

Add the InfluxBD GPG key to our system:
```
wget -qO- https://repos.influxdata.com/influxdb.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/influxdb.gpg > /dev/null
```
Add the repo:
```
export DISTRIB_ID=$(lsb_release -si); export DISTRIB_CODENAME=$(lsb_release -sc)
echo "deb [signed-by=/etc/apt/trusted.gpg.d/influxdb.gpg] https://repos.influxdata.com/${DISTRIB_ID,,} ${DISTRIB_CODENAME} stable" | sudo tee /etc/apt/sources.list.d/influxdb.list > /dev/null
```
Update and install InfluxDB 2:
```
sudo apt-get update && sudo apt-get install influxdb2
```
Start the InfluxDB service:
```
sudo systemctl start influxdb
```
Make it auto start with every time the system boots:
```
sudo systemctl enable influxdb
```
Install the CLI user interface:
```
sudo apt install -y influxdb2-cli
```
At this point I had to restart my computer otherwise the setup will not work. Before you do anything, run setup to generate your initial settings: organization, admin user and password bucket name which will be your initial database and retention period. I set my bucket as `mydb` and retention period to `0` which is infinite.
```
influx setup
```
If everything goes right, you should be able to log into the InfluxBD UI on [http://localhost:8086/](http://localhost:8086/) with the user and password you just set above.

## Grafana

Grafana will be used for reporting and dashboarding functions. Please open this article on [installing Grafana for Debian](https://grafana.com/docs/grafana/latest/installation/debian/) and follow the `To install the latest Enterprise edition` section, but note to only execute the `Add this repository for stable releases` and not the beta. Once that is done, follow the instructions in the `Start the server with systemd` section. Once that is done as well, you should be able to launch Grafana on `http://192.168.xxx.xxx:3000/` logging in with admin/admin and change the default password during the first logon.

