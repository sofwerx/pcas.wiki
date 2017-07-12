Prerequisites: See https://github.com/sofwerx/pcas/wiki/General-Docker-Install-and-Syntax for Docker installation

Configure your network: Place your network in Promiscuous mode 
Run the following commands: ethtool -K INTERFACE rx off tx off gs off gso off and ethtool -G INTERFACE rx 4096 tx 4096 (change the interface in the command to the one you will be monitoring) 

The following steps will help setup a working Moloch Docker Container:

1. `docker pull asaporito/moloch`

2. `docker run --rm --privileged -v /:/host asaporito/moloch setup`

3. `docker run -d --net="host" --name moloch --security-opt seccomp=unconfined --tmpfs /run -v 
    /sys/fs/cgroup:/sys/fs/cgroup:ro -v /home/pcasStorage:/data/moloch/raw -t asaporito/moloch`

4. `docker exec -it moloch /bin/bash`

5. `/data/moloch/bin/Configure`

6. Set the interface to the one you want to monitor (i.e eth0)

7. Production use: "no"

8. Set encryption password to whatever you want

9. `vi /data/moloch/etc/config.ini`

10. Change the interface=...... to the network you want to monitor

11. `systemctl start elasticsearch.service`

12. `systemctl status elasticsearch.service` (verifying it is up)

13. `systemctl start molochviewer.service`

14. `systemctl start molochcapture.service`

15. `systemctl status molochviewer.service` (verifying it is up)

16. `systemctl status molochcapture.service` (verifying it is up)

17. localhost:8005 Username:doolittle Password: Doolittle123
    (It is highly recommend to add a new admin account and remove this one)

18. Refresh browser to see if you received the network traffic. This may take a few minutes to see the traffic 
    sometimes. You may want to refresh a few times.
    Everything should be up and running. Check the Moloch log files for errors