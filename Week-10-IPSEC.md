## Default Routes
Before configuring IPSEC, you have to configure default routes between your routers.  
To do this, use the command `ip route 0.0.0.0 0.0.0.0 x` where x is the address of the next hop.

# Configuring Routers
**NOTE: You need to do this for EACH router, not just one.**

## Access-list config
`router(config)# access-list number permit ip src_net src_mask_wildcard dst_net dst_mask_wildcard` 
* `number` is any number above 100 to identify the list.
* `src_net` is the private network the router is connected to
* `dst_net` is the destination _private_ network

## IKE Phase 1 - ISAKMP Policy
* R1(config)# crypto isakmp policy 10
* R1(config-isakmp)# encryption aes 256
* R1(config-isakmp)# authentication pre-share
* R1(config-isakmp)# group 5
* R1(config-isakmp)# exit
* R1(config)# crypto isakmp key NET330 address public_ip_of_destination_router

## IKE Phase 2 - IPsec policy
### Create the transform-set VPN-SET for encryption settings
* `R1(config)# crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac`
### Create the crypto map VPN-MAP
* R1(config)# crypto map VPN-MAP 10 ipsec-isakmp
* R1(config-crypto-map)# description VPN connection to [other network]
* R1(config-crypto-map)# set peer pub_ip_destination_router
* R1(config-crypto-map)# set transform-set VPN-SET
* R1(config-crypto-map)# match address number_of_access-list_set_above
* R1(config-crypto-map)# exit

## Create the crypto map on the outgoing interface
Here you bind the crypto map you just made to the interface the router will communicate externally with.
* R1(config)# interface FastEthernet 0/0
* R1(config-if)# crypto map VPN-MAP

## Testing & Conclusion
As a reminder, make sure to do this on **both** routers so it will work properly.  
To test that everything is working properly, ping devices on each private network from the other network and run the command `show crypto ipsec sa`, which should now be populated with data.