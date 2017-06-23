Prerequisites: Docker https://docs.docker.com/engine/installation/


The following steps will help setup a working Moloch Docker Container:

docker pull asaporito/moloch
docker run --rm --privileged -v /:/host asaporito/moloch setup
docker run -d --net="host" --name moloch --security-opt seccomp=unconfined --tmpfs /run -v /sys/fs/cgroup:/sys/fs/cgroup:ro -t asaporito/moloch
docker exec -it moloch /bin/bash
(To Change the network you are are trying to "Moloch" 5-10)
/data/moloch/bin/Configure
set the interface to the one you want to monitor (i.e eth0)
for production use: type "no"
set encryption password to whatever you want
vi /data/moloch/etc/config.ini
change the interface=...... to the network you want to monitor
systemctl start elasticsearch.service
systemctl status elasticsearch.service (verifying it is up)
systemctl start molochviewer.service
systemctl start molochcapture.service
systemctl status molochviewer.service (verifying it is up)
systemctl status molochcapture.service (verifying it is up)
localhost:8005 Username:doolittle Password: Doolittle123
(I would highly recommend adding a new admin account and removing this one)
refresh browser to see if you received the network traffic. This may take a few minutes to see the traffic sometimes. You may want to refresh a few times.
Everything should be up and running. Check the Moloch log files for errors