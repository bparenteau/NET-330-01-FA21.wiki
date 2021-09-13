# Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in:
* Privileged EXEC command: enable
* How to know you're in Privileged EXEC: Router#
* Global Configuration command: config t (or configure terminal)
* How to know you're in Global Config: Router(config)#
* Interface configuration mode: interface [specific interface/interface range] (i.e. interface ethernet 0 to edit ethernet 0)
* How to know you're in interface configuration: Router(config-if)#

# Commands to create VLANS on switch:
* vlan database
* vlan VLAN_NUM name VLAN_NAME

## Setting access and trunk ports on switch:
* enable
* config terminal
* interface range FastEthernet 0/x
* switchport access/trunk vlan z

## Configure interfaces in "ranges":
* (config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)
* (config-if-range)switchport access vlan x (defines the vlan for all ports in the range)

## Commands for routing vlans on layer 3 switch:
* (config)ip routing (turns on routing on multilayer switches)
* (config)interface vlan 100 (brings you into vlan interface config mode)
* (config-if)ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)
* NOTE: This only needs to be set on the router-switch acting as the gateway for the vlan
