Overview
-

In this lab, we were tasked with observing layer two broadcasts and honing in on the importance of ARPs (address resolution protocol) as well as understanding the limitations of layer 2 LANs. 

Commands Used
- 

there were no new commands of importance used - just the implementation of previous lab knowledge and Wireshark usage. 

Questions
-

What is ARP?

- Arp, otherwise known as address resolution protocol, is the way a computer searches and connects an IP address with a physical MAC address. A device will search through its own ARP cache first (you can see the arp cache yourself by typing ```arp -a``` in command prompt) then if it does not have the affiliated MAC address within its cache, it will send out a signal on to the network, requesting the MAC address for the IP. Essentially, it connects the MAC to the IP. 

How do you know how to capture a packet and how to look through network traffic?

- I know how to capture a packet through a sniffing software like Wireshark. It is used by opening the software and clicking on the blue shark fin icon to start capturing packets. You can see which protocols are being used such as TCP, ICMP, ARP, etc. while searching the internet or while another computer is trying to communicate with yours. 

