## Hardware and Software Preparation 
You will need a Linux (Ubuntu 22.04) PC (or laptop) as well as your Romi parts and a Raspberry Pi 4 board (let's call it R-Pi for saving some keystrokes). 
### On the Romi-Raspberry Pi Mobile Robot
* [ Assemble the robot chassis](https://www.pololu.com/docs/0J68/4) and attach the R-Pi.
* [[Install Ubuntu]] operating system (current version: Ubuntu 22.04)
* Install these Python 3 packages: numpy, setuptools, opencv-python
* Install these packages:
```
        sudo apt install git
``` 
* [[Install ROS 2]] robot operating system (current version: ROS 2 Humble Hawksbill)
* Install these ROS 2 packages:
```
         sudo apt-get install ros-humble-tf2-tools ros-humble-tf-transformations
         sudo apt-get install ros-humble-robot-localization
         sudo apt install ros-humble-rviz2
         sudo apt-get install ros-humble-usb-cam
         sudo apt install python3-colcon-common-extensions
         sudo apt-get install ros-humble-image-pipeline
``` 
* Do the [[camera calibration]]
* Follow this guide for [[aprilTag localization]]
### On the Linux PC 
We assume that it is already running Ubuntu 22.04. 
* Install these packages:
```
        sudo apt install git
``` 
* Install these Python 3 packages: numpy, matplotlib, setuptools, opencv-python 
* [[Install ROS 2]] robot operating system (current version: ROS 2 Humble Hawksbill)
* Install these ROS 2 packages:
```
         sudo apt-get install ros-humble-tf2-tools ros-humble-tf-transformations
         sudo apt-get install ros-humble-robot-localization
         sudo apt install ros-humble-rviz2
         sudo apt-get install ros-humble-usb-cam
         sudo apt install python3-colcon-common-extensions
         sudo apt-get install ros-humble-image-pipeline
``` 
(to be continued)

### Notes 
* [[Some useful ROS commands]]
* A list of [[ROS resources]]
* Follow these [[recovery procedures]] first if you ever find your R-Pi or Linux PC behave weirdly (like complete disappearance of `wlan0`) before choosing to re-installing the OS completely from scratch (perhaps we should keep a backup copy of the SD card of a working version of the OS). 

### Useful Links 
(We use Github flavoured Markdown for our Wiki pages)
* [GFM Markdown cheat sheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)



