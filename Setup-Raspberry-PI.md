# Basics

`sudo raspi-config`

* Expand the filesystem
* Set a hostname

`sudo cp /usr/share/zoneinfo/Europe/Zurich /etc/localtime`

`sudo reboot`

## General software

`sudo apt-get install vim`

# WiFi

Scan for networks:

`sudo iwlist wlan0 scan`

Add your network:

`sudo vim /etc/wpa_supplicant/wpa_supplicant.conf`

Add your WiFi information:

    network={
        ssid="my-ssid"
        psk="my-key"
    }

And reboot your Pi.

`sudo reboot`

# Install OpenHAB