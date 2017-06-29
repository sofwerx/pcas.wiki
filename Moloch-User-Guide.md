# Moloch
Moloch Wiki Links:
https://github.com/aol/moloch
https://github.com/aol/moloch/wiki/API
https://github.com/aol/moloch/wiki/FAQ

Standard Moloch Installation Guide:

Common bugs that may need to be addressed:

1) The memlock must be set to unlimited or the elasticsearch will close the moloch capture.
Prep the elasticsearch machines by increasing max file descriptors and allowing memory locking. On CentOS and others this is done by adding the following to bottom of: /etc/security/limits.conf:

*                -      nofile          128000
*                -      memlock         unlimited

2) If this is a dedicated machine, disable swap by commenting out the swap lines in /etc/fstab and either reboot or use the swapoff command.

3)Network Card Config

Make sure the network card is configured correctly by increasing the ring buf to max size and turning off most of the card's features. The features are not useful anyway, since we want to capture what is on the network instead of what the local OS sees. Example configuration:

# Set ring buf size, see max with ethool -g eth0
ethtool -G eth0 rx 4096 tx 4096
# Turn off feature, see available features with ethtool -k eth0
ethtool -K eth0 rx off tx off gs off tso off gso off


Docker Moloch Installation:
Please view 
