## Creating an OSPF instance
* '(config) router ospf instance_number'
* Add all of the networks directly connected to that router (following section)

## Adding networks
* '(config-router) network 192.168.3.0 0.0.0.255 area 0'
* Remember that 0.0.0.255 is the format for a wildcard mask of /24, it changes depending on the netmask

## Disabling OSPF
* '(config) no router OSPF instance_number'