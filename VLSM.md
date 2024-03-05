Lab Overview
-

In this lab, we were tasked with subnetting a class B network (and technically class C) to connect two different business divisions to each other using the 172.16 private network.

Difficulties Faced
-

The difficulties I faced in this lab mostly consisted of the math needed to subnet each network. This lab was way more in depth with hoe many IPs we needed to subnet so it was a big challenge to face. 

Such things like finding out which octet to change depending on the CIDR number challenged me because I was confused about which increments were needed to subnet each network address correctly.

Conclusion
-

The Cisco Packet Tracer portion of the lab was quite similar to the lab we did last week where we needed to connect two different networks using routers. Once I had all of the IPs I needed, it was really simple to set everything up in Packet Tracer and I got everything to connect first try. 

__Things to note about the lab are__: 
- make sure you make a separate "network" for the serial connection that happens between the routers
- make sure to pay attention to the CIDR number to know how to subnet each IP (for example if the CIDR number is above /24, then you should only really change the last octet in your IP)