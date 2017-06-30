## Beginning stages of the System Admin Guide

# Introduction
A Docker cluster will be used to contain Moloch and its partner programs in a portable container environment. This is so the user can quickly install and remove the program at will as well as be able to neatly use the same hardware for other things besides the Moloch service.

# Cluster Setup
We will be using three nodes for this cluster. One server will have a tap attached to it and will be used for packet capture and will have moloch installed onto a docker container. Another server will have Elasticsearch installed on it for storage of PCAP files. The third server will have nginx running on a docker container to reverse proxy connections into the moloch web gui located on the capture server.

All docker containers will be managed through either Puppet or Openshift.

# Software Setup
