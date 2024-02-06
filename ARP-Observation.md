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
#will dump the arp cache in linux#

arp -d 192.168.1.1
#clears arp cache using arp command#
```