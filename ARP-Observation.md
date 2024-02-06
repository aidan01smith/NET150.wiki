Brief Summary
-

We were tasked to observe ARP (Address Resolution Protocol) operations using Wireshark and making conclusions about the packets being displayed on the software. 

Tool(s) Used
-

commands in windows:
```
arp -d
#clears the arp cache#

ping
#pings an ip on a network#
```

command in linux:
```
ip -s -s neigh flush all
#This command will dump the arp cache in linux
```

How to dump your arp cache in linux
- 