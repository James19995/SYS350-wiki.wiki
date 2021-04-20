### 2/1/2021
* discovers I could not access my server
### 2/8/2021
* Found out the URL i was given had a bad DNS resolution (need to use IP to connect)
* Installed ESXI
* Found/imported all ISO files needed for setup
* Created all VMs for the setup lab
* Created Git wiki
* Created Git Diary
### 2/15/2021
* Found out my vyos got reset to default 
* Reconfigure my vyos box
* Installed the DNS server role on AD
* Created the DNS forward and revers lookups
* Created a DNS entry for vCenter
* vCenter install completed from management 
* created a named users 
* added a host cluster 
* added the 3 host 
* made the demo video 
* updated git wiki
### 2/15/2021
* read documentation on host profiles
* created a host profile from existing host
* began making edits to the host profile
* found I could not run remediation 
### 2/17/2021
* tried to find error with remediation online
### 2/19/2021
* attempted to revert changes one by one to isolate the ishue
* discovered it was a change to IPv6 rules
### 2/22/2021
* Looked into the dependencies that were needed for my IPv6 rule
* found that I need to give the prefix in host configuration to get it to work
### 2/24/21
* troubleshooting with IPv6 to get IPv6 address for the network (fc00::{last 3 in ipv4 address})
* Had some network errors fixed that were preventing remediation
* made my videos and submissions for the lab

### 3/1/21
* Obtained and installed VMware workstation on my PC so key presses would be passed to VYoS box
* Fixed my VYoS by installing rather than running a live image 
* Reconfigured my VYoS so my system worked properly

### 3/2/21
* Set up my Distributed Switch 
* Made my VLAN
* Made the Port groups
* Add Host to port groups
* Removed Host from port groups
* Set up the VMKernel on the host

### 3/5/21 
* Got the ISO file and uploaded it

### 3/7/21
* Made the TRUENAS VM

### 3/8/21 
* Configured TRUENAS
* Set up the datastores
* Recorded submission
* Completed documentation 

### 3/21/21
* downloaded the iso for vmware tools
* Troubleshooted network problems on the esxi

### 3/22/21
* got the template made in a way that solved the network problems 

### 3/23/21
* Completed the VM Customization Spec
* Made the new VM 
* Edited the GitHub wiki
* Made the demo video

### 3/29/21
* Made the Test VM for vMotion lab 
* Did the Migration for vMotion lab
* Did the SRM lab 
* Made the wiki pages

### 4/5/2021
* File share datastores removed
* vSAN VMK removed 
* TrueNAS Decommissioned
* Updated VCenter
* made and remediated baseline to patch 6.7.0

### 4/18/2021
* decommissioned un-needed VMs and host 

### 4/19/2021
* Added second DC
* Configured DCs
* Added domain users 
* Added domain user groups 
* Added domain user groups to vcenter with correct permissions 