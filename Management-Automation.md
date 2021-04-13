### installing PowerShell on Linux 
* sudo snap install powershell --classic
* pwsh
### installing powercli
* Install-Module -Name VMware.PowerCLI
* Set-PowerCLIConfiguration -InvalidCertificateAction Igonre -Confirm:$false
* Connect-VIServer - Server x.x.x.x/name