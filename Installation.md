# Overview

The installation process is based on the presumption that is is carried out on a Raspberry Pi. This is obviously not the only platform that could be used, but at this stage in development, any variation from that will be going beyond what has been tested (Fair warning).

The instructions below should be sufficient to get you running, assuming that you have some basic Linux and computing skills. If you are looking for a deeper description of some of the principles involved, I would shamelessly recommend '[Just Enough Raspberry Pi](https://leanpub.com/jerpi)'.

# Pi setup

The starting point should be a Raspberry Pi with a fresh installation of Raspbian loaded. It should also either have a keyboard / monitor connected or have ssh enabled with access from a remote computer. 

Also take the time to configure the locale, time appropriately along with network access. Either set the address as static or take a moment to give the Pi a host-name while in [raspi-config](https://www.raspberrypi.org/documentation/configuration/raspi-config.md). We will work on the assumption that the pi has the hostname `pimetric` and is therefore available at `pimetric.local`.

For instructions on different possible setups see the following;

* [Pi Zero W Headless](Pi-Zero-W-Headless-Setup)

## Update everything

Make a start by updating and upgrading the OS:

```
sudo apt-get update
sudo apt-get upgrade
```
# Install the Web Server

The web server that we will use is called [NGINX](https://www.nginx.com/) (pronounced "Engine X"). It is lightweight, yet extremely powerful and it is widely used in large scale applications. At the same time we will install php.

We can start the install process using the following;

```
sudo apt-get install nginx php-fpm
```

## Configure NGINX

Edit the default file that will get displayed as a web page if none is specified. What we want to do is to include the option to redirect to an `index.php` file.:

```
sudo nano /etc/nginx/sites-available/default
```

Replace the line:

```
index index.html index.htm index.nginx-debian.html;
```

with

```
index index.html index.htm index.php;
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

NGINX has its default web page location at `/var/www/html` on Raspbian. Change the permissions / ownership of that folder by running following two commands:

```
sudo chown -R www-data:pi /var/www/html/ 
sudo chmod -R 770 /var/www/html/
```

This is necessary to let the 'pi' user edit the files in that location easily.

Now let's create a suitable index.php test file with the following command:

```
echo "<?php phpinfo(); ?>" > /var/www/html/index.php
```

Restart the NGINX service so that the changes we have made can take effect:

```
sudo /etc/init.d/nginx restart
```

Go to to the address of our Pi in a browser (in the example we are using it's http://pimetric.local, assuming that the host name was set during configuration of the Pi, but we could use the IP address of the Pi if necessary) and type it in to the URL bar to test. A default web page should be displayed;

## Get the PiMetric Files

To do this we will install git;

```
sudo apt-get install git
```

Then clone the PiMetric repository

```
git clone https://github.com/d3noob/PiMetric.git
``` 

This will have created a directory called `PiMetric` in your current working directory.

Copy all the files from the downloaded `html` directory into the `/var/www/html` directory on the Pi

```
cp -r PiMetric/html/* /var/www/html/
```

## Install the database and python script modules

Crate and configure a new directory called monitoring in the `/srv` directory

```
sudo mkdir /srv/monitoring
sudo chown -R www-data:pi /srv/monitoring/
sudo chmod -R 770 /srv/monitoring/
```

Copy all the monitoring files into `/srv/monitoring/`

```
cp -r PiMetric/monitoring/* /srv/monitoring/

```

Make sure that the permissions are correct so that the database can be accessed

```
chmod 666 /srv/monitoring/monitoring
```

Install sqlite, pip3, snmp and a bunch of modules for writing the scripts that will let us access information (Be aware of a fairly long delay when running the 'pip' commands below. Be patient).

```
sudo apt-get install sqlite3 python3-pip php7.0-sqlite3 snmp snmpd libsnmp-dev
pip3 install requests
pip3 install mysqlclient
pip3 install lxml
pip3 install cssselect
pip3 install python3-netsnmp
pip3 install speedtest-cli
```

## Set up the scheduled metrics checking

To set up our schedule we need to edit the `crontab` file.

```
crontab -e
```

Add in an entry at the end of the file that looks like the following;

```
* * * * * cd /srv/monitoring && python3 monitoring.py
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
5 0 * * * cd /srv/monitoring/ && python3 db-manage.py
```

This instructs the computer that at 5 minutes past the hour at midnight we change into the `/srv/monitoring` directory and we run the `db-manage.py` program.

Save the file and every night our program will run on its designated schedule and will make sure to delete any records older than 14 days.

# We're done

We should now have a functional installation of PiMetric. We should be able to browse to '[http://pimetric.local/read.php](http://pimetric.local/read.php)' to see the list of metrics currently installed and operating. Likewise we should be able to go to '[http://pimetric.local/main.php](http://pimetric.local/main.php)' to look at the operational view.

From here you will want to think about adding your own metrics!