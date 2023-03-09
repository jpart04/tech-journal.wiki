## Summary
In this lab we created a network with 3 VLANS. It contained Skiff, Foster and Joyce. All subnets had 2 pcs connected to a switch, and each had their own router. However the router for skiff also connected to foster and joyce's router. But Joyce's router only connected to skiff. Eventually I got this working but had a lot of problems.

## Tips
* Each pc must have a correct default gateway, subnet mask and ip address
* The router itself needs its own ip address and default gateway
* You must setup the network address' in the RIP protocal (more info below)
* Make the serial configurations their own network address' and dont forget to add them to the RIP protocals 
* All network address' in the entire network must be on every router
* Ping more than once, it usually fails the first time then works right after

## RIP Protocol
The best way to do this is by using the CLI command prompt
* Enter **router rip**
* Enter **version 2**
* Enter **network [network address ex. 192.168.1.0]**