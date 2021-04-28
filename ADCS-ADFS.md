## ADCS

### install:
1. Open Server Manager and click Manage > Add Roles and Features
1. Next > Role-based or feature-based installation should be selected then > Next
1. Select the server you want to install this role then > Next
1. Select Active Directory Certificate Services then > Next > Next > Next > Next
1. Select enable Certificate Authority > Next > Install
1. Close

### AD CS Post-Deployment Configuration:
1. on Server Manager under Notifications Configure the Active Directory Certificate Services
1. Select a user account that has the permissions depending on the role services you selected above > Next > select Certification Authority > Next > select Enterprise CA > Next > select Root CA > Next 
1. Create a new private key > Next 
1. Enter cryptographic choices > Next > Next 
1. Enter a validity period > Next > Next > Close

### Create Certificate Template 
1. Open Control Panel then go to Administrative Tools > Certification Authority:
1. Right click Certificate Templates > Manage
1. Right click Workstation Authentication > Duplicate Template
1. General Tab enter a template display name > select a validity period > check the two boxed options
1. Security tab add Domain Computers > Check the boxes for Read and Autoenroll
1. Extensions tab > Application Policies > Edit > Add > Server Authentication > Ok:
1. Subject Name tab > DNS name box > add the DNS name to the SAN of the certificate >  Apply > Ok
1. Close the Certificate Templates Console window
1. Certification Authority window > right click Certification Template > New > Certificate Template to Issue
1. New Certificate Template > Ok

### Configure Group Policy for Automatic Certificate Enrollment:
1. Domain Controller > Control Panel > Administrative Tools > Group Policy Management
1. Create a new policy for the Default Domain Policy > Enter a name > Ok
1. Right click the new policy > click Edit
1. In Public Key Policies > right click Certificate Services Client - Certificate Enrollment Policy > Properties
1. Change the drop down menu to Enabled > click Apply > Ok
1. Right click Certificate Services Client - Auto-Enrollment > Properties
1. Change the drop down menu to Enabled > check the two boxes > Apply > Ok
1. Exit the Group Policy Management Editor
1. Right click the Policy > click Enforced 
1. Right click the OU > click Group Policy Update 
1. Open Certification Authority > Issued Certificates you should start seeing your computers have requested and obtained a certificate.

## ADFS 
### Request the SSL certificate:
1. windows+R > mmc > Enter 
1. File > Add/remove Snap-in
1. Certificates > add > Computer account > next > Finish > ok
1. Certificates > right click Personal > Select All Tasks > Advanced Operations > Create Custom Request
1. next > Proceed without enrollment policy > next > (No template) CNG key > PKCS#10 > next
1. Details > Properties >
1. General tab > select a Friendly name > select a description > apply
1. Subject tab > provide Common name > Organization > Organization unit > Locality > State > Country > apply
1. Private key tab > Key options > Key size > 2048 > Make private key exportable > apply > ok > next
1. save the file > Base 64 > Finish 

### singing and exporting the the ssl certificate: 
1. open admin powershell 
1. run "certreq -submit -attrib "CertificateTemplate:new-server-temp" .\cert"
1. Finish the singing process by completing the windows that pop up
1. Certificates' snap-in console > select Personal > All Tasks > Import... 
1. local Machine > Next > select the signed cert > next > Personal Certificate store > Next > Finish > OK
1. Certificate console > Personal > Certificates > right click the certificate > All Tasks > Export
1. Next > Yes > Next > Personal > Include > Next >  set the password > next > set save location > Next > Finish > OK

### Install and configure the AD FS Server Role:
1. Server Manager > click Manage > Add Roles and Features:
1. Next > Next > Next > Active Directory Federation Services > Next > Next > Next > Install > Close 
1. Server Manager > Notifications > Configure the federation service on this server
1. Next > Next > select the Import the SSL cert  made previously > fill out Names > next 
1. in a power shell > run Add-KdsRootKey -EffectiveImmediately 
1. Back to wizard > Create a Group Managed Service Account > Name the account > Next > Cerate a database > next > next > Configure > close
1. PowerShell > run "Initialize-ADDeviceRegistration" > use the service account to complete > run "Enable-AdfsDeviceRegistration"

### Testing ADFS
1. PowerShell > run "set-AdfsProperties -EnableIdPInitiatedSignonPage $true"
1. web browser > https://ADFS_FQDN/adfs/ls/idpinitiatedSignOn.aspx > Sign In > Sign in using domain credentials > Sign Out

## Screenshots:
**Successful Sign in through the ADFS Test Page** <br/>
Did not happen do to lab issues <br/>
**Certificate Authority MMC Snap showing your new template and issues certificates** <br/>
![snap 2](https://github.com/James19995/SYS350-wiki/blob/main/image_2021-04-26_225350.png?raw=true)
**Active Directory Service Account for ADFS/ADCS with AD Descriptions** <br/>
![account image](https://github.com/James19995/SYS350-wiki/blob/main/image_2021-04-26_224807.png?raw=true)

## Questions:
**What else is installed and configured when setting up ADFS? How do you think this is leveraged?** <br/>
A windows Internal database is made. It will be used to store ADFS configurations. "The AD FS configuration database defines the set of parameters that a Federation Service requires to identify partners, certificates, attribute stores, claims, and various data about these associated entities." -[Microsoft](https://docs.microsoft.com/en-us/windows-server/identity/ad-fs/technical-reference/the-role-of-the-ad-fs-configuration-database#:~:text=The%20AD%20FS%20configuration%20database%20stores%20all%20the%20configuration%20data,is%2C%20the%20Federation%20Service).&text=WID%20uses%20a%20relational%20data,management%20user%20interface%20(UI).) <br/>

**What is the purpose of Device Registration?** <br/>
Activating DRS allows users to register devices to the domain. It creates a device object in an AD user account and issues a certs to the device that represents its identity when authenticating to the domain. This allows devices to access the domains hosted resources. <br/>

**What is the KDC Root Key and how is it leveraged in ADFS?** <br/>
KDC stands for Key Distribution Center. Its root key is used to make a KDS root key to then be used by ASFS in the creation of the Group Managed Service Accounts. This key is used to securely retrieve the account password for GMSA account for its operations. <be/>

**Why would you use a service account for ADFS and ADCS?** <br/>
You would use a service account as part of segmentation of powers as a service account can be used to determines the service's ability to access local and network resources and to run the services across the network.