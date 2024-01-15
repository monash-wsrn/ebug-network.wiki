Here is a simple footnote [^1].

A footnote can also have multiple lines [^2].  

You can also use words, to fit your writing style more closely[^note].

[^1]: My reference.
[^2]: Every new line should be prefixed with 2 spaces.  
  This allows you to have a footnote with multiple lines.
[^note]:
    Named footnotes will still render with numbers instead of the text but allow easier identification and linking.  
    This footnote also has been made with a different syntax using 4 spaces for new lines.


1. First ordered list item
2. Another item
   * Unordered sub-list. 
1. Actual numbers don't matter, just that it's a number
   1. Ordered sub-list
4. And another item.

⋅⋅⋅You can have properly indented paragraphs within list items. Notice the blank line above, and the leading spaces (at least one, but we'll use three here to also align the raw Markdown).

⋅⋅⋅To have a line break without a paragraph, you will need to use two trailing spaces.⋅⋅
⋅⋅⋅Note that this line is separate, but within the same paragraph.⋅⋅
⋅⋅⋅(This is contrary to the typical GFM line break behaviour, where trailing spaces are not required.)

* Unordered list can use asterisks
- Or minuses
+ Or pluses


## Installing Ubuntu/Linux Operating System on a Raspberry Pi (R-Pi) 

1. Prepare the SD card (you will need an SD card reader)
  1. Download and install [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on your PC
  2. Download Ubuntu 22.04 server image (the download page is [here](https://ubuntu.com/download/raspberry-pi)
  3. Imager "advanced options" help to setup wifi connection. if you set the hostname, username and password, and your WiFi router supports DHCP you can login to the R-Pi (from your PC) through `slogin XXX.local` command (`XXX` being the hostname).
  4. Connect the SD card reader to your PC, insert the SD card and write Ubuntu 22.04 Server onto the SD card by using the imager.
2. Remove the SD card from the SD card reader and insert into your R-Pi, time for booting the R-Pi.
3. To connect to the freshly booted R-Pi, follow the tutorial in this link: https://linuxconfig.org/ubuntu-20-04-connect-to-wifi-from-command-line (connecting to the R-Pi could be a little bit problematic. We will work on this issue[^1][^2].  It is recommended to connect to a mobile hotspot so that the IP address of R-Pi  can be obtained without connecting to a mouse, keyboard and screen.)

[^1]: Eduroam does not like ROS2 multicast, using home network/access point/ personal hotspot on mobile phone is a better idea. In some android devices, personal hotspot is configured to connect to mobile data `only` and to share WiFi connection, there is a WiFi bridge function instead (at least this is the case on Isaac's old Huawei phone).

[^2]: Kelvin has suggested a possible permanent solution: wicd curses. We will check this soon.

## Configuring R-Pi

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










