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