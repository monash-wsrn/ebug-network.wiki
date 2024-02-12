### Programming the Romi 32U4 Board 
Romi 32U4 control board has an Atmel processor that can be programmed with Arduino IDE. So, install the following arduino packages:
`arduino`, `arduino-builder`, `arduino-core-avr`, and `arduino-ctags`.		
 


To-do list - reminders
* In the repository we have these related files (since they are not ROS related, I will move them out of the _ws).
* `setup_raspi_pololu.md` contents will be moved here
* pololu-rpi-slave-arduino-library should be moved outside the _ws
* `blink.py`: I2C tests. I think we need to make sure that I2C communication between the R-Pi and Romi board works efficiently. 
