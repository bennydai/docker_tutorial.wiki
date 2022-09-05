## Building your own image
Much like writing up a bash script to run your installation of software libraries, a Dockerfile contains the instructions to build an image, typically from another image which contains a specific OS or amount of libraries. Once you have created a Dockerfile, you will need to be in the same directory to run the following command:

```bash
docker build -t <imagename> .
```

A simple example is indicated [here.](https://github.com/bennydai/docker_tutorial/tree/master/basic_example).

## Terminology Definitions
- An ```image``` contains the software, libraries and packages that you have specified.
- A ```dockerfile``` is a file that contains the instructions to create/build an image.
- A ```container``` is an instance of an ```image```.
- A ```docker-compose.yaml``` file contains the instructions on how to run an instance of a ```container```.

You can have multiple ```containers``` running at once, which were formed from the same ```image```; where you could specify in your ```docker-compose.yaml``` file to have different runtime configurations.
