<p align="center">
<b>DSpace Deployment in AWS<br>
Weekly Status Report<br>
For week ending 02/03/2018 <b>

| Milestone  | Planned Date | Actual Dates| Comments
| ---------- | -------------|-------------|---------
**Category 10**
Task 1: DSpace Account Migration|26-Feb-18|02-Mar-18|Complete
Task 2: Integrate ELB with DSpace Servers|26-Feb-18|02-Mar-18|Complete
Task 3: TCO Comparison|26-Feb-18|02-Mar-18|Complete
Task 4: Test Autoscaling|26-Feb-18|02-Mar-18|Complete

# **Category 10 Summary** <br>
Migrating DSpace account from server A to server B, Integration of ELB, Testing with Autoscaling and TCO update

**Issues from last week’s call**
* EFS Backup to S3 - push lambda s3 sync function to git
* Application Load Balancer Cost
* DSpace Account Migration

**Accomplishment**
* DSpace account migrated successfully
* Autoscaling tested
* Updated TCO (ALB costs specifically)

**TCO Comparison** <br>
Refer in the below link: <br>
https://docs.google.com/spreadsheets/d/1DQoyM9XaBd1U3AsXQz5kPvBPYHFl7Qb7YJPgo7U7z04/edit#gid=0

<p align="center">
<b>Testing Report</b>

**1. DSpace Account Migration** <br>
**Steps**<br>
a) Launched **2** dspace servers each with **4** accounts

**dspaceserver1**<br>
**The DSpace/Tomcat Instances on dspaceserver2**

![image](url)

**Running DSpace/Tomcat Instances dspaceserver2**

![image](url)

**dspaceserver2**<br>
The DSpace/Tomcat Instances on dspaceserver2

![image](url)

**Running DSpace/Tomcat Instances dspaceserver2**

![image](url)

**b) Uninstalled tomcat for the 4th account in dspaceserver2** <br>
The DSpace/Tomcat Instances on dspaceserver2 **(before and after dspace4/tomcat4 uninstall)**

![image](url)

**c) Updated the hiera config file for dspaceserver1 adding the 5th account**

**d) Ran puppet apply to install the 5th dspace on dspaceserver1** <br>
**dspaceserver1 now has 5 Tomcat instances, i.e dspace, dspace1, dspace2, dspace3, dspace4**

The DSpace/Tomcat Instances on dspaceserver1

![image](url)

**Running DSpace/Tomcat Instances dspaceserver1**

![image](url)

**2. Application Load Balancer Metrics**














