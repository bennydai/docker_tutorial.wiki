## Singularity
You can easily port over your image from DockerHub for use in the cluster through the use of singularity. 

This can be created through the definition of a Singularity File to build from a Docker Image.

Just note that you should not be uploading your code into DockerHub since it will be available for all to see; but rather have your per-requisite libraries in the image. An example of such is indicated [here](singularity_example/docker_example.def) 

