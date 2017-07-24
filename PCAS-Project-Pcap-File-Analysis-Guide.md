<p align="center">
   <a href="https://www.webpagefx.com/data/how-is-the-internet-connected/img/how-data-moves-section.png">
     <img src="https://www.webpagefx.com/data/how-is-the-internet-connected/img/how-data-moves-section.png" width=500 />
   </a>
</p>

## What is Pcap file analysis?
Pcap file analysis plays a key role in monitoring a network for potential threats and identifying methods to increase the security of a network. In pcap file analysis, packets are captured from the network and analyzed with various software tools. In this project, multiple open source tools are used. However, for single capture sessions, Wireshark is a popular option.

## Common Protocols
In modern computer networking, two common protocols are often used to transfer data; Transmission Control Protocol (TCP) and User Datagram Protocol (UDP). TCP allows for reliable message delivery, transmitting time sensitive traffic to another host. UDP simply sends packets. This means that packets can be sent faster but some packets may be lost, in which case the sending computer would need to retransmit the lost packets.
	
* **ARP (Address Resolution Protocol):** ARP is a protocol used by the Internet Protocol (IP) [RFC 826], specifically IPv4, to map IP network addresses to the hardware addresses used by a data link protocol. The protocol operates below the network layer as a part of the interface between the OSI (Open Systems Interconnection ) network and OSI link layer.

* **File Transfer Protocol (FTP):** FTP runs on port 20 and 21 and is used to transfer files from client to server or vice versa. However, it is rarely used because it is not secure. FTP transmits in clear text and can be captured off the network by unauthorized users. It is recommended to use SFTP instead.

* **Telnet**: Telnet runs on port 23 and it allows for remote administration of networking devices like routers and switches. However, Telnet also transmit in clear text. Unauthorized users can capture login credentials to gain access to the network. It is recommended to use its secure alternative, Secure Socket Host (SSH).

* **Secure Socket Host (SSH):** SSH runs on port 22 and uses encryption which allows for secure remote administration of networking devices. This protocol provides confidentiality by encryption and integrity by using hashing techniques.

* **Secure Copy Protocol (SCP):**  SCP runs on port 22 and it allows for file transfer between hosts across a network. It uses the same mechanisms that SSH uses, which ensures confidentiality and integrity.

* **Secure File Transfer Protocol (SFTP):** SFTP runs on port 22 and operates like its unsecure counterpart, FTP. However, it uses SSH mechanisms to encrypt its connection and provide better data integrity.

* **Simple Mail Transfer Protocol (SMTP):** SMTP runs on port 25 and is responsible for transferring mail between servers. Other mail protocols like POP3 are used to download email from those servers. SMTP by default does not provide encryption and thus emails are vulnerable to attackers. A common fix is to run SMTP with some type of encryption, such as SSL (Secure Sockets Layer) or TLS (Transport Layer Security), which are cryptographic protocols that provide communications security over a computer network..

* **Domain Name Resolution Service (DNS):** DNS runs on port 53 and translates host names into IP addresses. For example, attempting to reach Google.com using a browser. DNS takes the hostname in the url and queries a server, which matches it with an IP address.

* **Dynamic Host Configuration Protocol (DHCP):** DHCP runs on port 67 and provides a requesting host with a networking configuration. On modern networks, most of the time it is an IP address, gateway address, subnet and other connection information. DHCP can be turned off which requires the user to manually input a networking configuration.

* **Hyper Text Transfer Protocol (HTTP):** HTTP runs on port 80 and is used to transfer webpages over the internet. By default, HTTP is not encrypted, which means web traffic can be monitored openly. However, Hyper Text Transfer Protocol Secure (HTTPS) operates on port 443 and commonly uses TLS or SSL for encryption.

* **Simple Network Management Protocol (SMNP):** SNMP runs on ports 161 and 162. It is used to manage network devices such as routers and switches. SNMP agents on the network devices transmit errors and other information back to a server running SNMP management software. The SNMP v1 and v2 had security flaws, so neither version should be used on any network. SNMP v3 however, uses encryption to keep the data secure. It also uses authentication to verify the sender of the data.

## Quick Reference Protocol Handshakes

Below are common protocol handshakes and TCP flags that should be understood before working with pcap files.

### TCP Flags

* **CWR** – Congestion Window Reduced (CWR) flag is set by the sending host to indicate that it received a TCP segment      
with the ECE flag set (added to header by RFC 3168).
    
* **ECE** (ECN-Echo) – Indicates that the TCP peer is ECN (Explicit Congestion Notification) capable during 3-way handshake (added to header by RFC 3168).
    
* **URG** – Indicates that the URGent pointer field is significant
    
* **ACK** – Indicates that the ACKnowledgment field is significant (Sometimes abbreviated by tcpdump as ".")
    
* **PSH** – Push function
    
* **RST** – Reset the connection (Seen on rejected connections)
    
* **SYN** – Synchronize sequence numbers (Seen on new connections)
    
* **FIN** – No more data from sender (Seen after a connection is closed)


### TLS/SSL Handshake Diagram

The SSL or TLS handshake enables the SSL or TLS client and server to establish the secret keys with which they communicate.

![Imgur](http://i.imgur.com/6QrlpsL.jpg)


### SSH Handshake Diagram

A cryptographic handshake is made so that the client can verify that it is communicating with the correct server.
The transport layer of the connection between the client and remote host is encrypted using a symmetric cipher.
The client authenticates itself to the server. The remote client interacts with the remote host over the encrypted connection.

![Imgur](http://i.imgur.com/LyQWyfV.png)

## Network Baseline   

Network baselining involves measuring the performance of a network during real-time operations. Network baselining requires testing and reporting of the physical connectivity, normal network utilization, protocol usage, peak network utilization, and average throughput of the network usage. Below is a general methodology for establishing a network baseline:

**1. Planning:** Determine what should be and what should not be on the network. Make sure that there is diagram outlining the network and any special properties that a device might have, such as priority bandwidth for a particular switch.

**2. Divide:** For large networks, establishing a network baseline may be a challenging task. It is recommended to divide the network into several parts and only baseline core services. This might include central switches, proxies, email servers, and network security devices.

**3. Collecting data:** There are many tools that can help in collecting data for a baseline report. Generally, the network baseline report should contain network utilization, traffic components, top protocol talkers, top host talkers, conversation statistics, address statistics, packet sizes, average packet length, and key server.

## Network Attacks

* **Man-in-the-Middle:** In a normal network connection, the host is communicating directly with a server. However, attackers using a man-in-the-middle attack will try to get in between you and the server. This attack can be used to intercept authentication credentials, SSL certifications, and more.   

* **ARP (Address Resolution Protocol) Spoofing:** The attacker sends falsified ARP messages over a network at a high rate. Over time this results in the attackers MAC (media access control) address being linked with a legitimate computers IP address. Once this is done, a couple things can happen depending on the goal of the attacker.

![Imgur](http://i.imgur.com/8q4NIfM.png?1)

_Attacker MAC: 54:52:55:53:54:1f. Here we see the attacker is broadcasting falsified ARP messeges over the network_   

* **Mapping a Network:** There are many different tools and methods for mapping a network. Many tools can be used for mapping; here we will focus on the methods used rather than a specific tool. The TCP-SYN scan takes advantage of the handshake in TCP protocols.

1. The attacking computer sends a SYN packet to the target computer. If the target computer replies with a SYN_ACK, that means that the port is open. If the target computer replies a RST packet, that means that the port is closed. This could mean that there is no programming listening on that port or the firewall is blocking our connection.

![Imgur](http://i.imgur.com/OAjYLcq.png?1) 

2. UDP scanning is challenging, but also possible. A packet is sent to a port that is not open, the system will respond with an ICMP port unreachable message. Most UDP port scanners use this scanning method, and use the absence of a response to infer that a port is open. However, if a port is blocked by a firewall, this method will falsely report that the port is open. If the port unreachable message is blocked, all ports will appear open. This method is also affected by ICMP rate limiting

![Imgur](http://i.imgur.com/WhwjAHW.png?1) 

3. Christmas tree scans derive their name from the set of flags that are turned on within a packet. These scans are designed to manipulate the PSH, URG and FIN flags of the TCP header. When viewed within a packet capture tool, we can see that alternating bits are enabled.

![Imgur](http://i.imgur.com/mQ6PMFb.png?1)
 
* **TCP-Null scan:** With this attack, no flags are set in the packet and it is sent at the target's port. If the port is open some data should get sent back to the attacker. If the port is not open the target replies with RST-ACK, closing the connection.

![Imgur](http://i.imgur.com/LlGODiG.png?1)

* **Denial-of-Service attack (DoS):** The attacker tries to deny access to a service by legitimate users. This is usually done by overwhelming the victim by consuming system resources. The target system does respond however it does not have enough resources to deal with legitimate requests. There is also a Distributed-Denial-of-Service attack, which involves multiple attacking computers to one or two targets. Although these attacks are easy to mitigate, when they are successful these attacks can have a huge impact on the network.

![Imgur](http://i.imgur.com/41QjmsX.png?1)

* **Brute Forcing:** Brute forcing is the act of guessing someone’s login information until they give up, succeed, or are caught. This attack can be used on just about anything that requires you to log in from a website to a server. The amount of login information an attacker guesses depends on the software their using and what they are trying to log in to. Most modern webpages will not let a user login more than a few times within a certain time frame. Servers can usually limit the amount of consecutively login attempts. 

![Imgur](http://i.imgur.com/GkivipB.png?1)


## Introduction to Malware

Malware operates just like any other computer program. However, it has no benefit and is malicious. Since all malware operates like a program it is difficult to identify if malware is on your network just by looking through a pcap file. Other security solutions should be used in conjunction such as NIDS (Network Intrusion Detection System) and NIPS (Network Intrusion Protection System) as well as host antivirus solutions.  

### Malware in pcap Files

There is no definitive method for finding malware while analyzing a pcap file. However, there are a couple ways to narrow the search.

* **Odd DNS request:** Some malware will connect to a command and control server or a server that is related to their function. For example, if a DNS request for Bitcoin.org  is found and you know bitcoin mining is not allowed on your network. 

* **Old Protocols:** Modern networks usually will not be running unsecure and outdated protocols. For example, if there is a remote computer Telnetting into a computer on your network, it could be malicious.  

### Examples of Malware

* Ransomware: The goal of most ransomeware is to lock down the victims computer until a ransom, usually in bitcoins, is paid. Modern versions of ransomware encrypt your files or master boot record. Since the goal for the attackers is money ransomeware will try to spread within a network. Below is a breakdown of the Wannacry ransomeware and how it spreads throughout a network. 

1. The infected host checks another host to see if SMB (Server Message Block) is open. If it is, the ransomware procceds.(Malwarebytes, 2017)
2. Wannacry then checks the target's architecture and SMB version.(Malwarebytes, 2017)
3. The exploit is then attempted.
4. It is successful the newly infected host attempts to find another host to infect on the network.

![Imgur](http://i.imgur.com/sxLKyUm.png?1)
_Target IP:192.168.116.138_

_Attacker IP: 192.168.116.149_

## References
https://devcentral.f5.com/articles/ssl-profiles-part-8-client-authentication 
https://blog.malwarebytes.com/cybercrime/2017/05/how-did-wannacry-ransomworm-spread/
https://www.webpagefx.com