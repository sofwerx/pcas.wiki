# Cluster Setup
  ![Cluster Diagram](https://drive.google.com/file/d/0B_E2MIyDzrPRWnFmRGp4NTdRZ2M/view?ths=true)
  
  The cluster is comprised of five nodes and a sixth one working as a DHCP server with Internet access. Server 6 will pass Internet connection to the other nodes using rules specified in the iptables. Server 2 is connected to a tap so that it may be able to take in network traffic to analyze. Servers 1 - 4 are connected to the JBOD, a large group of hard drives, so that they may store large amounts of data with HDFS. 

# Server Specs
  Processor: Intel Xeon E5-2650V4 2.2GHz  
 
  RAM: 4 x 8GB 2400Mhz DDR4  

  Storage: 4 x 2TB 2.5" Seagate Hard Drives  

  JBOD Storage:62 TB  

  Model #:1028TP-DC0R  

  Make: SuperMicro

# Switch Spces
  Speed Per Interface:1 GB  

  Amount of Connections: 8 ports  

  Model #: XS708Ev2-Prosafe  

  Make: Netgear

# JBOD Server
  Storage: 36 x 8 TB 3.5" Seagate Hard Drives  
 
  Max Storage: 90 Hard Drives  

  Model #: CSE-847DE2C-R2K04JBOD  

  Make: SuperMicro
