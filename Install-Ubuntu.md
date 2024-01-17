## Installing Ubuntu/Linux Operating System on your Raspberry Pi (R-Pi) 

1. Prepare the SD card (you will need an SD card reader)
   1. Download and install [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on your PC
   2. Download Ubuntu 22.04 server image (the download page is [here](https://ubuntu.com/download/raspberry-pi)
   3. Imager "advanced options" help to setup wifi connection. if you set the hostname, username and password, and your WiFi router supports DHCP you can login to the R-Pi (from your PC) through `slogin XXX.local` command (`XXX` being the hostname).
   4. Connect the SD card reader to your PC, insert the SD card and write Ubuntu 22.04 Server onto the SD card by using the imager.

2. Remove the SD card from the SD card reader and insert into your R-Pi, time for booting the R-Pi.

## Configuring the R-Pi
1. Login to the freshly booted R-Pi. Since we have installed the "server" version of Ubuntu, we will remotely login. Follow the tutorial in this link: https://linuxconfig.org/ubuntu-20-04-connect-to-wifi-from-command-line (connecting to the R-Pi could be a little bit problematic. We will work on this issue[^1][^2].  It is recommended to connect to a mobile hotspot so that the IP address of R-Pi  can be obtained without connecting to a mouse, keyboard and screen.)
2. Most probably, there will be lots of updates that have been accumulated since the OS image was created. So, do the following:
```
        sudo apt update
        sudo apt upgrade
```

2. Make sure the R-Pi and control computer are set to the same timezone and time (also make sure that they are synced), '''a lot of pain''' will be endured if this is not done properly. Check the timezones with the command `timedatectl` to convince yourself that they are the same. An example for changing the timezone to `Australia/Melbourne` is
```
        sudo timedatectl set-timezone Australia/Melbourne
``` 
Also, it is a good idea to synchronize the system clock with an ANTP server to keep it accurate:
```
        sudo timedatectl set-ntp true
```
* Update the firmware of the raspi: 
```
        sudo rpi-eeprom-update
```
* Install the following packages:
```
        sudo apt install git
        sudo apt install docker.io
```


[^1]: Eduroam does not like ROS2 multicast, using home network/access point/ personal hotspot on mobile phone is a better idea. In some android devices, personal hotspot is configured to connect to mobile data `only` and to share WiFi connection, there is a WiFi bridge function instead (at least this is the case on Isaac's old Huawei phone).

[^2]: Kelvin has suggested a possible permanent solution: wicd curses. We will check this soon.





1. First item

1. Second item

1. Third item,. 

Some additional text or elements here.

1. Fourth item

1. Fifth item

1. First item
2. Second item
3. Third item

Some additional text or elements here.

1. Fourth item
1. Fifth item



