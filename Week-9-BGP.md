## Forwarding OSPF
* When using BGP to forward information for a complex network (i.e. Lab 8-1), it is vital to make sure OSPF information is also sent.
* To do this, you will first set your default route for the network to include the address of the ISP/router you are immediately sharing with. Lab 8-2 did this with
* `` ip route 0.0.0.0 0.0.0.0 192.168.2.1 ``
where 192.168.2.1 was the ISP IP address.
* Once this is done, go into OSPF config ( `` router ospf [number] `` ) and enter the following commands:
* `` default-information originate `` and
* `` redistribute ospf [number] ``

## Configuring BGP
* To configure BGP, first define the router instance with `` router bgp [AS number] ``. 
* Then, target a specific peer (adjacent router) to connect to via BGP with `` (config-router) neighbor [peer ip] remote-as [peer AS number] ``. 
* Finally, share the network information for **every network your router is connected to** with `` (config-router) network [network address] mask [subnet mask] ``. 
* Repeat this for every network the router is connected to, including the connection between the router and its peer.