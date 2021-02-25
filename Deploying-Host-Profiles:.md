## Build Steps
### Make Host Profile 
1. go to : Menu > Hosts and Clusters
2. right click a host 
3. click Host Profiles > Extract Host Profile... 
4. Name the profile and describe click ok

### Edit Profile
1. go to : Menu > Policies and Profiles
2. go to : Host Profiles
3. click your new profile
4. click EDDIT HOST PROFILE
5. In this menu move down a tree you wish to change 
6. a. If you wish to add something to a branch hover over it and click the Green Pluss
6. b. If you wish to change a leaf click it and a menu of editable fields will appear on the right
7. make any desired changes then click save

### Application Remediation and Compliance  
1. go to : Menu > Host Profile and Clusters
2. right click the cluster/host you wish to apply the host profile to
3. click Host Profiles > Attach Host Profile...
4. a. (for clusters) go to Configuration > Configuration > Host Profile
4. b. (for host) go to Configuration > System > Host Profile 
5. click EDIT HOST CUSTOMIZATIONS... and fill in anything with the Required field as Yes
6. click OK
7. click CHECK COMPLIANCE
8. if failed click REMEDIATE... then check again

## Time Line
[2/15-2/24](https://github.com/James19995/SYS350-wiki/wiki/Diary-of-events#2152021-1)

## Video Of Successful Deployment
[Link to MP4](https://github.com/James19995/SYS350-wiki/blob/main/successful%20deployment.mp4?raw=true)

## Requirements

**Why your would use Host Profiles over manually configuration?** <br /> <br />
You would use it for fast set up of new host because you only need to set up the profile once then remediate it how ever often you need to. You also can use it to make changes and updates to more than one host at a time if updates are needed.<br /><br />
**Are there any places where Host Profiles should not be used?**<br /><br />
You should not use a host profile in <br /><br />
**SSH into your ESXI Server and run "esxtop." In a few sentences describe what you are seeing. Look into some of the additional switches/key commands that can be used with "esxtop" what are the benefits of them?**<br /><br />
It is real-time performance data from an ESXi server.<br /><br />
The benefit is remote monitor of various aspects of the ESXi through SSH and possibly create scripts that run off the output of specific resalts as well as get status captures for logging and analytics.<br /><br />
**Deploy a Host Profile that changes 5 settings on your Lab Server with description of the changes and show they have been applied to your server.<br /><br />**
**Format [tree to setting]: what setting dose (my change or addition)**<br /><br />
1. Advanced Configuration Settings > Power System Configuration > Power System > CPU policy: Sets the Power to performance settings for the host CPU (High performance)

2. Date and time configuration: Set a standard Time Server for the host NTP to use (192.232.20.87)

3. Security and Services > Security Settings > Security > User Configuration: crates local named users with roles, descriptions, and password on every host attached to the host profile (jfrazer01)

4. IP address settings > static IPv6 address > Prompt the user for manual IPv6 addresses if no default is available  : makes every host require a static back up IPv6 address to ensure IPv6 compatible network, This will prevent remediation if the static IPv6 address and prefix are not given.

5. Security Configuration > Service Configuration > FIPS mode > ssh > enabled: disables remote connecting via SSH (False)  
                                     
<br />**Submit screenshots of the host in compliance of both host profiles**

![compliance](https://github.com/James19995/SYS350-wiki/blob/main/image_2021-02-24_190215.png?raw=true)