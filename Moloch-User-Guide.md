<p align="center">
  <img src="http://4.bp.blogspot.com/-5Gtd_qgWJqU/VFhomKyNZnI/AAAAAAAADJU/fh6QZ1WBy_A/s1600/moloch-logo.png" width=400>
</p>

## Moloch Resources

[Moloch Home](http://molo.ch/)

[Moloch Github](https://github.com/aol/moloch)

[Moloch Wiki](https://github.com/aol/moloch/wiki)

[Moloch Install w/pictures](https://hydrasky.com/network-security/how-to-install-moloch/)

[Moloch Installation: Video Tutorial](https://www.youtube.com/watch?v=3tngQttG_mw)

## Using Moloch

**Elasticsearch**

Moloch uses Elasticsearch (a distributed, RESTful (Representational State Transfer) search and analytics engine) as a data store, which allows you to quickly search over data. This is useful for analyzing PCAP files related to botnet traffic or to search for specific DNS traffic.

![Moloch ElasticSearch](https://i0.wp.com/hackforlab.com/wp-content/uploads/2015/10/Moloch-Usage-Main-View.png)
**Map**

Moloch allows PCAP files to be viewed and analyzed with different interfaces. For example, Moloch can link IP addresses to physical locations and display these locations on a map. The darker regions indicate a higher concentration of IP addresses.

![Moloch map](https://hydrasky.com/wp-content/uploads/2017/01/2017-01-09.png)

**Connections**

Moloch also offers a connections view, which shows the relationship between each IP address, down to an internal network level. With this feature, hosts which are making the same type of connection to a known malicious host can be easily identified.

![Moloch connections](https://hydrasky.com/wp-content/uploads/2017/01/1-9.png)

**SPI (Serial Peripheral Interface) View**

Moloch allows you to filter by type of network traffic and by specific properties, such as “http” and “URL”, respectively.  In the example below, the filter is set to http traffic by the user agent.

![Moloch SPI View](https://qbox.io/img/blog/SPI_VIEW_User_Agent.png)

## Moloch Docker Installation:
Please visit [General Docker Install and Syntax](https://github.com/sofwerx/pcas/wiki/General-Docker-Install-and-Syntax)

## Standard Moloch Installation Guide for Ubuntu 16.04:
*_If not using the Moloch docker container_

1. `sudo apt-get install zip`

2. `sudo add-apt-repository papa:webupd8team/java`

3. `sudo apt-get update`

4. `sudo apt-get upgrade`

5. `sudo apt-get dist-upgrade`

6. `sudo apt-get install oracle-java8-installer`

7. `wget https://files.molo.ch/builds/ubuntu-16.04/moloch_0.18.3-1_amd64.deb`

8. `sudo apt-get install -f`

9. `sudo dpkg -i moloch_0.18.3-1_amd64.deb`

10. `cat /data/moloch/README.txt`

11. `ifconfig` (observe the first network interface on the left and take note of the IP Address)

12. `sudo nano /data/moloch/etc/config.ini`
(Replace eth1 with the network interface observed in the previous step)

13. `sudo /data/moloch/bin/Configure` (input the same network interface used in previous step)

14. `wget https://download.elastic.co/elasticsearch/release/org/elasticsearch/distribution/deb/elasticsearch/2.4.0/elasticsearch-2.4.0.deb`

15. `sudo dpkg -i elasticsearch-2.4.0.deb`

16. `sudo systemctl enable elasticsearch.service`

17. `sudo systemctl start elasticsearch.service`

18. `sudo systemctl status elasticsearch.service` (make sure it is active and running)

19. `sudo /data/moloch/db/db.pl http://localhost:9200 init`

20. `sudo /data/moloch/bin/moloch_add_user.sh admin admin "your password" --admin`

21. `sudo systemctl start molochcapture.service`

22. `sudo systemctl status molochcapture.service` (make sure it is active and running)

23. `sudo systemctl start molochviewer.service`

24. `sudo systemctl status molochviewer.service` (make sure it is active and running)

25. In a browser visit `http://(Your IP Address from step 11):8005` (Enter credentials you created from step 20)

## Common bugs that may need to be addressed:

1. The memlock must be set to unlimited or the elasticsearch will close the moloch capture.
Prep the elasticsearch machines by increasing max file descriptors and allowing memory locking. On CentOS and others this is done by adding the following to bottom of: /etc/security/limits.conf:
                -      nofile          128000
                -      memlock         unlimited

2. If this is a dedicated machine, disable swap by commenting out the swap lines in /etc/fstab and either reboot or use the swapoff command.

3. Network Card Config

Make sure the network card is configured correctly by increasing the ring buf to max size and turning off most of the card's features. The features are not useful anyway, since we want to capture what is on the network instead of what the local OS sees. Example configuration:

Set ring buf size, see max with `ethool -g eth0`

`ethtool -G eth0 rx 4096 tx 4096`

Turn off feature, see available features with `ethtool -k eth0`

`ethtool -K eth0 rx off tx off gs off tso off gso off`

###References:
https://github.com/aol/moloch