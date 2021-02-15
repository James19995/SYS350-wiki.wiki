## Steps to completion
1. Finish set up lab steps
2. open AD
3. add the DNS role
3. a. add forward and revers lookup zones
2. b. add vcenter DNS record
3. open management 
4. mount the vcenter installer iso
5. run through the installer and setup
5. a. [Install](https://virtualizedtaylor.com/2018/09/10/vcenter-part-1-installation/)
5. b. [Setup](https://virtualizedtaylor.com/2018/09/11/vcenter-part-2-configuration/) 
6. log in with administrator@vsphere.local account
7. go to home > Administration > Single Sign On > Users and Groups to add a named user
7. a. change domain to vsphere.local
7. b. click add user
8. go to Administration > Access Control > Global Permissions to add your new user to the admin role
8. a. click the + 
8. b. search and select your user 
8. c. select Administrator from the Roles section 
8. d. click propagate to children
8. e. Click OK
9. go to home > Host and Clusters 
10. right click vcenter.name and add a datacenter
11. right click datacenter and add a cluster
12. right click cluster and add the host with the root login and access IPs of the 3 esxi boxes
13. log in with the named user to ensure proper access is given 