The first problem can be solved using IP masking. Users of BeagleBone Black had faced a similar problem on how to share their internet connection with their beaglebone over USB. One solution is available on [beaglebone black share internet](https://elementztechblog.wordpress.com/2014/12/22/sharing-internet-using-network-over-usb-in-beaglebone-black/).

##Connecting to Reach
Configure your device network to connect to Reach via a virtual network over USB. Note that the interface in my case is **enp0s20u1**, but it should be **usb0** ideally. To check what is the interface name connect your device via USB and run ifconfig. 
```
ifconfig enp0s20u1 192.168.2.2
```
Do not use the IP address 192.168.2.15 because that is used by Reach. If this network disconnects and reconnects frequently you can set the interface mode to automatically configure to this IP address. You can do that by going to the /etc/network/interfaces file and putting your desired configuration in that file.
```
gedit /etc/network/interfaces
```
Add the following content
```
auto enp0s20u1
iface enp0s20u1 inet static
	address 192.168.2.2
	netmask 255.255.255.0
```

## Configurations on Reach
Login to reach using ssh and then set 192.168.2.2 as the default gateway for reach
```
ssh reach@192.168.2.15
route add default gw 192.168.2.2
```
In case you wish to access internet on reach you will have to configure the default DNS server
```
echo "nameserver 8.8.8.8" >> /etc/resolv.conf
```
## Configure your system
You will also need to enable IP forwarding on your system. To do this:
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
Run the following commands to enable IP forwarding on your system 
```
sudo iptables --table nat --append POSTROUTING --out-interface wlp2s0 -j MASQUERADE
sudo iptables --append FORWARD --in-interface enp0s20u1 -j ACCEPT
```
Here **enp0s20u1** is the virtual network over USB and **wlp2s0** is the wlan connection(with access to internet). Find out the name for your interface using ifconfig.

Test if your setup was successful by pinging any website from reach.