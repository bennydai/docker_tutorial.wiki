## GUIs without the need for OpenGL or any driver specific libraries
For most Python based GUIs, they do not rely on the need to use OpenGL to render the GUIs. This is achieved through a tunnel in ```x11```. 
To install it if you don't have it:
```bash
sudo apt-get update -y
sudo apt-get install -y x11-xserver-utils
```

To allow permission for Docker to use ```x11``` the following command is passed to allow for permission:
```bash
xhost +local:docker
```

Just note providing access like this is a potential security issue.

For the environmental parameters, pass these variables in the ```docker-compose``` file.
```yaml
environment:
    - QT_X11_NO_MITSHM=1
    - DISPLAY=$DISPLAY
volumes:
    - "/tmp/.X11-unix:/tmp/.X11-unix"
```

## GUIs that need OpenGL or Graphics (NVIDIA)
For programs such as RVIZ in ROS, which require OpenGL to be functional; you'll need to use ```nvidia-docker-2``` installed which can be found [here](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html). These would require these parameters to be placed in the ```dockerfile``` as shown:
```
ENV NVIDIA_VISIBLE_DEVICES \
    ${NVIDIA_VISIBLE_DEVICES:-all}
ENV NVIDIA_DRIVER_CAPABILITIES \
    ${NVIDIA_DRIVER_CAPABILITIES:+$NVIDIA_DRIVER_CAPABILITIES,}graphics
```

Since RVIZ also requires OpenGL and NVIDIA devices require a special library, you will also need to add this into the Dockerfile
```
RUN apt-get update && apt-get install -y libglvnd-dev
```

To allow device privileges (let Docker access the GPU), the following parameters need to be placed in the ```docker-compose.yaml``` file as such:
```yaml
environment:
    - NVIDIA_VISIBLE_DEVICES=all
runtime: nvidia
```

Note that the other GUI parameters mentioned above also need to be included in the ```docker-compose.yaml``` file. 

For more information about using NVIDIA with ROS, more information is detailed [here](http://wiki.ros.org/docker/Tutorials/Hardware%20Acceleration). An example is also indicated [here](https://github.com/bennydai/docker_tutorial/tree/master/ros_example). 
