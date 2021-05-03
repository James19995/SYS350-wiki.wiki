## Create a new AD Group called "Help Desk"
1. Active Directory Users and Computers > {Domain} > New Object - Group > name: Help Desk > OK
1. Right click standerd users > properties > Member Of > Add... > Help Desk > OK > Apply > OK

## Delegate the appropriate Permission to allow Domain Join and Password Resets. 
1. Right click {domain} > Delegate Control... > Next > Add... > Help Desk > OK > Next
1. Check Join a computer to the domain > Check  Reset user passwords... > Next > Finish 

## Remove the ability for a Domain User to join a machine to the domain. 
1. ADUC > View > Advanced features 
1. right click {domain} > properties > Security > Advanced 
1. Go through and remove Create Computer objects from Domain users, and Authenticated users or you can remove your user from domain users and set a deny Create Computer objects property for domain users
1. Apply > ok > ok


### Screenshot <br/>
![pic 1](https://github.com/James19995/SYS350-wiki/blob/main/image_2021-05-02_184459.png?raw=true) <br/>
![Pic 2](https://github.com/James19995/SYS350-wiki/blob/main/image_2021-05-02_190056.png?raw=true) <br/>
![Rule 2](https://github.com/James19995/SYS350-wiki/blob/main/image_2021-05-02_184304.png?raw=true) <br/>
![Rule 1](https://github.com/James19995/SYS350-wiki/blob/main/image_2021-05-02_184121.png?raw=true) <br/>
