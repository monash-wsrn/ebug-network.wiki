### Programming the Romi 32U4 Board 
You will need a Linux (Ubuntu 22.04) PC (or laptop) as well as your Romi parts and a Raspberry Pi 4 board (let's call it R-Pi for saving some keystrokes). 
##### On the Romi-Raspberry Pi Mobile Robot
* [Assemble the robot chassis](https://www.pololu.com/docs/0J68/4) and attach the R-Pi.
* Install the [[Romi control board software]].
* [[Install Ubuntu]] operating system (current version: Ubuntu 22.04).




To-do list - reminders
* In the repository we have these related files (since they are not ROS related, I will move them out of the _ws).
* `setup_raspi_pololu.md` contents will be moved here
* pololu-rpi-slave-arduino-library should be moved outside the _ws
* `blink.py`: I2C tests. I think we need to make sure that I2C communication between the R-Pi and Romi board works efficiently. 
