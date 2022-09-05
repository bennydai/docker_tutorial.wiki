## ROS
ROS provides and maintains Docker Images in these DockerHub Repositories such as [osrf/ros](https://hub.docker.com/r/osrf/ros/) which contains typically full desktop versions; and officially [here](https://hub.docker.com/_/ros/) which contains images multiple platforms such as ```x86_64``` and ```arm64```.

To specify which image variant you want to pull for a specific platform, you can run this command:

```bash
docker pull ros:<tag name> --platform <platform name>
```

For example, for a ROS Melodic Core for an ARM Platform:

```bash
docker pull ros:melodic-ros-core --platform arm64v8
```

## NVIDIA/CUDA-Related
For those who want CUDA or NVIDIA GPU capabilities on their images, you will need to have a patched version of Docker that is provided by NVIDIA [here](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html). I personally have not dabbled much in the deep learning space more recently - so I am not particular familiar with any recent updates in usage.

However for those who just dabble in TensorFlow, they provide docker images [here](https://hub.docker.com/r/tensorflow/tensorflow/) which have tags for images with and without GPU. This handles the complication of installing CUDA on your device since it comes shipped.

From memory, one of the biggest hassles was cross-compiling/installing and flashing NVIDIA Jetson Images which required software libraries to be pre-installed on a host machine such as CUDA and OpenCV. They seem now to provide Docker Images that help with this process and all related Docker Images for NVIDIA are hosted [here](https://catalog.ngc.nvidia.com/containers).

From what I have done with the Jetson, I initially created a Docker Image which contained all the installation requirements of the host; and when I was done flashing the Jetson - I could simply remove the image containing the installation software by:

```bash
docker rmi <image name>
```

I would highly recommend users to adopt this for setting up your Jetson Devices.