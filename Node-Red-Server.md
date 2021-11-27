This document is about setting up my new Node-Red server, which this time is not a Raspberry Pi, but a refurbished micro PC: DELL Optiplex 7040 DM (i3-6100T, 8GB DDR4 RAM, 256GB SSD, no ODD). I decided to install Debian on this machines because I have limited Linux experience. Since Raspbian is based on Debian that will be the least steep learning curve for me switching between two "different" OS.

I will be installing the following on this machine:
- Debian 11
- Node-Red

# Debian install

Download the latest version of Debian from the this link: [https://www.debian.org/distrib/netinst](https://www.debian.org/distrib/netinst)
Download the amd64 version, flash the ISO file on a pendrive using for example with Etcher, and boot from the pendrive.

I choose the Simple install not graphical install. There are a lot of questions during the install. There are obvious ones like the root password and another initial user/password, but for anything else I just selected the default settings. There was a question about components to install in which I added SSH server and Web Server.
During the setup process you set up a non-root user which is like the pi user on raspberry pi. I am using this user to install Node-Red and other software and for this reason which user needs to be able to sudo. For me the 2nd process [in this article](https://www.how2shout.com/linux/2-ways-to-add-users-to-sudoers-group-in-debian-11/) worked.

I am not sure what I have done wrong, but SSH did not work after install. I followed [step 1-3 from this article](https://linoxide.com/how-to-enable-ssh-on-debian/).

# Node-Red Install

Installing Node-Red is very easy, we can just use the [bash script](https://nodered.org/docs/getting-started/raspberrypi) same as used to update Node-Red. I know normally we run the bash script without sudo, but I had to use sudo this time. I have to admit I don't know why. Also Debian does not include curl, so install curl first, it is explained in the linked article above.

Since we are at Node-Red 2.x, there is admin init to set up the initial settings.

```
node-red admin init
```

And to make sure Node-Red starts at system boot, I also executed this:

```
sudo systemctl enable nodered.service
```

static







