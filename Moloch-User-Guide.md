
****# # # # # # # Moloch****
****# # # # # # Moloch Wiki Links:****
****# # # # # # https://github.com/aol/moloch****
****# # # # # # https://github.com/aol/moloch/wiki/API****
****# # # # # # https://github.com/aol/moloch/wiki/FAQ****

****# # # # # # Docker Moloch Installation: ****
****# # # # # # Please visit https://github.com/sofwerx/pcas/wiki/General-Docker-Install-and-Syntax****

****# # # # # # Standard Moloch Installation Guide (If not wanting to use the Moloch docker container) for Ubuntu 16.04:****
****# # # # # # 1. Sudo apt-get install zip****
****# # # # # # 2. Sudo add-apt-repository papa:webupd8team/java****
****# # # # # # 3. Sudo apt-get update****
****# # # # # # 4. Sudo apt-get upgrade****
****# # # # # # 5. Sudo apt-get dist-upgrade****
****# # # # # # 6. Sudo apt-get install oracle-java8-installer****
****# # # # # # 7. Wget https://files.molo.ch/builds/ubuntu-16.04/moloch_0.18.3-1_amd64.deb****
****# # # # # # 8. Sudo apt-get install -f****
****# # # # # # 9. Sudo dpkg -i moloch_0.18.3-1_amd64.deb****
****# # # # # # 10. Cat /data/moloch/README.txt****
****# # # # # # 11. Ifconfig (observe the first network interface on the left and take note of the IP Address)****
****# # # # # # 12. Sudo nano /data/moloch/etc/config.ini****
****# # # # # # (Replace eth1 with the network interface observed in the previous step)****
****# # # # # # 13. Sudo /data/moloch/bin/Configure (input the same network interface used in previous step)****
****# # # # # # 14. Wget https://download.elastic.co/elasticsearch/release/org/elasticsearch/distribution/deb/elasticsearch/2.4.0/elasticsearch-2.4.0.deb****
****# # # # # # 15. Sudo dpkg -i elasticsearch-2.4.0.deb****
****# # # # # # 16. Sudo systemctl enable elasticsearch.service****
****# # # # # # 17. Sudo systemctl start elasticsearch.service****
****# # # # # # 18. Sudo systemctl status elasticsearch.service (make sure it is active and running)****
****# # # # # # 19. Sudo /data/moloch/db/db.pl http://localhost:9200 init****
****# # # # # # 20. Sudo /data/moloch/bin/moloch_add_user.sh admin admin "your password" --admin****
****# # # # # # 21. Sudo systemctl start molochcapture.service****
****# # # # # # 22. Sudo systemctl status molochcapture.service (make sure it is active and running)****
****# # # # # # 23. Sudo systemctl start molochviewer.service****
****# # # # # # 24. Sudo systemctl status molochviewer.service (make sure it is active and running)****
****# # # # # # 25. Visit in browser http://(Your IP Address noted in step 11):8005****
****# # # # # # (Enter credentials you created from step 20)****

****# # # # # # Common bugs that may need to be addressed:****

****# # # # # # 1) The memlock must be set to unlimited or the elasticsearch will close the moloch capture.****
****# # # # # # Prep the elasticsearch machines by increasing max file descriptors and allowing memory locking. On CentOS and others this is done by adding the following to bottom of: /etc/security/limits.conf:****

****# # # # # # *                -      nofile          128000****
****# # # # # # *                -      memlock         unlimited****

****# # # # # # 2) If this is a dedicated machine, disable swap by commenting out the swap lines in /etc/fstab and either reboot or use the swapoff command.****

****# # # # # # 3)Network Card Config****

****# # # # # # Make sure the network card is configured correctly by increasing the ring buf to max size and turning off most of the card's features. The features are not useful anyway, since we want to capture what is on the network instead of what the local OS sees. Example configuration:****

****# # # # # # # Set ring buf size, see max with ethool -g eth0****
****# # # # # # ethtool -G eth0 rx 4096 tx 4096****
****# # # # # # # Turn off feature, see available features with ethtool -k eth0****
****# # # # # # ethtool -K eth0 rx off tx off gs off tso off gso off****


