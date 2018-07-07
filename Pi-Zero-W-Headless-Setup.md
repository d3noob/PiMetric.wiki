# Overview

This is a set of very generic setup instructions to get a Raspberry Pi Zero W configured for use. The aim is to be able to get the SD card image, write the image to the card with the appropriate information to allow boot and configuration. 

# Get the image

## Downloading and writing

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

# Finalize setup

Install the disk image onto a microSD card using Etcher or DiskImager or similar.

Create a new file on the microSD card called `ssh`. It doesn't matter if the file has no content or has a `.txt` suffix. This allows ssh to be enabled on first boot.

Once we have ssh access we’ll be able to configure our Raspberry Pi Zero Remotely.

Create a new file in the same drive with name of `wpa_supplicant.conf` and paste the following contents in there (Change SSID and Password according to your own network).

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
 
network={
    ssid="Wombat"
    psk="1212121212"
    key_mgmt=WPA-PSK
}
```

`wpa_supplicant.conf` file will be copied to `/etc/wpa_supplicant/` directory on boot and our Pi will be connected to WiFi network automatically.

Unmount the SD card and install it in the Pi

Power on and let the device go through the first boot routine which will expand the disk and reboot. Be patient. This may take around 90 seconds or so.

Once done you should be able to determine the IP address by running `ping raspberrpi.local`. From the IP you should be able to ssh into the device vis `ssh pi@<ip-address>`. I have had occasion to rebooted the Pi at this stage before. Unsure if related to problem or not.

# Traps for the unwary:

- I found the first time that I was editing the file in Geany using new-line characters from Windows. This needs to be changed so that the file uses Unix/Linux new line characters.
- For domain name resolution on an Ubuntu box have avahi-* installed `sudo apt install avahi-*`. On a Windows box install Bonjour (Apple software).