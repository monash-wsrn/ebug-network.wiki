### Programming the Romi 32U4 Board 
Romi 32U4 control board has an Atmel processor that can be programmed with Arduino IDE. So, to use the Arduino IDE, install the following packages:
`arduino`, `arduino-builder`, `arduino-core-avr`, and `arduino-ctags`.	Check [Chapter 5: Programming the Romi 32U4 Control Board of Romi User Guide](https://www.pololu.com/docs/0J69/5) to learn more. 

On your Linux PC, start running the Arduino IDE (note: on my Linux machine under the Tools --> Board: "Pololu A-Star 32U4" and the Port is /dev/ttyACM0)
 
**to be continued!**


To-do list - reminders
* In the repository we have these related files (since they are not ROS related, I will move them out of the _ws).
* `setup_raspi_pololu.md` contents will be moved here
* pololu-rpi-slave-arduino-library should be moved outside the _ws
* `blink.py`: I2C tests. I think we need to make sure that I2C communication between the R-Pi and Romi board works efficiently. 
