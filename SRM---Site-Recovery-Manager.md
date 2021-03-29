### Getting to SRM
1. Menu > Site Recovery > OPEN Site Recovery
2. Site Recovery home > View Detail 

### Creating/Verification of Protection Groups 
1. Site Recovery home > Protection Groups Tab > New
2. Fill out Name Description and Direction > Next
3. Select you type > Individual VMs (vSphere Replication) > Next
4. Select the VMs to add > Next
5. Do not add to recovery plan now > Next > Finish
6. Go back to Protection Groups the ne group should be visible 
7. Go back to VMs and Templates 
8. Go to Datacenter > Recovered Apps > placeholder VMs should be visible  

### Creating Recovery Plans
1. Site Recovery home > Recovery Plans Tab > New
2. Fill out Name Description and Direction > Next
3. Select applicable protection groups > Next > Next Finish
4. Select your new plan > Recovery Steps
5. Test > uncheck Replicate recent changes to recovery site > Next > Finish
6. After Test is complete > Cleanup > Next > Finish


### Running a Recovery Plan
1. Site Recovery home > Recovery Plans Tab > the plan
2. Run > select the Planned Migration > Next > Finish
3. after complete > Reprotect

### Recovery Plan History
1. Site Recovery home > Recovery Plans Tab > the plan
2. History > select the Test > Export Report
3. Select Webpage form the drop down > open in new tab

[Word Doc link with screenshots ](https://github.com/James19995/SYS350-wiki/blob/main/SRM%20-%20Site%20Recovery%20Manager.docx)