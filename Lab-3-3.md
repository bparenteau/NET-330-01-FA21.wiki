# How to create pools
Go to the Services tab and enable DHCP
Change the Start Address of serverPool to 100 in the last octet
serverPool is the Default Pool and cannot be removed. 
Default gateway is the router address for that VLAN (e.g. FacStaff, Student...)
Leave DNS at 0.0.0.0
Start IP address -the first IP that you want to assign (I suggest starting at 20,50, or 100)
Subnet Mask for that VLAN- get this correct!
Maximum Users - set this close to the requirements in your Subnet Table
TFTP leave at 0.0.0.0

# Working with serverPool
serverPool is the default pool used for management of the DHCP server and **cannot be removed**. An important thing to remember with serverPool is to hit Save, not Add, since the pool already exists.

# Assigning ip helper addresses
Go into the interface configuration for the VLAN you're adding (config t, interface vlan 100)
Use "ip helper-address" to provide the IP address of the DHCP server
Repeat steps for each user vlan

# Any issues you encountered
Surprisingly none? There were some small moments of me misreading things or making typos, but these were quickly solved.