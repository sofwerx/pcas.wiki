# PCAS Project Pcap (packet capture) File Analysis Guide


## Introduction
Pcap file analysis plays a key role in monitoring a network for potential threats and identifying methods to increase the security of a network. In pcap file analysis, packets are captured from the network and analyzed with various software tools. In this project, multiple open source tools are used. However, for single capture sessions, Wireshark is a popular option.

## Common Protocols
In modern computer networking, two common protocols are often used to transfer data; Transmission Control Protocol (TCP) and User Datagram Protocol (UDP). TCP allows for reliable message delivery, transmitting time sensitive traffic to another host. UDP simply sends packets. This means that packets can be sent faster but some packets may be lost, in which case the sending computer would need to retransmit the lost packets.
	
* File Transfer Protocol (FTP): FTP runs on port 20 and 21 and is used to transfer files from client to server or vice versa. However, it is rarely used because it is not secure. FTP transmits in clear text and can be captured off the network by unauthorized users. It is recommended to use SFTP instead.

* Telnet: Telnet runs on port 23 and it allows for remote administration of networking devices like routers and switches. However, Telnet also transmit in clear text. Unauthorized users can capture login credentials to gain access to the network. It is recommended to use its secure alternative, Secure Socket Host (SSH).

* Secure Socket Host (SSH): SSH runs on port 22 and uses encryption which allows for secure remote administration of networking devices. This protocol provides confidentiality by encryption and integrity by using hashing techniques.

* Secure Copy Protocol (SCP):  SCP runs on port 22 and it allows for file transfer between hosts across a network. It uses the same mechanisms that SSH uses, which ensures confidentiality and integrity.

* Secure File Transfer Protocol (SFTP): SFTP runs on port 22 and operates like its unsecure counterpart, FTP. However, it uses SSH mechanisms to encrypt its connection and provide better data integrity.

* Simple Mail Transfer Protocol (SMTP): SMTP runs on port 25 and is responsible for transferring mail between servers. Other mail protocols like POP3 are used to download email from those servers. SMTP by default does not provide encryption and thus emails are vulnerable to attackers. A common fix is to run SMTP with some type of encryption, such as SSL (Secure Sockets Layer) or TLS (Transport Layer Security), which are cryptographic protocols that provide communications security over a computer network..

* Domain Name Resolution Service (DNS): DNS runs on port 53 and translates host names into IP addresses. For example, attempting to reach Google.com using a browser. DNS takes the hostname in the url and queries a server, which matches it with an IP address.

* Dynamic Host Configuration Protocol (DHCP): DHCP runs on port 67 and provides a requesting host with a networking configuration. On modern networks, most of the time it is an IP address, gateway address, subnet and other connection information. DHCP can be turned off which requires the user to manually input a networking configuration.

* Hyper Text Transfer Protocol (HTTP): HTTP runs on port 80 and is used to transfer webpages over the internet. By default, HTTP is not encrypted, which means web traffic can be monitored openly. However, Hyper Text Transfer Protocol Secure (HTTPS) operates on port 443 and commonly uses TLS or SSL for encryption.

* Simple Network Management Protocol (SMNP): SNMP runs on ports 161 and 162. It is used to manage network devices such as routers and switches. SNMP agents on the network devices transmit errors and other information back to a server running SNMP management software. The SNMP v1 and v2 had security flaws, so neither version should be used on any network. SNMP v3 however, uses encryption to keep the data secure. It also uses authentication to verify the sender of the data.

## Quick Reference Protocol Handshakes

Below are common protocol handshakes and TCP flags that should be understood before working with pcap files.

### TCP Flags

**CWR** – Congestion Window Reduced (CWR) flag is set by the sending host to indicate that it received a TCP segment      
with the ECE flag set (added to header by RFC 3168).
    
**ECE** (ECN-Echo) – Indicates that the TCP peer is ECN (Explicit Congestion Notification) capable during 3-way handshake (added to header by RFC 3168).
    
**URG** – indicates that the URGent pointer field is significant
    
**ACK** – indicates that the ACKnowledgment field is significant (Sometimes abbreviated by tcpdump as ".")
    
**PSH** – Push function
    
**RST** – Reset the connection (Seen on rejected connections)
    
**SYN** – Synchronize sequence numbers (Seen on new connections)
    
**FIN** – No more data from sender (Seen after a connection is closed)


### TLS/SSL Handshake Diagram

The SSL or TLS handshake enables the SSL or TLS client and server to establish the secret keys with which they communicate.

![Imgur](http://i.imgur.com/6QrlpsL.jpg)
### SSH Handshake Diagram
![Imgur](http://i.imgur.com/LyQWyfV.png)

## Network Baseline   

Having a good network baseline is critical for being able to identify out of place traffic on your network. There are many tools to help get a good baseline of your network. Here I will outline a general methodogly that can be applied to help you plan a good network baseline.

1. Planning: Determine what should be and not on your network.  Make sure that there is diagram outlining your network and any special properties that a device might have like, a switch having prioprity bandwidth.

2. Divide: If your network is large enough taking a entire baseline of it would be challenging. It is reccomended to divide your into several parts and only baseline your core services. This might include central switches, proxies, emal servers, and network security devices.

3. Caollecting data: There are many tools that can help in collecting data for a baseline report. Generally speaking the network baseline report should contain network utilization, traffic componets, top protocols talkers, top host talkers, conversation staticits, address statistics, packetsizes, average packet length, and key server
# Network Attacks
 ARP Spoofing: The attacker sends falsified ARP messages over a network at a high rate. Over time this results in the attackers MAC address being linked with a legitimate computer ip address. Once this is done a couple things can happen depending on the goal of the attacker.

![Imgur](http://i.imgur.com/8q4NIfM.png?1)

Attacker MAC: 54:52:55:53:54:1f
Here we see the attacker is broadcasting falsified ARP messeges over the network.

  
* Man-in-the-Middle: In a normal network connection the host is communicating directly with a server. However, in a man in the middle attack the attacker will try to get in between you and the server. This attack can be used to intercept authentication credentails, ssl certifications, and more.   

* Mapping a Network: There are many different tools and methods for mapping a network. I will focus on the methods of mapping instead of tools because there are many tools that can do this. The tcp-syn scan takes advantage of the handshake in tcp protocols.   

* First the attacker computer sends a SYN packet to the target computer. If the computer replies with a SYN_ACK that means that the port is open. If the computer sends a RST packet that means that the port is closed. This could mean that there is no programing listening on that port or the firewall is blocking our connection.

![Imgur](http://i.imgur.com/OAjYLcq.png?1) 

* Second there is UDP port scanning because of how the UDP protcol is designed we won't get a response back. However, if there is a program listening there are ways that you could get the program running to send back data.

![Imgur](http://i.imgur.com/WhwjAHW.png?1) 

* Third there is the Christmas port scan. This scan will scan every port UDP and TCP on a target. These are just the well know kinds of network mapping. It is possible to create custom scans by putting together different kinds of TCP flags to send.(Add .pcap photo and explaination)

![Imgur](http://i.imgur.com/mQ6PMFb.png?1)
 
* A TCP-Null scan is where no flags are set in the packet and it is sent at the target's port. If the port is open some data should get sent back to the attacker. If the port is not open the target replies with RST-ACK closing the connection.

![Imgur](http://i.imgur.com/LlGODiG.png?1)

* Denial-of-Service attack (DoS): The attacker tries to deny access to a service by legitimate users. This is usually done by overwhelming the victim by consuming system resources. The target system does respond however; it doesn’t have enough resources to deal with legitimate request. There is also a Distrubitted-Denial-of-Service attack where it is multiple attacker computers to one or two targets. These attacka are easy to mitigate however, when they become succesfull have a large impact.(Add .pcap photo and explaination)

![Imgur](http://i.imgur.com/41QjmsX.png?1)

A SYN flood is shown here

* Brute Forcing: Brute forcing is the act of guessing someone’s login information until they give up, succeed, or are caught. This attack can be used on just about anything that requires you to log in from a website to a server. The amount of login information an attacker guesses depends on the software their using and what they are trying to log in to. Most modern webpages won’t let you login more than a couple times under a certain amount of time. Servers can usually limit the amount of times you login consecutively. (Add .pcap photo and explaination)

![Imgur](http://i.imgur.com/GkivipB.png?1)

Someone brute forcing SSH, most likely guessing passwords  

## Introduction to Malware

Malware operates just like any other computer program however, it has no benefit and is malicious. Since, all malware operates like a program it is difficult to identify if malware is on your network alone just by looking through a pcap file. Other security solutions should be used in conjunction NIDS, NIPS, and host antivirus solutions.  

### Malware in Pcap Files

Analyzing a pcap file for malware is an interesting task. There is no definetive method for finding malware however, there are a couple ways to narrow the search.

* Odd DNS request: Some malware will connect to command and control server or a server that is related to their function. For example, lets say you notice dns request for Bitcoin.org and you know bitcoin mining is not allowed on your network. This could be a sign there is something more going on and it should be investigated.

* Old Protocols: Modern networks usaully will not be running unsecure and outdated protocols. For example, if there is a remote computer Telnetting into a computer on your network it might be something to take a look at.  

### Examples of Malware

* Ransomware: The goal of most ransomeware is to hold the victims computer for money. Modern versions of ransomware encrypt your files or master boot record and demand a payment to get your files back. Since, the goal for the attackers is money ransomeware will try to spread. To show this below is a breakdown of the Wannacry ransomeware and how it spreads throughout a network.
 
Target IP:192.168.116.138  

Attacker IP: 192.168.116.149  

1. The infected host checks another host to see if SMB is open. If so, the ransomware procceds.(Malwarebytes, 2017)
2. Wannacry then checks the target's architecture and SMB version.(Malwarebytes, 2017)
3. The exploit is then attempted.
4. It is successfull full and newly infected host moves on checking another host on the network.

![Imgur](http://i.imgur.com/sxLKyUm.png?1)
