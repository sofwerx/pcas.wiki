List of errors encountered:

1. Failed to detect heartbeat.
   Flush iptables rules
   Open ports
   Turn off iptables and firewalld
   Disable SELinux
2. Guid error
   Delete guid file in cmf.
3. Do not install openjdk it there is a known bug with it. Use oracle jdk instead.
4. Use dhcp on your private lan with private ip addresses. Cloudera gets confused easily and the routing must be setup properly.
5. 1 GBs connection per host is recommended.
6. Hadoop will remember past configurations. When reinstalling you may need to delete nn & dn in dfs folder.
7.  Run master_collector as sudoand worker as hdfs user.