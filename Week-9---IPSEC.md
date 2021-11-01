## Default Routes
Before configuring IPSEC, you have to configure default routes between your routers. To do this, use the command `ip route 0.0.0.0 0.0.0.0 x` where x is the address of the next hop.

# Configuring Routers
**NOTE: You need to do this for EACH router, not just one.**
## Access-list config
`router(config)# access-list _number_ permit ip _src_net_ _src_mask_wildcard_ _dst_net_ _dst_mask_wildcard_` 
* `number` is any number above 100 to identify the list.
* `src_net` is the private network the router is connected to
* `dst_net` is the destination _private_ network