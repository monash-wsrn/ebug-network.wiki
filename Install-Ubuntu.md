## Installing Ubuntu/Linux Operating System on a Raspberry Pi (R-Pi) 

1. Prepare the SD card (you will need an SD card reader)
2. Download and install [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on your PC
  1 Download Ubuntu 22.04 server image (the download page is [here](https://ubuntu.com/download/raspberry-pi)
  2 Imager "advanced options" help to setup wifi connection. if you set the hostname, username and password, and your WiFi router supports DHCP you can login through "slogin XXX.local" command (XXX being the hostname).
  3 Connect the SD card reader to your PC, insert the SD card and write Ubuntu 22.04 Server onto the SD card by using the imager
3 Remove the SD card from the SD card reader and insert into your R-Pi, time for booting the R-Pi.
4 To connect to the freshly booted R-Pi, follow the tutorial in this link: https://linuxconfig.org/ubuntu-20-04-connect-to-wifi-from-command-line (connecting to the R-Pi could be a little bit problematic. We will improve this issue (see below).  It is recommended to connect to a mobile hotspot so that the IP address of R-Pi  can be obtained without connecting to a mouse, keyboard and screen.)

=== WiFi Issues ===

Side notes: eduroam does not like ROS2 multicast, using home network/access point/ personal hotspot on mobile phone is a better idea. In some android devices, personal hotspot is configured to connect to mobile data '''only''' and to share wifi connection, there is a WiFi bridge function instead (at least this is the case on Isaac's old Huawei phone)

Kelvin has suggested a possible new solution: wicd curses. We will check this soon.

== Configuring R-Pi ==

* Make sure the R-Pi and control computer are set to the same timezone and time (also make sure that they are synced), '''a lot of pain''' will be endured if this is not done properly. Check the timezones with the command `timedatectl` to convince yourself that they are the same. 
* Update the firmware of the raspi: 
```
        sudo rpi-eeprom-update
```
* Run:
```
        sudo apt update
        sudo apt upgrade
```
* Install the following packages !!!!add here!!!
You are now ready for ROS installation.










