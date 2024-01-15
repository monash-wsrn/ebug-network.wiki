## Installing ROS 2 on Raspberry Pi or Linux PC

Follow these links for the installation:
1. https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html [^1]
2. https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html

To check whether ROS2 humble is installed properly, run:
```
        printenv ROS_DISTRO
```
you should see the word `humble` on the terminal window. 

[^1]: On R-Pi, you only need to install `ros-base` with developer tools only, ROS GUI related software will not be used on the R-Pi.