Docker guide
============

![alt text](https://docs.docker.com/get-started/images/laurel-docker-containers.png)


* [Part 1: Installing Docker](#installing-docker)
* [Part 2: Containers](#containers)
* [Cheat Sheet](#cheat-sheet)


# Part1: Installing Docker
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

# Part 2: Containers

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

## List Docker containers (running, all, all in quiet mode)
docker container ls
docker container ls --all
docker container ls -aq

## Delete all images / containers
docker rmi $(docker images -q)
docker rm $(docker ps -a -q)
```


For any further questions or information please refer to the official [docker guide](https://docs.docker.com/get-started/).