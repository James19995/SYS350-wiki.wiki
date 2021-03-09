1. Download TrueNAS ISO
2. Upload ISO to ESXi
3. Create VM
4. Add ISO to disk 
5. Add 6x50GB store 
7. Boot > press "1" to install
8. reboot > F2 to boot menu 
9. Change boot drive settings so the installed drive is first in boot order > reboot
10. Press "1" Configure Network Interfaces
11. Press "1" em0
12. Press "n" remove cuttent settings
13. Press "n" DHCP
14. Press "y" IPv4
15. Enter em0 as name
16. 10.0.17.50 IPv4 address
17. Enter 24 as Netmask
18. Press "n" IPv6
19. Press "n" fail over
20. Press "4" default route 
21. Enter 10.0.17.2 
22. connect via web on network device to 10.0.17.50 to configure 
23. Storage > Pools > ADD
24. Create a new pool > Create Pool
25. Split drives 3 and 3 into separate pools 
26. Label one NFS and the other ISCSI > Create
27. click 3 dots add a Zvol
28. Services menu turn on NFS and ISCSI
29. Sharing Menu > ISCSI > Wizard
30. Name it then add the ZVol as the Device > Next
31. Make the new portal with the IP 10.0.17.50 DONT CHANGE THE PORT > NEXT > SUBMIT 
32. Sharing menu> NFS > add
33. Fill out the menu for the NFS share 
34. Back on the vSphere add the NFS datastore to the host threw the NFS wizard opened by right clicking the datacenter then storage> New Datastore... 
35. Go to each host storage section > Adapters > Software iSCSI 
36. enable > add the VMkernel NIC for Management > add 10.0.17.50 to the dynamic ip 
37. add the new storage to a Datastore 