# Server Maintenance


# Cluster Networking
The Moloch docker container takes in packets from a tap connected to a server. The packets are stored using Elasticsearch also located on the same server which is connected to the jbod, a large collection of terabyte hard drives. While Moloch is running, it will launch a web UI which is secured by a strong username and password as well as two-factor authentication.

The web UI is accessible through the public domain. This is achieved through a nginx reverse proxy in a docker container located on our gateway server. Iptables on the server with the moloch docker container must be disabled in order to have a connection to the web UI.

# Network Diagram

![NetworkDiagram](http://i.imgur.com/IDcotny.png)

This diagram shows the three primary networks in the area as well as a computer with a static ip on the WAN. For testing purposes we have infected a computer located on the virus network. To demonstrate Moloch's ability to pick up the malicious traffic across networks, we have made server6.com the control center for this virus.

# NGINX Docker Container

Installation: (might want to use sudo if not root)


1. docker pull linuxserver/letsencrypt
2. docker run -d --privileged --name=proxy -v /var/lib/proxy:/config -e PGID=1000 -e PUID=1000 -e EMAIL=<your email here> -e URL=<domain name here> -p 443:443 -e TZ=America/New_York linuxserver/letsencrypt
3. docker stop proxy
4. cd /var/lib/proxy
5. 