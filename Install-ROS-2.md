## Installing ROS 2 on Raspberry Pi or Linux PC

Follow these links for the installation:
1. https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html
2. https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html

To check whether ROS2 humble is installed properly, run:
```
        printenv ROS_DISTRO
```
you should see the word `humble` on the terminal window.

Install these additional ROS packages:
```
        sudo apt-get install ros-humble-tf2-tools ros-humble-tf-transformations
        sudo apt-get install ros-humble-robot-localization
        sudo apt-get install ros-humble-usb-cam
        sudo apt install python3-colcon-common-extensions
        sudo apt install ros-humble-rviz2
        sudo apt-get install ros-humble-image-pipeline
```
