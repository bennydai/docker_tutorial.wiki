## Building your own image
Much like writing up a bash script to run your installation of software libraries, a Dockerfile contains the instructions to build an image, typically from another image which contains a specific OS or amount of libraries. Once you have created a Dockerfile, you will need to be in the same directory to run the following command:

```bash
docker build -t <imagename> .
```

A simple example is indicated [here.](https://github.com/bennydai/docker_tutorial/tree/master/basic_example).