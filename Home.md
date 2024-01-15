## Hardware and Software Preparation 
You will need a Linux (Ubuntu 22.04) PC (or laptop) as well as your Romi parts and a Raspberry Pi 4 board (let's call it R-Pi for saving some keystrokes). 
#### On the Romi-Raspberry Pi Mobile Robot
* [ Assemble the robot chassis](https://www.pololu.com/docs/0J68/4) and attach the R-Pi.
* [[Install Ubuntu]] operating system (current version: Ubuntu 22.04)

Keep the R-Pi running, time to generate the docker image (ROS 2 packages will be in the docker image). Follow these [[docker image generation]] guidelines.

#### On the Linux PC 
We assume that it is already running Ubuntu 22.04. 
* Install these packages: `git`
* Install these Python 3 packages: `numpy`, `matplotlib`, `setuptools`, `opencv-python` 
* [[Install ROS 2]] robot operating system (current version: ROS 2 Humble Hawksbill)

## Camera Calibration
We use the Linux PC for [[camera calibration]] (not the R-Pi)

## AprilTag Localization 
* Follow this guide for [[aprilTag localization]] (Find the pre-generated aprilTags [here](https://github.com/AprilRobotics/apriltag-imgs))

## System Operation
#### On R-Pi
```
        cd ros2_localization 
        . install/setup.bash
        ros2 launch src\localization\launch\raspi_nodes.launch.py
```
#### On Linux PC
Open two terminal windows, on terminal 1:
```
        cd ros2_localization 
        . install/setup.bash
        ros2 launch src\localization\launch\remote_nodes.launch.py
```
On terminal 2:

```
        ros2 run rviz2 rviz2
```
### Notes 
* [[Some useful ROS commands]]
* A list of [[ROS resources]]
* Follow these [[recovery procedures]] first if you ever find your R-Pi or Linux PC behave weirdly (like complete disappearance of `wlan0`) before choosing to re-installing the OS completely from scratch (perhaps we should keep a backup copy of the SD card of a working version of the OS). 

### Useful Links 
(We use Github flavoured Markdown for our Wiki pages)
* [GFM Markdown cheat sheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

