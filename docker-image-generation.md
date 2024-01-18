## Docker Image Generation on the R-Pi

1. Clone Repository: 
    ```
        git clone https://github.com/monash-wsrn/ebug_network.git
    ```
2. Go to the build directory:
    ```
        cd ebug_network/ebugnet_ws/src/ebug/
    ```
2. Build the docker image (takes some time to build the docker image, so please be patient):
    ```
        sudo docker build . -t light_robot:1.0
    ```
3. Run the docker image in a container:
    ```
        sudo docker run -it light_robot:1.0
    ```

To exit the docker container you can type `exit`.
