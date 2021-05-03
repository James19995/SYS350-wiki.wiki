# Requirements & Proposed Outcome
## Preparation Requirements
* New windows server VM with 2 mounted HHD
* Add the new server to the network appropriately with IP and DNS
* Veeam Instillation ISO from [link 1](https://www.veeam.com/send_license/virtual-machine-backup-solution-free/) or [link 2](https://www.veeam.com/virtual-machine-backup-solution-free-download.html) on the new server 
## Major Components
* Veeam Server
* vSphere instance 
* Network VMs
## Proposed Architecture 
![Architecture](https://github.com/James19995/SYS350-wiki/blob/main/image_2021-05-03_171627.png?raw=true)

# Install
* import the ISO file to the new windows server
* mount the ISO file
* Run Setup
* Select Install under Veeam Backup & Replication > OK 
* Read and accept the terms > Next
* We are using the free version so there is no License file to add > Next > Next
* In the System Check read what is missing > Install > Re-Check to confirm successful installs > Next
* If you use a strict firewall record the ports used and make any needed changes > Install <br/>
![pic](https://github.com/James19995/SYS350-wiki/blob/main/image_2021-05-02_083921.png?raw=true)

# Veeam Backup & Replication Console
## Set Up
* open the Veeam Backup & Replication Console that has now been added
* sign in with the local Administrator user or with Windows session authentication > Connect
* Bottom left > Backup Infrastructure > Managed Servers > Add Server 
* VMware vSphere > vSphere> Fill in the DNS Name of the vsphere> Next
* Add... > add the user info to access vsphere > OK > Apply > Continue > Next > Finish
* open Disk management > Format your second disk with REFS and unit size of 64k
* Backup Infrastructure > Backup Repositories > Add Repository > Direct attached storage > Microsoft Windows .
* Next > Populate > Select your second HHD > Next > Populate > Next > Next > Apply > Next > Finish > Yes

## First backup 
* Backup Job > Virtual Machine... > Next > Add... > select MGMT01 > Next > Select the New Repo > Retention policy : 1 restore points > Next > Next 
* check Run the job automatically > Everyday @ 11:00 PM > Check Terminate job if... > window... > Denied 9am to 4:59pm > Apply > check Run the job when I click Finish > Finish
* go back to Home if it's between 9-5 the status should say stopped
* right click > run full > yes > yes

## Restore
* Convert MGMT to a template incase of failure
* Home > Backups Disk > Job > MGMT01 > Entire VM > Next > Next > Next > OK
* When you return to vsphere a new MGMT01 will exsit > power on and sign in to check for file corruption 
* Go Back to Veeam 
* Home > Last 24 Hours > there should be a success record for the Restore like this <br/> 
![pic](https://github.com/James19995/SYS350-wiki/blob/main/image_2021-05-02_143046.png?raw=true)
* Backups may finish with a warning rather than success if storage is low
* Now that we know Veeam is up and running and functional we can make new jobs for any of the VMs we feel are critical 
* once that job is run you should have backups of the network in  Home > Backups > Disk <br/>
![pic](https://github.com/James19995/SYS350-wiki/blob/main/image_2021-05-03_045845.png?raw=true)

# Final Notes
DO NOT BACK UP VEEAM SERVER <br/> <br/>
Dont Change VM names without updating the related Jobs <br/><br/>
Remember that every backups take up space proportional to the VM its coming from and without enough free space Veeam will stop working. Because of this it is important to:
* Keep adequate space available for Veeam 
* audit old files
* Not all VMs change regularly so manual backups with changes may save space and be the better choice when compared to automated jobs
* set automated deletion with the Retention policy option where possible 
* Make efforts to keep backups to key infrastructure/irreplaceable VMs only <br/>

### Use automation to your advantage by:
* running backups on a set schedule to avoid impact on network
* picking times when VMs are in low use or powered down to lower the chance of file corruption or partial data MG

### More Resources 
* [Veeam How To Series](https://youtube.com/playlist?list=PL0afnnnx_OVCdhlQvHDtQXtk-HGkX02zZ)
* [Veeam Support Page ](https://www.veeam.com/support.html) *sign in may be required for full support
* [Veeam Official Documentation Repository](https://www.veeam.com/download-version.html?tab=current&ad=in-text-link) 
