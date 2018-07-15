# Overview

The installation process is based on the presumption that is is carried out on a Raspberry Pi. This is obviously not the only platform that could be used, but at this stage in development, any variation from that will be going beyond what has been tested (Fair warning).

The instructions below should be sufficient to get you running, assuming that you have some basic Linux and computing skills. If you are looking for a deeper description of some of the principles involved, I would shamelessly recommend '[Just Enough Raspberry Pi](https://leanpub.com/jerpi)'.

# Pi setup

The starting point should be a Raspberry Pi with a fresh installation of Raspbian loaded. It should also either have a keyboard / monitor connected or have ssh enabled with access from a remote computer (remote access is definitely preferred). 

We should also take the time to configure the locale, time appropriately along with network access. Either set the address as static or take a moment to give the Pi a host-name while in [raspi-config](https://www.raspberrypi.org/documentation/configuration/raspi-config.md). We will work on the assumption that the pi will have the hostname `pimetric` and will therefore be available at `pimetric.local`.

This is a set of very generic setup instructions to get a Raspberry Pi configured for use. The aim is to be able to get the SD card image, write the image to the card with the appropriate information to allow boot and configuration. 

# Downloading and writing Raspbian

The best place to source the latest version of the Raspbian Operating System is to go to the [raspberrypi.org](http://www.raspberrypi.org/downloads/) page; http://www.raspberrypi.org/downloads/. Download the 'Lite' version (which doesn't use a desktop GUI). Always try to download image files from the authoritative source!

This guide is written assuming the 'Stretch' version of Raspbian is being sourced, but it is likely that others will follow a similar path.

Download and install [Etcher](https://etcher.io/) and start it up.

Select the Raspbian img file to install.

Place the card in the reader and you should see Etcher automatically select it for writing (Etcher is very good at presenting options for installing that are **only** SD cards).

Then click on 'Flash!' to burn the card.

Etcher will write the image to the SD card. The time taken can vary a little, but it should only take about 3-4 minutes with a class 10 SD card.

Once written, Etcher will validate the write process (this can be disabled if desired).

When the process is finished Etcher will automatically unmount the SD card.

We need to configure it for initial use, so unplug it and plug it back in again to mount it and we will make some adjustments before we put it into the Pi.

# Configure the card

Create a new file on the microSD card called `ssh`. It doesn't matter if the file has no content or has a `.txt` suffix. This allows ssh to be enabled on first boot.

Once we have ssh access we’ll be able to configure our Raspberry Pi Remotely.

To get the Pi to connect to the Wireless network create a new file on the SD card (in the same drive) with name of `wpa_supplicant.conf` and paste the following contents in there (Change ssid and password (psk) according to your own network).

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
 
network={
    ssid="Wombat"
    psk="1212121212"
    key_mgmt=WPA-PSK
}
```

T> I found the first time that I was editing the file in my text editor of choice in Windows (Geany) it was using new-line characters from Windows. This needs to be changed so that the file uses Unix/Linux new line characters.

`wpa_supplicant.conf` file will be copied to `/etc/wpa_supplicant/` directory on boot and our Pi will be connected to WiFi network automatically.

# Finalize basic setup

Unmount the SD card and install it in the Pi.

Power on and let the device go through the first boot routine which will expand the disk and reboot. Be patient. This may take around 90 seconds or so.

Once done you should be able to ssh into the Pi using `ssh pi@raspberrypi.local'. The default password for the 'pi' user is 'raspberry' (the recommendation is that you should change this).

If you need to determine the IP address of the Pi we can do this by running `ping raspberrypi.local -4` (the '-4' forces it to use ip4 rather than ip6 which could get confusing). From the IP you should be able to ssh into the device from a console prompt or shell terminal via `ssh pi@<ip-address>`.

Once you can ssh into the Pi run;

```
sudo raspi-config
```

This will allow you to set the host name (via the network settings menu). For the PiMetric project, the preferred host name is 'pimetric' (although it can be anything you would like).

T> For domain name resolution on an Ubuntu box have avahi-* installed `sudo apt install avahi-*`. On a Windows box install Bonjour (Apple software).

## Update everything

Make a start by updating and upgrading the OS:

```
sudo apt-get update
sudo apt-get upgrade
```

## Get the PiMetric Files

To do this we will install git;

```
sudo apt-get install git
```

Change into the `/srv` directory where we will be installing PiMetric

```
cd /srv
```

Then clone the PiMetric repository

```
sudo git clone https://github.com/d3noob/PiMetric.git
``` 

This will create a directory called `PiMetric` with all the required files in it. This will be our operating folder that we will want to edit and access. To make sure that we can do so correctly we will change the permissions / ownership of that folder:

```
sudo chown -R pi:www-data /srv/PiMetric/
```

Now we will allow the 'www-data' group permission to write to this directory.

```
sudo chmod -R 775 /srv/PiMetric/
```

Finally we can add the 'pi' user to the 'www-data' group.

```
sudo usermod -a -G www-data pi
```

Make sure that the permissions are correct so that the database can be accessed

```
chmod 666 /srv/PiMetric/monitoring/monitoring
```

# Install the Web Server

The web server that we will use is called [NGINX](https://www.nginx.com/) (pronounced "Engine X"). It is lightweight, yet extremely powerful and it is widely used in large scale applications. At the same time we will install php.

We can start the install process using the following;

```
sudo apt-get install nginx php-fpm
```

## Configure NGINX

There are a few changes that we want to make to the way NXINX works and we do that by editing the configuration file  `/etc/nginx/sites-available/default`.

```
sudo nano /etc/nginx/sites-available/default
```

We want to include the option to redirect to an `index.php` file.:


Replace the line:

```
index index.html index.htm index.nginx-debian.html;
```

with

```
index index.html index.htm index.php;
```

To set our desired root location for the web server replace the line:

```
root /var/www/html;

```

with

```
root /srv/PiMetric/html;
```

Now we want to edit the portion of the file that will handle all requests for resources that end in `.php`.  

Replace the section of the file that looks like this;

```
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}
```

With this;

```
        location ~ \.php$ {
                include snippets/fastcgi-php.conf;

                # With php-fpm (or other unix sockets):
                fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        }
```

**Be careful to include the last curly brace at the bottom of that block!**


Now let's create a suitable index.php test file with the following command:

```
echo "<?php phpinfo(); ?>" > /srv/PiMetric/html/index.php
```

Restart the NGINX service so that the changes we have made can take effect:

```
sudo /etc/init.d/nginx restart
```

Go to to the address of our Pi in a browser (in the example we are using it's http://pimetric.local, assuming that the host name was set during configuration of the Pi, but we could use the IP address of the Pi if necessary) and type it in to the URL bar to test. A default web page should be displayed;

## Install the database and python script modules

Install sqlite, pip3, snmp and a bunch of modules for writing the scripts that will let us access information (Be aware of a fairly long delay when running the 'pip' commands below. Be patient).

```
sudo apt-get install sqlite3 python3-pip php7.0-sqlite3 snmp snmpd libsnmp-dev speedtest-cli
pip3 install requests mysqlclient lxml cssselect python3-netsnmp
```

## Set up the scheduled metrics checking

To set up our schedule we need to edit the `crontab` file.

```
crontab -e
```

Add in an entry at the end of the file that looks like the following;

```
* * * * * cd /srv/PiMetric/monitoring && python3 monitoring.py
```

This instructs the computer to run `monitoring.py` every minute.

Save the file and we will have metric values written to our database every minute.

## Manage the size of the database

While it's a great idea to save our local data into a database, we stand the risk of gradually letting that database fill up until it exceeds the capacity of our storage.

We'll run a script called `db-manage.py` (which is already in `/srv/monitoring`) on a repeating schedule (via crontab again) and remove older records. 

```
crontab -e
```

We want to add in an entry at the end of the file that looks like the following;

```
5 0 * * * cd /srv/PiMetric/monitoring/ && python3 db-manage.py
```

This instructs the computer that at 5 minutes past the hour at midnight to change into the `/srv/monitoring` directory and run the `db-manage.py` program.

Save the file and every night our program will run on its designated schedule and will make sure to delete any records older than 14 days.

# We're done

We should now have a functional installation of PiMetric. We should be able to browse to '[http://pimetric.local/read.php](http://pimetric.local/read.php)' to see the list of metrics currently installed and operating. Likewise we should be able to go to '[http://pimetric.local/main.php](http://pimetric.local/main.php)' to look at the operational view.

From here you will want to think about adding your own metrics!