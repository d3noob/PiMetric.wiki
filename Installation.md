# Overview

The installation process is based on the presumption that is is carried out on a Raspberry Pi. This is obviously not the only platform that could be used, but at this stage in development, any variation from that will be going beyond what has been tested (Fair warning).

The instructions below should be sufficient to get you running, assuming that you have some basic Linux and computing skills. If you are looking for a deeper description of some of the principles involved, I would shamelessly recommend '[Just Enough Raspberry Pi](https://leanpub.com/jerpi)'.

# Pi setup

The starting point should be a Raspberry Pi with a fresh installation of Raspbian loaded. It should also either have a keyboard / monitor connected or have ssh enabled with access from a remote computer. 

Also take the time to configure the locale, time appropriately along with network access. Either set the address as static or take a moment to give the Pi a host-name while in [raspi-config](https://www.raspberrypi.org/documentation/configuration/raspi-config.md).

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

W> Be careful to include the last curly brace at the bottom of that block!