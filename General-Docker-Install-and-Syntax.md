</p> 
<p align="center">
  <img src="https://www.docker.com/sites/default/files/mono_vertical_large.png" width=200>
</p> 

## What is Docker? 

According to Docker, "Docker is the world’s leading software container platform. Developers use Docker to eliminate “works on my machine” problems when collaborating on code with co-workers. Operators use Docker to run and manage apps side-by-side in isolated containers to get better compute density. Enterprises use Docker to build agile software delivery pipelines to ship new features faster, more securely and with confidence for both Linux and Windows Server apps."

## What is a Container?

A container consists of an entire runtime environment (an application, plus all its dependencies, libraries and other binaries, and configuration files needed to run), bundled into one package. By containerizing the application platform and its dependencies, containers fix the problem of how to get software to run reliably when moved from one computing environment to another. 


### Docker Install  

1. Install dependencies for docker and confirm the operating system is up to date

For Centos:

    yum install -y yum-utils device-mapper-persistent-data lvm2 

For Ubuntu:  

     apt-get install 
     apt-transport-https
     ca-certificates
     curl
     software-properties-common

2. Install Docker Repo/Key

For Centos:

    yum-config-manager 
    --add-repo 
    https://download.docker.com/linux/centos/docker-ce.repo

For Ubuntu: 

    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
   
For Centos operating system, also run: yum makecache fast 

3. Install Docker

For Centos:

    yum install docker-ce
 
For Ubuntu:

    apt-get install docker-ce


### General Syntax

* `docker ps` List all containers created. Includes useful information.

* `docker start` Used to start a stopped docker container.

* `docker stats` Shows CPU usage, RAM usage, and other data about all containers.

* `docker build \<path to dockerfile\>` Builds docker image from docker file.

* `docker pull \<docker image name:tag\>` Downloads docker image from Dockerhub.

* `docker rmi \<docker image name:tag\>` Deletes docker images.  

* `docker rm \<docker container\>` Deletes docker container.

* `docker run \<docker image name:tag\>` Creates docker container from image used.
  *  -i # Interactive mode, keeps STDIN open even if not attached.
  *  -t # Allocate a pseudo-TTY.

* `docker volume` Creates sharable storage among docker containers

sources:

www.docker.com
www.docker.com