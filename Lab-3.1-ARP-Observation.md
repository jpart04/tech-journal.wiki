## Summary
In this lab we primarily focused on the functionality of the command **arp -d** and **ARP** requests in general. ARP requests are used to get the MAC address for a certain IP. They are sent through a router and then the target IP sends their MAC address back through the router.

## Problems During Lab
The only problem I really had was running the command **arp -d** as I got the error that elevation was needed. In reality I just needed to run as an administrator. Another alternative to arp -d is **netsh interface ip delete arpcache** which also requires you to run the terminal as a admin.

## Terms
* arp -d - clears the ARP cache
* netsh interface ip delete arpcache - also clears the ARP cache
