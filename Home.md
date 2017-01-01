#Welcome to the emlid_reach_tcp wiki!
This page explains how to connect two Emlid Reach RTK devices using an ethernet network.
![[images/emlid_rtk_network.png]]

This setup will be used for an autonomous robot which moves on the water surface and collects images of the sea floor using underwater cameras. Using the RTK GPS we hope to get good localization of the robot. 

##Why choose this architecture:
By default Emlid Reach devices support correction link over Wi-Fi, UART and USB OTG. More information on this is available on their [docs](https://docs.emlid.com/reach/reachview-link/) page. They also support any standard radio over Serial communication on [hardware support](https://docs.emlid.com/reach/hardware-integration/). However nn the configuration which we want to setup for the robot we plan to use 2 wireless links, one for an RC-link and one as the Wi-Fi connection. If we use another radio channel we will have to mount an additional water-sealed antenna on the robot. Since we already have a good Wi-Fi connection for up to 500m, we wish to inject the RTK correction data through this network.

###Using Ethernet over USB
Reach runs on the Intel Edison platform which by default allows you to use a virtual Ethernet network over USB connection. More information on this is available on [software development](https://docs.emlid.com/reach/software-development/). In the figure above you can notice this connection as a black line between a PC and Reach. This interface is available over the 192.168.2.0/24 network.

###Linking up different networks
Since the device is on a different network as the main Ethernet connection you will have to link up the two so that every device can connect to every other. In linux ip forwarding can be used to transfer packets from one subnet to another. The goal is to setup routes in such a way that

1. Reach can connect to any device on 192.168.1.0/24
2. Any device on 192.168.1.0/24 should be able to establish connection with Reach

##Making other hosts available to Reach
The first problem can be solved using IP masking. Users of BeagleBone Black had faced a similar problem on how to share their internet connection with their beaglebone over USB. One solution is available on [beaglebone black share internet](https://elementztechblog.wordpress.com/2014/12/22/sharing-internet-using-network-over-usb-in-beaglebone-black/).

##Making Reach available to everyone else
In general we would be interested in accessing the webserver on Reach or a server on any other port on Reach. This can be done using the concept of Port forwarding on linux, more information on which is available on [port fowarding using iptables](http://www.systutorials.com/816/port-forwarding-using-iptables/)