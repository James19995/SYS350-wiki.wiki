### Configure a Distributed Network Switch
1. Menu > Networking 
2. right click datacenter > distributed Switch > New Distributed Switch...
3. Name the switch > NEXT
4. select your switch version > NEXT
5. set your desired number of uplinks
6. disable default port group > NEXT > FINISH <br />
****7 and 8 for private VLAN else skip to 9****
7. click the new switch > configure > Private VLAN > EDIT ... > +
8. repeat until all needed VLANs are made 
9. ACTIONS > Distributed Port Groups > New Distributed Port Group...
10. Set the Name > NEXT
11. select the type of binding (static/Ephemeral)
     - Static: ports are permanently assigned top a specific VM until it's deletion. This will guarantee a port is always available. Use for permanent or vital services and infrastructure.
     - Ephemeral: ports are assigned on powerup and lose assignment when VM is powered off. If no ports are open no port will be assigned on startup. Use for Guest or other devices that will not see consistent usage.
12. set the VLAN > NEXT > FINISH > repeat 9-12 till all are added
13. distributed switch > Actions > Add and Manage Hosts
14. select Add hosts > NEXT
15. +New hosts... > select all > OK
16. NEXT
17. Select unused vmnics > Assign uplink > OK > NEXT
18. vmk > Assign port group > desiered port group > OK > NEXT > NEXT > FINISH

 ### Deliverable
![compliance](https://raw.githubusercontent.com/James19995/SYS350-wiki/main/Phase%201.png)
Distributed Networking to all hosts allows for greater segmentation of the network and can ensure high priority devices will always have ports.

### Tear Down
1. distributed switch > Actions > Add and Manage Hosts
3. Remove hosts > NEXT
4. Select the hosts you want to remove > NEXT> Finish

### Configure VMKernels
1. host > Configure > Networking > VMkernel adapters > Add Networking...
2. VMkernel Network Adapter > NEXT
3. Select an existing standard switch > BROWSE ... > select your switch > OK > NEXT
4. Set the label
5. Set the services > NEXT 
6. Use static IPv4 settings > set IP > NEXT > FINISH
