## Build Steps
1. 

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