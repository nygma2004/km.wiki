This document is about setting up my new Node-Red server, which this time is not a Raspberry Pi, but a refurbished micro PC: DELL Optiplex 7040 DM (i3-6100T, 8GB DDR4 RAM, 256GB SSD, no ODD). I decided to install Debian on this machines because I have limited Linux experience. Since Raspbian is based on Debian that will be the least steep learning curve for me switching between two "different" OS.

I will be installing the following on this machine:
- Debian 11
- Node-Red

## Debian install

Download the latest version of Debian from the this link: [https://www.debian.org/distrib/netinst](https://www.debian.org/distrib/netinst)
Download the amd64 version, flash the ISO file on a pendrive using for example with Etcher, and boot from the pendrive.

I choose the Simple install not graphical install. There are a lot of questions during the install. There are obvious ones like the root password and another initial user/password, but for anything else I just selected the default settings. There was a question about components to install in which I added SSH server and Web Server.
During the setup process you set up a non-root user which is like the pi user on raspberry pi. I am using this user to install Node-Red and other software and for this reason which user needs to be able to sudo. For me the 2nd process [in this article](https://www.how2shout.com/linux/2-ways-to-add-users-to-sudoers-group-in-debian-11/) worked.

I am not sure what I have done wrong, but SSH did not work after install. I followed [step 1-3 from this article](https://linoxide.com/how-to-enable-ssh-on-debian/).

Also I executed the following command that disabled, sleep, hibernation and suspend mode on my server, as it was going into sleep mode:
```
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

## Node-Red Install

Installing Node-Red is very easy, we can just use the [bash script](https://nodered.org/docs/getting-started/raspberrypi) same as used to update Node-Red. I know normally we run the bash script without sudo, but I had to use sudo this time. I have to admit I don't know why. Also Debian does not include curl, so install curl first, it is explained in the linked article above.

Since we are at Node-Red 2.x, there is admin init to set up the initial settings.

```
node-red admin init
```

And to make sure Node-Red starts at system boot, I also executed this:

```
sudo systemctl enable nodered.service
```

The admin init takes care of a lot of things in the settings.js but I wanted to make a few more changes. This is found in the /home/xxx/.node-red/ folder.

I am using httpStatic folder a lot, and I wanted to use it here as well. This is a question in the admin init as well, but this is how you enable in the settings.js. Of course xxx is your userid.
```
    httpStatic: '/home/xxx/node-red-static/',
```

And I also wanted to change the default context storage, so default is the memory storage, but file storage is also possible:
```
    contextStorage: {
      default: "memoryOnly",
      memoryOnly: { module: 'memory' },
      file: { module: 'localfilesystem' }
    }
```

Don't forget to add ',' at the end if this is not at the end of settings.

And with this Node-Red setup is complete and it will run now.

## Install Canvas

There is one specific node I really like to use which is chart-image. This generates charts and saves them in PNG that I can send over Telegram or email, and that needs a few bits to install. First of all some prerequisite libraries:
```
sudo apt-get install build-essential libcairo2-dev libpango1.0-dev libjpeg-dev libgif-dev librsvg2-dev
```
Than the actual canvas:
```
npm install canvas
```
And finally I can add the node in Node-Red Palette Manager: `node-red-contrib-chart-image`.

## SQLite and myphpAdmin

My plan is to use InfluxDB and Grafana, but I still want to use SQLite for light database storage and also for all my existing flows. And I made an issue here, I installed myphpAdmin, and only after I realized that I need phpLiteAdmin. phpLiteAdmin is designed for SQLite databased, myphpAdmin is for more "traditional" databases. Still, I left this in the document, you decide which one you need.

So first install SQLite:
```
sudo apt install sqlite3
```
And also create a folder for the database files: `/home/xxx/sqlite/`

Now we need Apache2 web server with php support for the phpLightAdmin. Apache2 is already installed with Debian, so I need to add php. I just followed [this article](https://tecadmin.net/how-to-install-php-on-debian-11/).
```
sudo service apache2 restart
```
If you want to make sure that everything is working you can find a sample php file [in this article](https://randomnerdtutorials.com/how-to-install-phpliteadmin-database-in-a-raspberry-pi/). It was all working for me at this point.

Now we can install phpmyAdmin to manage the SQLite databases. I followed [this article](https://computingforgeeks.com/install-phpmyadmin-with-apache-on-debian/) for that. 

It looks like something has changes in mymsqli, but I managed to install with the below command and after restarting apache2 the phpmyAdmin screen loaded:
```
sudo apt-get install php-mysql
sudo systemctl restart apache2
```


I also prepared the `/home/xxx/sqlite` so it is accessible by root:
```
cd /home/xxx/
sudo chmod 777 sqlite
sudo chmod 777 sqlite/* (not needed if no subdirs)
sudo chown root:root sqlite
sudo chown root:root sqlite/* (not needed if no subdirs)
```
And finally install the SQlite node in Node-Red: `node-red-node-sqlite`.


## phpLiteAdmin

Does not work:
```
sudo apt-get update
sudo apt-get install phpliteadmin
sudo service apache2 restart
```
It looks like the current version of phpliteadmin does not work correctly with php8. It is not yet fixed in the current release, but I was able to fix this with dev version. This is documented in this [issue](https://bitbucket.org/phpliteadmin/public/issues/391/not-compatible-with-the-current-version-of). So I downloaded the dev version and overwritten the installed files in `/usr/share/phpliteadmin`.
```
cd /usr/share/phpliteadmin/
sudo wget https://www.phpliteadmin.org/phpliteadmin-dev.zip
sudo unzip phpliteadmin-dev.zip
```
And maybe it is also related to the php version, but I also had to make a small change in: `/etc/apache2/conf-enabled/phpliteadmin.conf` file. I have removed the `<IfModule...` and `</IfModule>` section around the `Alias` line. And after that restart apache2 with `sudo service apache2 restart`.

Finally edit the `/user/share/phpliteadmin/phpliteadmin.config.php` file. I uncommented the password and set a password for the liteadmin and also set the `/home/xxx/sqlite` folder that I have created to store my SQLite files.

## MQTT

Obviously we need MQTT to talk to local devices. These lines will install the MQTT server. When you issue the last command you should see the MQTT Broker service as `active (running)`.

```
sudo apt install mosquitto mosquitto-clients
sudo systemctl enable mosquitto
sudo systemctl status mosquitto
```

Now, let's configure the MQTT broker, edit `/etc/mosquitto/mosquitto.conf` and add the following two lines at the end of the file:
```
listener 1883
allow_anonymous false
password_file /etc/mosquitto/pwfile
```
Now, we need to set up the password file
```
cd /etc/mosquitto/
sudo nano pwfile
```
Just press Ctrl+O and Ctrl+X to save the empty file.
And now save a MQTT user and password into the password file. XXX is the username and YYY is the password:
```
sudo mosquitto_passwd -b /etc/mosquitto/pwfile XXX YYY
```
And finally we need to restart mosquitto to it re-reads the new configuration. Execute the first command which will return a number and replace PID with that number is the second command:
```
pgrep mosquitto
sudo kill -9 PID
```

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

## System Monitoring

On my old RaspberryPi server, I used to monitor the CPU temperature and I wanted to do the same. So I installed a few monitoring packages so I can import the data into Node-Red:
```
sudo apt install hddtemp lm-sensors
```
You can check temperature sensors using command `sensors` and hdd temperature using command `sudo hddtemp /dev/sda`. All is explained in [this article](https://phoenixnap.com/kb/linux-cpu-temp). I will be using this to extend my system monitoring components in Node-Red. Btw, `sensors -j` returns the information in json format :)

Running hddtemp requires sudo and with the current setting it needs a password to use sudo. So I added this to no password list in visudo. Enter this command:
```
sudo visudo
```
and replace the line we added in the beginning. 'xxx' is obviously your userid. So the existing line:
```
xxx     ALL=(ALL:ALL) ALL
```
to
```
xxx     ALL=(ALL) NOPASSWD:/usr/sbin/hddtemp
```
This will allow hddtemp to be executed with sudo but without a password. That will allow this command to be executed from an exec node in Node-Red.
