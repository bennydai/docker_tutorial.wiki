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
