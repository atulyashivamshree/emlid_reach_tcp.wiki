In general we would be interested in accessing the webserver on Reach or a server on any other port on Reach. This can be done using the concept of Port forwarding on linux, more information on which is available on [port fowarding using iptables](http://www.systutorials.com/816/port-forwarding-using-iptables/)

## Configuration on Reach
The IP forwarding does not work if the reach is connected to another router. ssh into the system and disable it using
```
ssh reach@192.168.2.15
sudo rfkill block wlan
```
You will also need to set the default gateway as 192.168.2.2
```
sudo route add default gw 192.168.2.2
```
 TODO I am not sure why this doesn't work. Lets say reach is connected to a PC which has IP 192.168.4.107 on the global network. I have configured packet forwarding on the 107 system for port 80 to reach:80. If I try to connect to 107:80 from 106 the connection is unsuccessful.  I used tcpdump on reach to check the network packets. Packets do get forwarded to reach but the reply isn't successful. I guess the reason could be that reach tries to use the default gateway on WiFi connection for replying and that is why is it unsuccessful.

## Configuration on host system
You will also need to enable IP forwarding on the system. To do this:
```
gedit /etc/sysctl.conf
```
Uncomment the line 
```
#net.ipv4.ip_forward=1
```
check if it has been enabled
```
cat /proc/sys/net/ipv4/ip_forward
```
Run the following commands to forward packet requests on port 80 to reach:80
```
sudo iptables -A PREROUTING -t nat -i enx7cdd90736a75 -p tcp --dport 80 -j DNAT --to 192.168.2.15:80
sudo iptables -A FORWARD -o usb0 -p tcp -d 192.168.2.15 --dport 80 -j ACCEPT
```
Here **usb0** is the virtual network over USB and **enx7cdd90736a75** is the wlan/ethernet connection. Find out the name for your interface using ifconfig.

## Verifying connection
Lets say that reach is connected to the network via an Odroid C1 on IP address 192.168.4.107. Go to a system with IP 192.168.4.106 and try connecting to 192.168.4.107:80. You can do this simply by going to a web-browser and typing the IP address 192.168.4.107. Alternatively use telnet to connect
```
telnet 192.168.4.107 80
```
