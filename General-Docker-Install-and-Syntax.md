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



