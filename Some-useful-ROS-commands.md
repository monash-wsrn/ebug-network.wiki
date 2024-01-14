### First Thing ###
* Before doing anything with ROS: `source /opt/ros/humble/setup.bash`

### Commands ####

* Build packages: `colcon build --packages-select {package_name}`
* Add built packages to path and library paths: `. install/setup.bash`
* Check for services available: `ros2 service list`
* Calling services: `ros2 service call {sevice_name} {service}`
* Check service type: `ros2 service type {service_name}`
* Check rate of topic received: `ros2 topic hz {topic_name}`

### Random fixes ###

* `pip install setuptools==58.2.0  # for the setuptools issue`

### Specific cases of ros2 usb_cam driver ###

* ros2 service call:  `/camera0/set_capture std_srvs/srv/SetBool`
* ros2 service call:  `/camera0/set_capture std_srvs/srv/SetBool data:\ true`