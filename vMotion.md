### Create a Virtual Machine (No Installed Operating System) 
1. actions > New Virtual Machine
2. Next
3. name TEST01 > select the datacenter > Next
4. select ESXI > Next
5. Select storage > Next > Next
6. select linux > and a OS > Next
7. Set disk to 2 GB > Next > Finish

Should be configured already 
vMotion VMKernel with an IP of 10.0.17.3X  
3-Node Nested ESXI Cluster 
1. ESXI > Configure > Networking > VMkernel adapters
Check DRS is Enabled and Fully Automated 
1. Cluster > Configure > Services > vSphere DRS

### Migrate VM with vMotion while Turned On
1. Right click VM > Migrate
2. Change both compute resource and storage > Next
3. select the destination ESXI > Next
4. select the destination storage > Next
5. Select the network > Next > Next > Finish

### What is happening to the virtual machine.
1. VM is encapsulated by a set of files stored on shared storage
2. The memory and system state are copied to the target ESXI Server
2. VMotion suspends the source VM
3. VMotion Copies the bitmap to the target ESXi Server
4. VM resumes on the target ESXi Server (The entire process takes less than two seconds on a Gigabit Ethernet network.)
5. VMotion then pings the router to update its networking 
6. After internal confirmation the origin VM is removed form the system

 [chronological diary of events](https://github.com/James19995/SYS350-wiki/wiki/Diary-of-events#32921)