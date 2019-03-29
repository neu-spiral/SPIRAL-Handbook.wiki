Docker guide
============

![alt text](https://docs.docker.com/get-started/images/laurel-docker-containers.png)


* [Part 1: Installing Docker](#part-1-installing-docker)
* [Part 2: Images and Containers](#part-2-images-and-containers)
* [Example](#example)
* [Cheat Sheet](#cheat-sheet)


# Part 1: Installing Docker
### Setup the repository
1. Update the `apt` package index:
```
$ sudo apt-get update
```
2. Install packages to allow apt to use a repository over HTTPS:
```
$ sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
```
3. Add Docker’s official GPG key:
```
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
Verify that you now have the key with the fingerprint `9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88`, by searching for the last 8 characters of the fingerprint.
```
$ sudo apt-key fingerprint 0EBFCD88
pub   4096R/0EBFCD88 2017-02-22
      Key fingerprint = 9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88
uid                  Docker Release (CE deb) <docker@docker.com>
sub   4096R/F273FCD8 2017-02-22
```
4. Docker has three types of repositories:
* **Stable** gives you latest releases for general availability.
* **Test** gives pre-releases that are ready for testing before general availability.
* **Nightly**  gives you latest builds of work in progress for the next major release. 

Use the following command to set up the **stable** repository:
```
$ sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
```

### Install Docker Community Edition (CE)
1. Update the `apt` package index.
```
$ sudo apt-get update
```
2. Install the latest version of Docker CE and containerd, or go to the next step to install a specific version:
```
$ sudo apt-get install docker-ce docker-ce-cli containerd.io
```
3. Verify that Docker CE is installed correctly by running the hello-world image.
```
$ sudo docker run hello-world
```
### User Permissions 
1. Create the `docker` group.
```
$ sudo groupadd docker
```
2. Add your user to the `docker` group.
```
$ sudo usermod -aG docker $USER
```
3. Log out and log back in so that your group membership is re-evaluated.

### Test Docker Installation
```
$ docker run hello-world
```

# Part 2: Images and Containers

Docker is a platform for developers and sysadmins to **develop**, **deploy**, and **run** applications with containers.
A container is launched by running an image. An image is an executable package that includes everything needed to run an application--the code, a runtime, libraries, environment variables, and configuration files.

## Prepare the environment
1. Create an empty directory on your machine for Docker. All files and data you want to include in your docker image, must be in this directory. 
```
mkdir docker
```

2. Create a file called `Dockerfile` and paste the following:

```
# Use an official Python runtime as a parent image
FROM python:2.7-slim

# Copy the current directory contents into the container at /app
COPY . /app

# Install any needed packages specified in requirements.txt
RUN pip install --trusted-host pypi.python.org -r requirements.txt
```

(The `Docker` file can be thought of a `Makefile`)

There are a list of commands for `Dockerfile`:
* ADD: add files from path, URL or tar file. 
* COPY: add files from path on host. 
* ENV: set environment variable.
* ENTRYPOINT: script to execute on image run. 
* FROM: import another docker image. all `Dockerfile`s must start with this.
* VOLUME: specify a volume to use.
* WORKDIR: specify the home work directory of image.

An example `Dockerfile` that executes the bash script `run.sh` on run:
```
FROM python:2.7-slim
WORKDIR /RFMLS
COPY . /RFMLS
RUN pip install --trusted-host pypi.python.org -r requirements.txt
ENTRYPOINT ["sh", "run.sh"]
```

### Working with images and containers 

When building the image, the current directory must contain `Dockerfile`.
```
docker build -t image_name .         # create an image named image_name from this directory
docker image ls                      # list all images
docker image rm image_name           # remove image image_name
docker run image_name                # run the image image_name. this also creates a container

docker stop $(docker ps -a -q)       # stop all docker containers
docker rm $(docker ps -a -q)         # remove all docker containers
docker rmi $(docker images -q)       # remove all docker images
```

# Example 

Below is an example output and usage from [RMLFS](https://github.com/neu-spiral/RFMLS/tree/master/docker): 
```
~/RFMLS/docker$ docker build -t rfmls .
Sending build context to Docker daemon  20.81MB
Step 1/5 : FROM python:2.7-slim
 ---> 8559620b5b0d
Step 2/5 : WORKDIR /RFMLS
 ---> Running in 94d9f9cf60dc
Removing intermediate container 94d9f9cf60dc
 ---> 5e0870d8fc66
Step 3/5 : COPY . /RFMLS
 ---> a8dbd6e163b8
Step 4/5 : RUN pip install --trusted-host pypi.python.org -r requirements.txt
 ---> Running in 42b550ae9a38
...
Successfully built 03edcd0002ad
Successfully tagged rfmls:latest
~/RFMLS/docker$ docker run rfmls -h
run.sh [-h] [option] -- script to pre-proess data and a wrapper for test_framework.py,
                                  the main program for training and testing models.

Usage :
    -h, --help        show this help text

    -t, --task        set the task ID
                      {1A | 1B | 1C | 2A | 2B | 2C | 3A | 3B |
                       3C | 3D | 4A | 4B | 4C | 4D | 4E | 5B }.
                      default: 1A

    -d, --data        set the data type {wifi | adsb}. default: wifi

    -e, --equalize    equalize the data, only for wifi {true | false}
                      default: false

    -m, --model       set model architecture {baseline | vgg | resnet}
                      default: baseline

    -g, --gpu         set gpu id number {0 | 1 | 2 | 3}. default: 0

    -i, --input       set data input path. default: ''
```


# Cheat Sheet
```
docker image --help
docker container --help
docker --version

## Build Docker image
docker build -t image_name .

## Execute Docker image
docker run image_name

## List Docker images / containers
docker image ls
docker container ls

## Delete all images / containers
docker rmi $(docker images -q)
docker rm $(docker ps -a -q)
```


For any further questions or information please refer to the official [docker guide](https://docs.docker.com/get-started/).