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

## Two-Factor Authentication

Two-factor authentication allows for secure login to a website or computer through a one-time password (OTP) that can be randomly generated, based on an encryption algorithm and a computer's current system time (TOTP). Many websites have this feature offered to users to help better protect them from account hacks. Traditionally two-factor authentication works by sending a code to the user upon login, through either email or SMS, so that the user can check the code on a different device. 

## Two-Factor with Google Authenticator

Google Authenticator works a bit differently. The user will install the Google Authenticator app from the App Store (iOS) or the Google Play Store (Android) and then connect the app to their Google account or the website which has the same type of encryption enabled. The first time the user logs in, the user may enter a code from the website they want to place the two-factor on or take a picture of the QR-code with the app. After that, Google Authenticator will randomly generate new TOTP keys every 30 seconds.

## Server-End Authentication

Moloch does not come with a built in method for two-factor authentication. It is recommended to place the two-factor on the reverse proxy being used to get to the Moloch web viewer, in this case, Apache. In order to do this, another webpage must be made to display and intake the credentials for the authentication process. This includes an image of the QR-Code, a text box to take in a randomly generated key from the user, and a submit button to begin processing information. The process will verify that the key entered matches the website's secret key encryption and then will allow the user to pass to the Moloch web viewer. 

## Setting up Apache, PHP, and Letsencrypt

The three programs Apache, PHP, and Letsencrypt will live in a single Docker container. A custom Dockerfile was created to build this image based on existing images of Apache coupled with Letsencyrpt or PHP. Apache is the webserver/proxy that will be used to access Moloch from a different server. Letsencrypt allows us to have free ssl certificates. PHP server will be used to interpret PHP code from the two-factor authentication.

This image can also be pulled by using command: docker pull mhochmuth/apache-php-letsencrypt

## Installation

A folder with the Dockerfile and all necessary config files will be provided to build the Dockerfile. It is recommended to create one directory somewhere that will house all things related to the Dockerized Apache server to keep things organized.

1. If pulling image:
*   docker pull mhochmuth/apache-php-letsencrypt

If building Dockerfile:
*   docker build -t mhochmuth/apache-php-letsencrypt /path/to/Dockerfile

2. Create site.conf file:

3. Add provided webfiles to a certain directory of your choice under a folder named www.

4. docker run -d --name \<name\> -p 443:443 -e DOMAINS=\<domain\> -e WEBMASTER_MAIL=\<email_for_auth\> -v /path/to/letsencrypt:/etc/letsencrypt -v /path/to/webfiles:/var/www/html -v /path/to/logs:/var/log/apache2 -v /path/to/site.conf:/etc/apache2/sites-available/default-ssl.conf -it mhochmuth/apache-php-letsencrypt