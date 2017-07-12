## What is a Docker Cluster?

A Docker cluster will be used to contain Moloch and its partner programs in a portable container environment. This allows users to quickly install and remove the program as well as neatly use the same hardware for other implementations besides the Moloch service.

## Cluster Networking

The Moloch docker container takes in packets from a tap connected to a server. The packets are stored using Elasticsearch, also located on the same server which is connected to the jbod, a large collection of terabyte hard drives. While Moloch is running, it will launch a web UI which is secured by a strong username and password as well as two-factor authentication.

The web UI is accessible through the public domain. This is achieved through a nginx reverse proxy in a docker container located on our gateway server. Iptables (a user-space application program that allows a system administrator to configure the tables provided by the Linux kernel firewall (implemented as different Netfilter modules) and the chains and rules it stores) on the server that contains the Moloch docker container must be disabled in order to have a connection to the web UI.

## Cluster Setup

We will be using three nodes for this cluster. One server will have a tap attached to it and will be used for packet capture and will have Moloch installed onto a docker container. Another server will have Elasticsearch installed on it for storage of pcap files. The third server will have nginx running on a docker container to reverse proxy connections into the Moloch web GUI located on the capture server.

All docker containers will be managed through either Puppet or Openshift.


## Network Diagram

The diagram below shows the three primary networks in the area as well as a computer with a static IP on the WAN (Wide Area Network). For testing purposes, we have infected a computer located on the virus network. To demonstrate Moloch's ability to pick up malicious traffic across networks, we have made server6.com the control center for this virus.

![NetworkDiagram](http://i.imgur.com/IDcotny.png)

## NGINX Docker Container

The NGINX docker container will be used as a reverse proxy to allow users with access see the Moloch web UI from anywhere in the world. 

Installation: (use sudo if not root)

1. `docker pull linuxserver/letsencrypt`

2. `docker run -d --privileged --name=proxy -v /var/lib/proxy:/config -e PGID=1000 -e PUID=1000 -e EMAIL=\<your email here\> -e URL=\<domain name here\> -p 443:443 -e TZ=America/New_York linuxserver/letsencrypt`

3. `docker stop proxy`

4. `cd /var/lib/proxy`

5. `cd site-confs`

6. Edit the default file so the block below is present:


        server {
            listen 443 ssl default_server;

            server_name _cloud.sofwerx.org_;

            ssl_certificate /config/keys/letsencrypt/fullchain.pem;
            ssl_certificate_key /config/keys/letsencrypt/privkey.pem;
            ssl_dhparam /config/nginx/dhparams.pem;
            ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:AES:CAMELLIA:DES-CBC3-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!MD5:!PSK:!aECDH:!EDH-DSS-DES-CBC3-SHA:!EDH-RSA-DES-CBC3-SHA:!KRB5-DES-CBC3-SHA';
            ssl_prefer_server_ciphers on;

            client_max_body_size 0;

            location / {
                  proxy_pass         http://192.168.100.77:8005;
                  proxy_set_header   Host $host;
                  proxy_set_header   X-Real-IP $remote_addr;
                  proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
                  proxy_set_header   X-Forwarded-Host $server_name;
            }

7. `docker start proxy`