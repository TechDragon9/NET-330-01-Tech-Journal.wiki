### Lab 2-1 Notes
Date: 2/8/21
* In the CLI (command line) of routers and switches, the enable command lifts the user into a higher mode letting them enter higher modes to configure the device (enable is kind of like raising into the super user of a computer).
* configure terminal command enters the user into a configure mode, letting them more specifically configure the router (if the device is capable of routing), and port connections.
* To configure a vlan in command line, you must use the vlan database command to enter the vlan configuration mode (done from enabled mode). Then use the vlan x name y command, where x is the vlan number and y is the vlan name.
* Configuring ports on a switch or router is easy. Once in config mode, use the command interface FastEthernet 0/x (where x is port number) or the interface range FastEthernet 0/x-y (x and y represent a range of port numbers) to enter config-if mode. Here, use the switchports access vlan x (x is the vlan number) to configure that port or set of ports to that vlan.
* Setting a port from access to trunk in CLI is also easy. Once in the config-if mode for ports, use the command switchport trunk encapsulation dot1q followed by the command switchport mode trunk. This should configure the port(s) as a trunk port.
* To configure a vlan IP on a router, use the following commands from the config mode; interface vlan x (where x is the vlan number), ip address y z (where y is the ip address of the router and z is the subnet mask)

### Lab 3-3 Notes
Date: 2/15/21
* Enable DHCP on server by going to Services tab, selecting DHCP, and turn on.
* The screen used to enable DHCP is the same one used to add a "pool", which is a fancy word for network groups.
* Note that there is no command lines in a server, so there is no code used to set up DHCP.
* DHCP requests can't cross routers (routers block broadcasts). Use command ip helper-address x, where x is the IP address of the DHCP server, to fix this issue. Keep in mind this has to be done from the vlan interface.
* Note: there is an additional command from lab 3-2 that I should mention. For VLAN 1, use the command no shutdown in the vlan interface (config-if).

### Lab 4-1
Date 2/22/21
* There are not a lot of new notes for this lab, so this will seem empty. However, there were some commands I need to learn/use for this lab.
* To allow/enable routing on a multi-layer switch, use the ip routing command, or alternatively just set it up using static routing. At least that was how I eventually go it to work.

### Lab 5-1 + 5-2 Notes
Date 3/8/21
* Can configure hostname of a router by entering configure terminal mode and typing the command hostname [name of router].
* Configure IP routing via the command ip route [ip address of network] [subnet mask of the network] [ip address of router with that network connection]. Example: ip route 30.0.0.0 255.0.0.0 20.0.0.1
* To create a static NAT (or even use PAT), must define which interfaces are the inside network and outside network. Done by the command ip nat inside or ip nat outside (must be done in the interface configuration [config-if]).
* Static NAT rule is made with the following command: ip nat inside source static x.x.x.x y.y.y.y (where x is the IP address of one machine and y is the masquerade ip).
* PAT requires a pool of public addresses to be used. Command to do so is ip nat pool name x.x.x.x y.y.y.y netmask z.z.z.z (x is the starting ip address, y is the last ip address in the pool [but can also be the same as x], z is the subnet mask). Name can be replaced with whatever name is preferred for the pool.
* Internal ip's must be defined for access to the public ip pool. Command is: access-list 1 permit x.x.x.x y.y.y.y (x is the internal ip network and y is the subnet mask).
* To set the PAT, use command ip nat inside source list 1 pool name overload. This should set the PAT to automatically work. Check by testing a ping against an outside network device (like a server) and run the command show ip nat translations. Note: show ip nat translations is done at the enabled level of the command line, not the configure terminal level.

### Lab 7-1 Notes
Date 3/29/21
* To configure OSPF on a router, use the router ospf instance_number command in config mode. instance_number can be 1. (example: router ospf 1)
* Then, for every network connected to that router, use network x.x.x.x y.y.y.y area z. x is the ip address of the network, y is the wildcard mask of the network, and z is the area number (zero is fine).
* A wildcard net mask is the reverse of a normal mask, so 255.255.255.0 becomes 0.0.0.255.
* This must be done on all routers for them to see each others network connections

### Lab 8-2 Notes
Date 3/29/21
* To configure BGP on a router, use router bgp as_number command in config mode. as_number is the as value used for a router. (example: router bgp 1010)
* In the bgp configuration, use the command neighbor x.x.x.x remote as y. x is the IP of the neighboring router and y is that router's as_number.
* Then, for every network under the current router's as_number, run the command network x.x.x.x mask y.y.y.y. X is the IP of the network and y is the net mask of the network.
* If you need to send an ospf across a bgp, use the command redistribute ospf x from the bgp config mode. x is the ospf instance number.