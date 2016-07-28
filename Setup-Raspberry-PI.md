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

Install Java:

`sudo apt-get update && sudo apt-get install oracle-java8-jdk`

Instructions inspired by: http://www.makeuseof.com/tag/getting-started-openhab-home-automation-raspberry-pi/

`wget -qO - 'https://bintray.com/user/downloadSubjectPublicKey?username=openhab' | sudo apt-key add - ; echo "deb http://dl.bintray.com/openhab/apt-repo stable main" | sudo tee /etc/apt/sources.list.d/openhab.list ; sudo apt-get update`

Install OpenHAB:

`sudo apt-get install openhab-addon-binding-astro openhab-addon-binding-gpio openhab-addon-binding-http openhab-addon-binding-ntp openhab-addon-binding-weather openhab-addon-persistence-db4o openhab-addon-persistence-logging openhab-addon-persistence-rrd4j openhab-addon-binding-exec openhab-addon-action-astro`

Configure OpenHAB:

    sudo chown -hR openhab:openhab /etc/openhab
    sudo chown -hR openhab:openhab /usr/share/openhab
    sudo update-rc.d openhab defaults
    sudo systemctl enable openhab.service
    sudo adduser openhab gpio

`sudo vim /etc/default/openhab`

Update the following line:

`JAVA_ARGS=-Djna.boot.library.path=/usr/lib/jni`

