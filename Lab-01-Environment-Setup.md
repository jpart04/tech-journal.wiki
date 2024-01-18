# Overview
Setup fw01 and wks01 with logins and interfaces. Setup the WAN and LAN. Connected wks01 to the internet via pfsense in the browser. 
# Important Info
* WAN IP: 10.0.17.114
* WAN Upstream: 10.0.17.2
* LAN IP: 10.0.5.2
* Pfsense Login: Default login / Personal School Pass
# Problems
Had a huge problem with finding the TCP/IPv4 properties. Solved this by going to control panel > network > network and sharing > TCP/IPv4 > Properties and then configuring the information from there. After this I was finally able to access pfsense which was holding me back for a majority of the lab. Also had a little trouble configuring a new user for the wks but just followed the guide. Overall most of my problems were just from reading too fast and not following the instructions close enough...