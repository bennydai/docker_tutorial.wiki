## DockerHub
Much like GitHub, DockerHub is a repository that holds many Docker Images in the "cloud". As a community user you are allowed as many public images, but have a limit on private ones. This will allow you to have a saved version of your software libraries in the cloud for a seamless transition between devices (i.e. getting your code running on the cluster).

Once you have created a DockerHub account you will be able to push your image to DockerHub for easy cloning on different devices. First you will need to create a tag on your image prior to pushing.
```bash
docker login --username <username>
docker tag <my-image> <username/my-repo>
docker push <username/my-repo>
```

## Docker Tar Files
Another option besides pushing to DockerHub is saving it as a tar file and loading it:
```bash
docker save -o <filename.tar> <image name>
```
You can then load it like such:
```bash
docker load --input <filename.tar>
```

For more documentation for [docker save](https://docs.docker.com/engine/reference/commandline/save/) and for [docker load](https://docs.docker.com/engine/reference/commandline/load/).