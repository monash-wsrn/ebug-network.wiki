#### On R-Pi
Run the docker image in a container:
```
        sudo docker run -it light_robot:1.0
```
When you see the command prompt, type:
```
        cd ros2_localization 
        . install/setup.bash
        ros2 launch src/localization/launch/raspi_nodes.launch.py
```
(To exit the docker container you can type `exit`.)
#### On Linux PC
Open two terminal windows.

On terminal 1:
```
        cd ros2_localization 
        . install/setup.bash
        ros2 launch src/localization/launch/remote_nodes.launch.py
```
On terminal 2:

```
        ros2 run rviz2 rviz2
```