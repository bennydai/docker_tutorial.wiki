## Singularity
You can easily port over your image from DockerHub for use in the cluster through the use of singularity. 

This can be created through the use of a Singularity Definition File to build from a Docker Image.

Just note that you should not be uploading your code into DockerHub since it will be available for all to see; but rather have your per-requisite libraries in the image. An example of such is indicated [here](https://github.com/bennydai/docker_tutorial/blob/master/singularity_example/docker_example.def).

Just note that your ROS workspace is not built within this image - and any necessary ROS packages will need to be installed manually.

