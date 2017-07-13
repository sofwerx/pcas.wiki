<div style="text-align:center" markdown="1">

![Alt Text](http://4.bp.blogspot.com/-5Gtd_qgWJqU/VFhomKyNZnI/AAAAAAAADJU/fh6QZ1WBy_A/s1600/moloch-logo.png "Moloch Owl")
</div>

# Welcome to the Packet Capture Analysis Wiki!

| **Section** | **Description** |
| --- | --- |
| [**Server Maintenance and Network Guide**](https://github.com/sofwerx/pcas/wiki/Server-Maintenance-&-Network-Guide) | Hardware Setup, Software Setup, and Data Flow Diagrams |
| [**PCAS Guide to Packet Capturing**](https://github.com/sofwerx/pcas/wiki/PCAS-Project-Pcap-File-Analysis-Guide) | Using Apache Spot |
| [**Cyber Threat Hunting Guide**](https://github.com/sofwerx/pcas/wiki/Cyber-Protection-Team-Threat-Hunting-Guide) | Beginner Hunting, Hunting w/ Moloch, and Advanced Hunting 

## What is PCAS?  

Packet capture analysis involves intercepting a data packet traveling over a computer network and inspecting the packet in order to fix network problems or determine if network security policies are being adhered to. Packet capturing can also be used by hackers to steal data that is being transmitted over a network. 

## What is Moloch?

According to the Moloch Github page..
 
"Moloch is an open source, large scale, full packet capturing, indexing, and database system. Moloch augments your current security infrastructure to store and index network traffic in standard PCAP format, providing fast, indexed access. An intuitive and simple web interface is provided for PCAP browsing, searching, and exporting. Moloch exposes APIs which allow for PCAP data and JSON formatted session data to be downloaded and consumed directly. Moloch stores and exports all packets in standard PCAP format allow you to also use your favorite PCAP ingesting tools, such as wireshark, during your analysis workflow."

"Access to Moloch is protected by using HTTPS with digest passwords or by using an authentication providing web server proxy. All PCAPs are stored on the sensors and are only accessed using the Moloch interface or API. Moloch is not meant to replace an IDS but instead work along side them to store and index all the network traffic in standard PCAP format, providing fast access. Moloch is built to be deployed across many systems and can scale to handle tens of gigabits/sec of traffic. PCAP retention is based on available sensor disk space. Meta data retention is based on the Elasticsearch cluster scale. Both can be increased at anytime and are under your complete control."