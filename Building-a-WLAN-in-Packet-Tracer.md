Brief Overview
-

In this lab, we were tasked with: understanding the operation of common LAN and WAN technology using packet tracer. We do this through the configuration of wireless routers and wireless clients. 

Implementation of Router
-

The GUI is necessary to setting up the wireless router. First, you must change the internet connection type to 'static IP' and then you configure the IP address according to your subnets. Next, for this lab, you must configure the network set up and enter the LAN IP and the subnet mask into the GUI input box and enable the DHCP server. **REMEMBER TO SAVE YOUR SETTINGS AT THE BOTTOM OF THE PAGE**


Next, you want to configure the wireless security by clicking on the 'wireless' button at the top of the GUI window. Then, enter the network mode to Wireless-N Only and change the SSID to whatever name you desire and disable the SSID Broadcast. again, **REMEMBER TO SAVE YOUR SETTINGS AT THE BOTTOM OF THE PAGE**. After that, select the 'wireless security' button near the top of the page and change the Security Mode to WPA2 Personal. Make a passphrase (again it's whatever you want as long as you remember it) and save the settings. 

Implementation of Laptops
-

This is fairly straight forward as you just go into the desktop of the laptop and then into the PC Wireless menu. There, you click the profiles tab, click new, name the new profile Wireless Access, and click on advanced setup. There you will leave on infrastructure mode, and manually enter the SSID of your network on the Wireless Network Name. Then you will choose the Obtain network settings automatically (DHCP) option. Then, in wireless security, you will choose WPA2-Personal as the encryption method and enter the passphrase in the next window. 

Click Save and then click Connect to Network and it should all work. 

**YOU CAN DO THIS MULTIPLE TIMES WITH OTHER LAPTOPS AS SHOWN IN THE LAB***

Configuring the Web Server
-

Not much to do here other than making sure you connect the right ports assigned to the right default gateways, because it really matters which one you use. As long as the wired router is connected to both the wireless router and the web server using the right default gateway ports, everything will connect just fine. You can confirm this by typing the web server's IP address into the web server client on a laptop's desktop. 


The main problem I had with this lab was just assigning the right ports to the right devices and that was really easy to troubleshoot. 