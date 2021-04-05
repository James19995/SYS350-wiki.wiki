## Unmount/Delete NFS and ISCSI Datastores 
1. Set datastores to maintenance mode
1. Under actions select Unmount Datastore 
1. check all boxes > ok
1. Under actions select Delete Datastore > Yes

## Remove ISCSI Configuration and Software Adapter
1. on storage > Adapters select the iscsi adapter 
1. actions > configure 
1. select disabled > save configuration
1. reboot may be required 

## Remove vSAN VMK Adapter
1. under esxi > Configure> VMKernel adapters
1. select vSAN adapter > remove

## Delete TrueNAS Virtual Machine
1. under virtual machines select TrueNAS
1. under actions > power off  
1. under actions > Delete