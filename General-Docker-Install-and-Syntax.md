# Docker Install  

1. Install dependencies for docker and make sure your OS is up to date.
   * Centos: yum install -y yum-utils device-mapper-persistent-data lvm2  

   * Ubuntu: apt-get install \\ \
    apt-transport-https \\ \
    ca-certificates \\ \
    curl \\ \
    software-properties-common

2. Install Docker Repo/Key
   * yum-config-manager \\ \
    --add-repo \\ \
    https://download.docker.com/linux/centos/docker-ce.repo  

   * Ubuntu: curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
   
   * Update your respective os'es.
   * For Centos os'es also run: yum makecache fast  

3. Install Docker.
   * Centos: yum install docker-ce
 
   * Ubuntu: apt-get install docker-ce


# General Syntax

* docker ps # List all containers created. Includes useful information.

* docker start # Used to start a stopped docker container.

* docker stats # Shows CPU usage, RAM usage, and other data about all containers.

* docker build \<path to dockerfile\> # Builds docker image from docker file.

* docker pull \<docker image name:tag\> # Downloads docker image from Dockerhub.

* docker rmi \<docker image name:tag\> # Deletes docker images.  

* docker rm \<docker container\> # Deletes docker container.

* docker run \<docker image name:tag\> # Creates docker container from image used.
  *  -i # Interactive mode, keeps STDIN open even if not attached.
  *  -t # Allocate a pseudo-TTY.

* docker volume # Creates sharable storage among docker containers