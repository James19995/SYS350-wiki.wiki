## Active Directory
* create the second windows server
* make the domain on your DC
* make the new users one domain admin one standard user 
* add the new server to the domain 
* add the ADDC role to the new sever
* delegate the servers FSMO roles 
* this can be changed by going into AD users and computers > right clicking on the domain > then Operations Masters
* the roles can then be checked with the command "netdom query fsmo" 
