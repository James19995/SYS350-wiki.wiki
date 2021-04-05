## vCenter Upgrade 

1. to get to VAMI go to port 5480 on your vCenter (IP or url:5480)
1. update tab > select the version you want > stage and install
1. Check the box > Next
1. Check the box > FINSH
1. This will leave a large down time
1. close 

## Nested ESXI Upgrade: 
1. Menu > Update Manager > Baselines
1. new > Baseline
1. Name > description > patch > Next
1. select 6.7 > critical > Next > Next > Finish
1. You may need to go to settings > Network Connectivity > EDIT > choose your ip > save
1. Go to the cluster or host you want to aply it to
1. Update > Host Update > Attach > Attach Baseline... > select baseline > ATTACH
1. select the attached baseline > Remediate (This will reset the power on  the host after moving to Maintenance Mode) 

