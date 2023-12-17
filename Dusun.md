# Zigbee2MQTT Setup on Dusun DSGW-210

This document details how I installed a Mosquitto MQTT Broker and Zigbee2MQTT on my Dusun DSGW-210 IoT Gateway computer. You can see the review of the device here:

[![Dusun DSGW-210 Review](https://img.youtube.com/vi/5hc_PK4W0M4/0.jpg)](https://www.youtube.com/watch?v=5hc_PK4W0M4)

I am using this device to be a standalone, self-contained Zigbee2MQTT gateway to integrate Zigbee device to a TapHome home automation system over MQTT.
My exact model is a DSGW-210-F18-HA. HA means that it has Home Assistant preinstalled, which I am not going to use in my project.

## Access and Other Housekeeping

The default password for user `root` is `root` on this device. There is also an `admin` user installed, I will be using the `admin` user to install Mosquitto and Zigbee2MQTT.

First log in with `root/root` change the root password with:
```
passwd root
```
Also change the default password for user `admin` with:
```
passwd admin
```
Reboot the device with `reboot` and log in with `admin` with the new password.

Update Linux to make sure we are up to date:
```
sudo apt-get update
sudo apt-get upgrade
```

Change the hostname of the device, default is set to `HomeAssistant`:
```
sudo nano /etc/hostname
```
And now also edit this file:
```
sudo nano /etc/hosts
```
Normally in this file the first line reads `127.0.0.1       localhost` just type you new hostname after localhost (and a space), and save.
After this reboot again with `sudo reboot`. 

Follow this article to change the local timezone of the machine: [https://linuxize.com/post/how-to-set-or-change-timezone-in-linux/](https://linuxize.com/post/how-to-set-or-change-timezone-in-linux/). I don't think it is necessary, but it is better to keep in sync with your local time.

## Mosquitto MQTT Broker Install

I have documented this process already for my main server install: [https://github.com/nygma2004/km/wiki/Node-Red-Server#mqtt](https://github.com/nygma2004/km/wiki/Node-Red-Server#mqtt).

Perform the steps as they are, there should be the same as for my main server. Once everything is running, I test the connection with [MQTT Explorer](https://mqtt-explorer.com/).





