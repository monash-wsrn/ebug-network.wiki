#### On R-Pi
```
        cd ros2_localization 
        . install/setup.bash
        ros2 launch src/localization/launch/raspi_nodes.launch.py
```
#### On Linux PC
Open two terminal windows, on terminal 1:
```
        cd ros2_localization 
        . install/setup.bash
        ros2 launch src/localization/launch/remote_nodes.launch.py
```
On terminal 2:

```
        ros2 run rviz2 rviz2
```